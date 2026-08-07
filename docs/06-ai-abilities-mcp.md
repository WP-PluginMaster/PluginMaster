# 06 — AI: Abilities API, MCP, and Agent Skills

Two distinct things get called "AI skills". This document covers both, separately:

- **§1–4 — Runtime AI**: making a PluginMaster plugin's functionality callable by AI agents
  (Abilities API → MCP Adapter) and letting it call AI models (PHP AI Client).
- **§5 — Development-time AI**: `CLAUDE.md` and `.claude/skills/` so coding assistants
  understand the framework's conventions.

---

## 0. The WordPress AI stack as of WP 7.0

WordPress 7.0 ships shared AI infrastructure so plugins interoperate without bespoke glue.
Three pieces, with different distribution:

| Piece | Where it lives | Version | Direction |
|---|---|---|---|
| **Abilities API** | **In core** as of 7.0 (experimental in 6.9). Standalone package `wordpress/abilities-api` for older WP. | v0.4.0 stable, v0.5.0-rc | Declares *what a plugin can do* |
| **PHP AI Client** | **Bundled in core** (7.0), wrapped as `wp_ai_client_prompt()`. Standalone: `wordpress/php-ai-client`. | 1.4.0 | WordPress → AI |
| **MCP Adapter** | **Separate plugin**, own release cadence. Composer: `wordpress/mcp-adapter`. | v0.5.0 | AI → WordPress |

The key architectural point: **you register abilities once**, and both the AI Client (as
tools the model can call) and the MCP Adapter (as tools remote agents can discover) consume
the same registry. PluginMaster should therefore treat the Abilities API as the primary
integration point and treat MCP as a transport that comes free.

---

## 1. `Ability` facade

Follow the framework's existing pattern exactly: a declaration file, a static facade, a
foundation handler, a service provider.

**New files:**

```
packages/pluginmaster/
├── abilities/abilities.php                                    ← declaration file
├── app/Http/Controllers/Abilities/NoteAbilityController.php   ← author's code
└── bootstrap/System/
    ├── Ability.php                                            ← facade
    └── Providers/AbilityServiceProvider.php                   ← provider

packages/framework/
└── src/Foundation/Ability/AbilityHandler.php                  ← handler
```

**`abilities/abilities.php`:**

```php
<?php
use PluginMaster\Bootstrap\System\Ability;
use PluginMaster\App\Http\Controllers\Abilities\NoteAbilityController;

Ability::category( 'plugin-master', __( 'Plugin Master', 'plugin-master' ) );

Ability::register( 'plugin-master/create-note' )
	->label( __( 'Create a note', 'plugin-master' ) )
	->description( __( 'Creates a note for the current user and returns its ID.', 'plugin-master' ) )
	->category( 'plugin-master' )
	->input( [
		'type'       => 'object',
		'properties' => [
			'note'   => [ 'type' => 'string', 'description' => 'Note body.' ],
			'status' => [ 'type' => 'string', 'enum' => [ 'active', 'completed' ] ],
		],
		'required'   => [ 'note' ],
	] )
	->output( [
		'type'       => 'object',
		'properties' => [ 'id' => [ 'type' => 'integer' ] ],
	] )
	->execute( NoteAbilityController::class . '@create' )
	->can( 'edit_posts' )
	->exposeToRest()
	->exposeToMcp();          // meta.mcp.public = true
```

**Handler**, wiring onto the core hooks:

```php
namespace PluginMaster\Foundation\Ability;

final class AbilityHandler
{
	public function boot(): void
	{
		if ( ! function_exists( 'wp_register_ability' ) ) {
			return;   // WP < 7.0 and the standalone package is absent
		}

		add_action( 'wp_abilities_api_categories_init', [ $this, 'registerCategories' ] );
		add_action( 'wp_abilities_api_init',            [ $this, 'registerAbilities' ] );
	}

	public function registerCategories(): void
	{
		foreach ( $this->categories as $slug => $label ) {
			wp_register_ability_category( $slug, [ 'label' => $label ] );
		}
	}

	public function registerAbilities(): void
	{
		foreach ( $this->abilities as $name => $def ) {
			wp_register_ability( $name, [
				'label'               => $def['label'],
				'description'         => $def['description'],
				'category'            => $def['category'],
				'input_schema'        => $def['input'],
				'output_schema'       => $def['output'],
				// Resolved through the DI container, so ability callbacks
				// get constructor injection like controllers do.
				'execute_callback'    => CallbackResolver::resolve( $def['execute'], $this->options() ),
				'permission_callback' => $this->permissionCallback( $def ),
				'meta'                => [
					'show_in_rest' => $def['rest'] ?? false,
					'mcp'          => [ 'public' => $def['mcp'] ?? false ],
				],
			] );
		}
	}
}
```

Calling an ability from anywhere in the plugin:

```php
$ability = wp_get_ability( 'plugin-master/create-note' );
$result  = $ability->execute( [ 'note' => 'Hello', 'status' => 'active' ] );

if ( is_wp_error( $result ) ) { /* … */ }
```

### Graceful degradation

`wp_register_ability()` only exists on WP 7.0+. For 6.7–6.9, add
`wordpress/abilities-api` as a **suggested** Composer dependency and bootstrap it only if
core hasn't:

```php
// bootstrap/Bootstrap.php
if ( ! function_exists( 'wp_register_ability' )
	&& class_exists( \WP\Abilities\Bootstrap::class ) ) {
	\WP\Abilities\Bootstrap::init();
}
```

Two plugins both bundling the polyfill is the failure mode the Abilities API team designed
for — the package guards against double-registration — but keep it in `suggest`, not
`require`, so it isn't force-loaded on 7.0+.

---

## 2. Deriving abilities from REST routes

PluginMaster already knows the shape of every REST route. Rather than making authors write
both, allow one to generate the other:

```php
// routes/api.php
Api::post( 'notes', NoteController::class . '@store' )
	->args( [
		'note'   => [ 'type' => 'string', 'required' => true, 'sanitize_callback' => 'sanitize_textarea_field' ],
		'status' => [ 'type' => 'string', 'enum' => [ 'active', 'completed' ] ],
	] )
	->can( 'edit_posts' )
	->ability( 'plugin-master/create-note', __( 'Create a note', 'plugin-master' ) );
```

`ApiHandler` then hands `ApiHandler::$abilityRoutes` to `AbilityHandler`, which maps:

| REST | Ability |
|---|---|
| route `args` schema | `input_schema` |
| `permission_callback` | `permission_callback` |
| controller callback | `execute_callback` (wrapped to accept an array instead of `WP_REST_Request`) |
| `->can()` capability | permission check |

This is where PluginMaster earns its keep: **one declaration, four consumers** — HTTP REST,
the block editor, an AI model in-process, and a remote MCP agent.

The wrapper must translate an ability's plain-array input into the `WP_REST_Request` the
controller expects:

```php
private function wrapRestCallback( callable $controller, string $route, string $method ): callable
{
	return static function ( array $input ) use ( $controller, $route, $method ) {
		$request = new \WP_REST_Request( $method, '/' . $route );
		foreach ( $input as $key => $value ) {
			$request->set_param( $key, $value );
		}
		return $controller( $request );
	};
}
```

---

## 3. MCP Adapter

The MCP Adapter is **not in core** — it's a separate plugin on its own release cadence,
currently v0.5.0. It reads the ability registry and exposes anything marked
`meta.mcp.public` as an MCP tool, so remote agents (Claude Desktop, Claude Code, any
MCP client) can discover and call it.

PluginMaster's job is small:

1. `"suggest": { "wordpress/mcp-adapter": "Expose registered abilities as MCP tools" }` in
   `composer.json`.
2. `->exposeToMcp()` sets `meta.mcp.public = true`.
3. An admin notice / status row on the Plugin Master dashboard: "MCP Adapter detected —
   N abilities exposed" or "Install the MCP Adapter plugin to expose these N abilities".
4. Docs explaining the security posture.

### Security posture — write this down prominently in the docs

Exposing an ability over MCP means an AI agent, possibly acting on a user's behalf from
outside the site, can invoke it.

- **`permission_callback` is the only gate.** Never mark an ability `mcp.public` unless its
  permission callback is capability-checked. `__return_true` on an MCP-exposed ability is a
  remote-code-execution-shaped hole.
- **Default to `false`.** `exposeToMcp()` must be explicit opt-in per ability. No global
  "expose everything" switch.
- **Write abilities need narrower schemas than REST routes.** An LLM will pass whatever the
  JSON Schema permits. Use `enum`, `maxLength`, `minimum`/`maximum` aggressively.
- **Log invocations.** Add a `plugin_master/ability_executed` action so authors can audit
  what agents did.
- **Destructive abilities need a confirmation flag** in the input schema
  (`"confirm": {"const": true}`) so a model can't delete on a single hallucinated call.

### Local MCP testing

```bash
# WordPress side
wp plugin install mcp-adapter --activate

# Client side — register the site with Claude Code
claude mcp add wordpress --transport http https://example.test/wp-json/mcp/v1 \
  --header "Authorization: Bearer $WP_APP_PASSWORD"
```

Use a WordPress **Application Password** scoped to a dedicated low-privilege user for
testing — never an administrator's.

---

## 4. Calling AI from the plugin — `AI` facade

Core 7.0 exposes the bundled PHP AI Client as `wp_ai_client_prompt()`:

```php
$result = wp_ai_client_prompt( 'Summarize this note in one sentence.' )
	->with_text( $note )
	->generate_text();

if ( is_wp_error( $result ) ) { /* … */ }
```

Provider-agnostic: whichever provider the site owner configured on the WP 7.0 Connectors
screen (OpenAI, Anthropic, Google, Ollama, …) is used. **The plugin should never hardcode a
provider or ask users for an API key** — that's the whole point of the shared
infrastructure.

PluginMaster wrapper — thin, mostly for fallback and error handling:

```php
namespace PluginMaster\Bootstrap\System;

final class AI
{
	public static function available(): bool
	{
		return function_exists( 'wp_ai_client_prompt' )
			|| class_exists( \WordPress\AiClient\AiClient::class );
	}

	public static function text( string $prompt, array $opts = [] ): string
	{
		if ( ! self::available() ) {
			throw new \RuntimeException( 'No AI provider configured.' );
		}

		$builder = wp_ai_client_prompt( $prompt );

		foreach ( $opts['files'] ?? [] as $dataUri ) {
			$builder = $builder->with_file( $dataUri );
		}

		$result = $builder->generate_text();

		if ( is_wp_error( $result ) ) {
			throw new \RuntimeException( $result->get_error_message() );
		}

		return $result;
	}
}
```

Practical notes:

- **Timeouts.** Generation routinely exceeds WordPress's default HTTP timeout. Raise it
  with the `wp_ai_client_default_request_timeout` filter, and **never** call AI
  synchronously inside a page render — dispatch through Action Scheduler or WP-Cron and
  poll from the React admin app.
- **Feature-detect, don't require.** `AI::available()` gates the UI; on a site with no
  provider configured the feature hides rather than errors.
- **Cost is the site owner's.** Every call spends the site owner's provider credits. Gate
  AI features behind an explicit setting, default off.
- **PHP 8.1+** is documented for the AI Client — consistent with the 8.2 floor in
  [03](03-modernization-roadmap.md).

### Composer

```jsonc
"suggest": {
  "wordpress/abilities-api": "Abilities API polyfill for WordPress < 7.0",
  "wordpress/mcp-adapter": "Expose registered abilities as MCP tools (v0.5+)",
  "wordpress/php-ai-client": "Standalone AI client for WordPress < 7.0 (v1.4+)"
}
```

Keep all three in `suggest`, not `require`. On WP 7.0 all of the AI Client is already in
core, and bundling a second copy risks class collisions with other plugins doing the same.

---

## 5. Development-time AI: agent skills for this repo

Separate concern from everything above: making AI coding assistants productive *in this
codebase*.

### 5.1 `CLAUDE.md` at the repo root

Should state the things an assistant cannot infer from the code:

```markdown
# PluginMaster

WordPress plugin development framework. Laravel-flavoured DX over WordPress APIs.

## Architecture
- Declaration files (`routes/`, `hooks/`, `enqueues/`, `abilities/`) are loaded by
  service providers listed in `config/app.php` under `system_providers`.
- Static facades in `bootstrap/System/` accumulate declarations into arrays;
  handlers in `packages/framework/src/Foundation/` drain them and call the real WP functions.
- The DI container is reflection-based auto-wiring. There is no `bind()` before 2.0.

## Conventions
- Controllers extend `PluginMaster\Bootstrap\System\Controller`; `$this->request`
  is injected.
- Callbacks accept `'Controller@method'`, `[Class::class, 'method']`, or a closure.
- Views are dot-paths under `resources/views/`, rendered by `View::render()`.
- Text domain is the literal string `plugin-master`. Never pass a variable to `__()`.
- Never call `session_start()`. Use `Bootstrap\System\Session` (transient-backed).

## Commands
- `composer test` — PHPUnit
- `composer analyse` — PHPStan level 6
- `composer lint` — PHPCS with WordPress standards
- `npm run dev` — Vite dev server (set `PM_VITE_DEV` in wp-config.php)
- `npm run build` — production build
- `npx wp-env start` — local WordPress at localhost:8888

## Gotchas
- Framework packages live in `packages/` and are resolved via Composer path repos.
  Changing them takes effect immediately — no `composer update` needed.
- `assets/` is generated. Never edit files there; edit `resources/`.
```

### 5.2 `.claude/skills/`

Repo-scoped skills that encode the framework's generators, so an assistant writes
idiomatic PluginMaster code instead of generic WordPress code:

| Skill | Purpose |
|---|---|
| `pm-add-rest-route` | Add a route to `routes/api.php` + controller + `args` schema + capability, following the existing group/prefix conventions |
| `pm-add-block` | Scaffold `resources/blocks/<name>/` with `block.json` apiVersion 3, editor script, and an Interactivity API `view.js` |
| `pm-add-ability` | Register an ability, wire the permission callback, and decide the MCP exposure with the security checklist from §3 |
| `pm-add-migration` | Generate a timestamped migration + bump `pm_db_version` |
| `pm-review-wp-security` | Check a diff for the recurring WordPress failure modes: unescaped output, missing nonces, missing capability checks, unprepared SQL, variables in `__()` |

Each skill is a `SKILL.md` with frontmatter (`name`, `description`) plus the concrete
file templates. Ship them in the repo so they're versioned with the framework and travel
to anyone who clones the skeleton.

### 5.3 `php artisan` generators to keep in sync

The CLI already has `make:controller`, `make:middleware`, `make:provider`. Add:
`make:block`, `make:ability`, `make:migration`, `make:setting`, `make:test`. The skills in
5.2 should *call the generators* rather than hand-writing files, so there is one source of
truth for the templates.

---

## Checklist

- [ ] `Ability` facade + `abilities/abilities.php` + `AbilityServiceProvider` + handler
- [ ] Ability callbacks resolved through the DI container
- [ ] `wordpress/abilities-api` polyfill, conditionally bootstrapped, in `suggest`
- [ ] `Api::…->ability()` deriving abilities from REST routes
- [ ] `->exposeToMcp()` opt-in, default off, documented security posture
- [ ] MCP Adapter detection + admin status row
- [ ] `AI` facade over `wp_ai_client_prompt()` with `available()` feature detection
- [ ] Async AI execution pattern documented (never synchronous in a request)
- [ ] `CLAUDE.md`
- [ ] `.claude/skills/` with the five skills above
- [ ] `php artisan make:block|ability|migration|setting|test`

## Sources

- [Build your first AI-Powered WordPress plugin — WP Developer Blog](https://developer.wordpress.org/news/2026/07/build-your-first-ai-powered-wordpress-plugin/)
- [How WordPress 7.0 Is Building the Foundation for AI-Powered Sites](https://wordpress.com/blog/2026/04/08/wordpress-7-0-ai-infrastructure/)
- [WordPress 7.0 ships the AI Client — Abilities API and MCP Adapter](https://jorijn.com/en/blog/wordpress-7-0-abilities-mcp-plugin-developers-learn-first/)
- [WordPress AI Infrastructure: Connectors, MCP & Abilities API Explained](https://crocoblock.com/blog/wordpress-ai-connectors-mcp/)
