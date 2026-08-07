# 03 — Modernization Roadmap

## Guiding principles

1. **Keep the DX.** The declaration files (`routes/api.php`, `hooks/action.php`,
   `enqueues/enqueue.php`) are the reason to use PluginMaster. Nothing in this plan changes
   how they read.
2. **Stop reimplementing WordPress.** Where core now has a first-class answer (script
   modules, block registration, the Abilities API, the Interactivity API), wrap it — don't
   compete with it.
3. **Additive first, breaking second.** Phase 1 and 2 are backward compatible. The break
   lands once, in 2.0, with a codemod and an upgrade guide.
4. **Every phase ships.** No phase leaves the repo in a state that can't be tagged.

## Target versions

| | Current | Target |
|---|---|---|
| WordPress | unstated | 6.7 min, tested to 7.0.3 |
| PHP | `^7.0\|^8.0` (code needs 7.4) | `^8.2` |
| React | 17.0.2, bundled | 19.x, **externalized to core's handle** |
| Vue | 3.2.31 | 3.5.x, bundled |
| Bundler | webpack 5 via `bundle-master` | Vite 8 |
| Node | unstated | 22 LTS |

Full pinning rationale in [08](08-package-matrix.md).

---

## Phase 0 — Monorepo, then merge to one framework package (1–2 weeks)

**Goal:** be able to change framework code and test it in the same commit — and ship a
single runtime package so version resolution across plugins is atomic.

### Why merge rather than keep seven packages

Packagist download counts on 2026-08-07: contracts 287, request 297, foundation 280,
db 267, validator 258, schema 241, cli 69. A 56-download spread across the six runtime
packages over their entire lifetime, and zero external dependents — every listed dependent
is one of the other PluginMaster packages. **Nobody consumes them standalone.** The split
costs six tag-and-release cycles per change and buys no modularity.

The decisive argument is WordPress-specific. The Jetpack Autoloader resolves versions
**per package**, independently, across every plugin in the PHP process — it builds one
classmap and loads the highest version of each package it finds. With six packages, two
plugins both built on PluginMaster can end up running a combination that was never tested:

```
Plugin A ships:  foundation 2.1 + db 2.1 + request 2.1
Plugin B ships:  foundation 2.4 + db 2.1 + request 2.6
                 ────────────────────────────────────
Actually loaded: foundation 2.4 + db 2.1 + request 2.6   ← never shipped as a set
```

If `foundation` 2.4 calls a `DB` method added in 2.3, that is a fatal on any site running
both plugins, and neither author can reproduce it. One package makes resolution atomic:
one version wins wholesale, and it is a combination that was actually released and tested.
Ordinary Composer applications never hit this because a lockfile guarantees a coherent set;
distributed WordPress plugins have no lockfile at runtime.

### Target structure

Two units. `framework` is one merged library; `pluginmaster` is the current structure,
unchanged in shape, consuming it.

```
plugin-master/                         ← monorepo root
├── packages/
│   ├── framework/                     → plugin-master/framework   (merged library)
│   │   ├── src/
│   │   │   ├── Contracts/             ← was plugin-master/contracts
│   │   │   ├── Foundation/            ← was plugin-master/foundation
│   │   │   ├── DB/                    ← was plugin-master/db
│   │   │   ├── Request/               ← was plugin-master/request
│   │   │   ├── Validator/             ← was plugin-master/validator
│   │   │   └── Schema/                ← was plugin-master/schema
│   │   ├── tests/
│   │   └── composer.json
│   │
│   ├── pluginmaster/                  → the installable plugin (this repo, as-is)
│   │   ├── plugin-master.php
│   │   ├── app/                       Http/{Controllers,Middleware}, Providers
│   │   ├── bootstrap/                 Bootstrap, Activation, DeActivation, System/
│   │   ├── config/                    app.php
│   │   ├── routes/                    api.php, sidemenu.php
│   │   ├── hooks/                     action.php, shortcode.php
│   │   ├── enqueues/                  enqueue.php
│   │   ├── database/                  Migration.php → migrations/
│   │   ├── resources/                 views/, js/, scss/, blocks/
│   │   └── composer.json              requires plugin-master/framework
│   │
│   └── cli/                           → plugin-master/cli  (dev-only; drags symfony/console)
│
└── composer.json                      ← root: path repositories + shared dev tooling
```

**`pluginmaster/` keeps the current layout exactly**, including `bootstrap/System/` — the
`Api`, `Enqueue`, `SideMenu`, `Action`, `Shortcode`, `Session`, `Config` facades and the
system service providers stay where plugin authors already expect them. Nothing about how
the skeleton reads changes; only its `composer.json` does, from six requires down to one.

During the migration the six absorbed packages sit temporarily at `packages/contracts/`,
`packages/db/`, … and empty into `packages/framework/src/` one at a time.

`cli` stays its own package because it pulls `symfony/console`, which has no business in a
production plugin's `vendor/` directory.

**Naming:** the merged library is `plugin-master/framework`, *not* `foundation`.
"Foundation" names the DI-container-and-handlers layer in this architecture; a query
builder and a validator living under it would need explaining forever.

### Merge order — leaf-first down the dependency graph

| # | Package | Depends on | Why this position |
|---|---|---|---|
| 1 | `contracts` | — | Zero deps, everything requires it. Moving it first makes every later step's `require` line simply disappear. |
| 2 | `request` | contracts | Leaf |
| 3 | `schema` | contracts | Leaf |
| 4 | `db` | contracts | Leaf |
| 5 | `validator` | contracts, request | Needs step 2 first |
| 6 | `foundation` | contracts | Last — biggest surface, most churn, keep its history isolated longest |

Each step is one atomic commit: `git mv packages/X/src packages/framework/src/X`, add the
PSR-4 root, delete `packages/X/`, drop the dead `require` line from whatever depended on it,
run tests. Because it is a monorepo, consumer and consumed change together — nothing is
broken between commits.

### Critical: merge packages, keep namespaces

`PluginMaster\DB\DB`, `PluginMaster\Contracts\Api\ApiInterface`,
`PluginMaster\Validator\Validator` all stay exactly where they are. One package, six PSR-4
roots. **No `use` statement in anyone's code changes** — only their `composer.json`.

`packages/framework/composer.json`:

```jsonc
{
  "name": "plugin-master/framework",
  "type": "library",
  "license": "GPL-2.0-or-later",
  "require": { "php": "^8.2", "psr/container": "^2.0", "ext-json": "*" },
  "autoload": {
    "psr-4": {
      "PluginMaster\\Contracts\\":  "src/Contracts/",
      "PluginMaster\\Foundation\\": "src/Foundation/",
      "PluginMaster\\DB\\":         "src/DB/",
      "PluginMaster\\Request\\":    "src/Request/",
      "PluginMaster\\Validator\\":  "src/Validator/",
      "PluginMaster\\Schema\\":     "src/Schema/"
    }
  },
  "replace": {
    "plugin-master/contracts":  "self.version",
    "plugin-master/foundation": "self.version",
    "plugin-master/db":         "self.version",
    "plugin-master/request":    "self.version",
    "plugin-master/validator":  "self.version",
    "plugin-master/schema":     "self.version"
  }
}
```

`replace` is the migration mechanism: anyone still requiring `plugin-master/db: ^1.0`
resolves to the new package instead of hitting a conflict.

`packages/pluginmaster/composer.json` stays publishable — **no path repositories in it**.
Six requires collapse to one:

```jsonc
{
  "name": "plugin-master/plugin-master",
  "type": "project",
  "license": "GPL-2.0-or-later",
  "require": {
    "php": "^8.2",
    "plugin-master/framework": "^2.0",
    "automattic/jetpack-autoloader": "^5.0"
  },
  "require-dev": { "plugin-master/cli": "^2.0" },
  "autoload": {
    "files": [ "bootstrap/System/Helpers/helpers.php" ],
    "psr-4": {
      "PluginMaster\\App\\":       "app/",
      "PluginMaster\\Bootstrap\\": "bootstrap/",
      "PluginMaster\\Database\\":  "database/"
    }
  }
}
```

The `autoload` block is unchanged from today — `PluginMaster\Bootstrap\System\*` still
resolves out of `pluginmaster/bootstrap/`, so the facades keep working untouched.

Root `composer.json` carries the path repositories, so local framework edits take effect
with no `composer update`:

```jsonc
"repositories": [
  { "type": "path", "url": "packages/*", "options": { "symlink": true } }
]
```

Keep path repositories at the root only and install from the root during development. If
they leak into `packages/pluginmaster/composer.json`, every user's install breaks.

### Task list

- Import this repo to `packages/pluginmaster/` and each library repo to `packages/<name>/`
  with `git subtree add --prefix=packages/<name> <url> master`, so `git log --follow` and
  `git blame` survive the move.
- Create `packages/framework/` with the six PSR-4 roots and the `replace` block.
- Execute the six merge steps in the order above.
- Collapse `packages/pluginmaster/composer.json` from six requires to one.
- Publish `plugin-master/framework` 2.0.0 **before** touching the old packages.
- Mark the six old packages `"abandoned": "plugin-master/framework"` on Packagist.
- Split-publish `plugin-master/framework` and `plugin-master/cli` only — two targets
  instead of seven, via
  [`symplify/monorepo-builder`](https://github.com/symplify/monorepo-builder) or
  `danharrin/monorepo-split-github-action`.
- **Archive `WP-Plugin-Master/console`** (byte-identical duplicate of `cli`, same commit
  `85cb45a`, both declaring `"name": "plugin-master/cli"`).
- Add `plugin-master/cli` to `pluginmaster`'s `require-dev` so `php artisan` works (fixes A9).

**Exit criteria:** `composer install && php artisan list` works from a fresh clone of the
monorepo root; `packages/pluginmaster/` resolves `plugin-master/framework` from
`packages/framework/` by symlink, so editing framework source takes effect with no
`composer update`; a `use PluginMaster\DB\DB;` written against 1.x still resolves unchanged.

---

## Phase 1 — Stop the bleeding (1–2 weeks, patch release 1.1)

Fix everything in gap-analysis rank 1 and 2. All backward compatible.

| Task | File(s) | Ref |
|---|---|---|
| Buffer view output, return string | `packages/pluginmaster/bootstrap/System/Helpers/View.php` | A1 |
| Fix `has()`; make it PSR-11 correct | `packages/framework/src/Foundation/DIC/` | A2 |
| Rewrite `getMethodDependency()` / `getClassDependencies()` for PHP 8: `isBuiltin()`, defaults, union/intersection types, no `getClass()` | same | A3 |
| Fix `groupBy()` → `$groupQuery`, wire it into the SELECT assembly | `packages/framework/src/DB/DB.php` | A4 |
| `protected array $data = [];` on `Enqueue` and `SideMenu`; make `getData()` public, drop `__call()` | `packages/pluginmaster/bootstrap/System/{Enqueue,SideMenu}.php` | A5, A6 |
| Delete `Foundation\View\ViewHandler` + `TwigHandler` | `packages/framework/src/Foundation/View/` | A7 |
| Fix `js/js/vue/app.js` typo | `packages/pluginmaster/enqueues/enqueue.php` | A8 |
| **Remove `session_start()`**; reimplement `Session` on transients, opt-in via config | `packages/pluginmaster/bootstrap/{Bootstrap.php,System/Session.php}` | B1 |
| Nonce-verify public write routes by default | `packages/framework/src/Foundation/Api/ApiHandler.php` | B3 |
| `wp_unslash()` on ingest + typed sanitizing accessors | `packages/framework/src/Request/Request.php` | B4 |
| Complete the plugin header; resolve GPL-3.0 vs MIT | `packages/pluginmaster/{plugin-master.php,composer.json}` | B5 |
| Move `jetpack-autoloader` to `require`, `^5.0`, guard the require | `packages/pluginmaster/{composer.json,plugin-master.php}` | C2 |
| `minimum-stability: stable`, `platform.php: 8.2.0`, bump `php` to `^8.2` everywhere | all `composer.json` | C1, C3, C4 |

### `Session` replacement sketch

```php
namespace PluginMaster\Bootstrap\System;

final class Session
{
    private const PREFIX = 'pm_sess_';

    private static function key(): string
    {
        $token = \function_exists( 'wp_get_session_token' ) ? wp_get_session_token() : '';
        if ( ! $token ) {
            $token = isset( $_COOKIE['pm_sid'] ) ? sanitize_key( wp_unslash( $_COOKIE['pm_sid'] ) ) : '';
        }
        return self::PREFIX . md5( $token ?: 'anon' );
    }

    public static function put( string $key, $value, int $ttl = HOUR_IN_SECONDS ): void
    {
        $bag = get_transient( self::key() ) ?: [];
        $bag[ $key ] = $value;
        set_transient( self::key(), $bag, $ttl );
    }

    public static function get( string $key, $default = null ) { /* … */ }
    public static function flash( string $key, $value ): void   { /* … */ }
}
```

No cookie is set for logged-in users (the auth cookie already identifies them), so page
caching for anonymous visitors is preserved.

### Request accessors sketch

```php
public function string( string $key, string $default = '' ): string
{
    return sanitize_text_field( (string) ( $this->data[ $key ] ?? $default ) );
}

public function int( string $key, int $default = 0 ): int      { /* … */ }
public function email( string $key ): string                    { /* sanitize_email */ }
public function url( string $key ): string                      { /* esc_url_raw   */ }
public function raw( string $key )                              { /* explicit opt-out */ }
```

`all()` and `get()` stay for compatibility but get `@deprecated` docblocks pointing at the
typed accessors.

**Exit criteria:** clean PHPCS/WPCS run on `bootstrap/` and `app/`; the demo plugin
activates and renders all three admin pages on WordPress 7.0.3 with `WP_DEBUG` on and no
notices.

---

## Phase 2 — Vite build pipeline (1–2 weeks, minor release 1.2)

Detailed in [04](04-build-pipeline-vite.md). Summary:

- Replace webpack + `bundle-master` with Vite 8 + `@kucrut/vite-for-wp`.
- React 17 → 19, **externalized** to WordPress core's `react` / `react-dom` handles so only
  one React runs on the page.
- Vue 3.2 → 3.5, bundled (core doesn't ship Vue).
- Manifest-driven enqueueing: `Enqueue::vite('react/app.jsx')` reads the build manifest,
  resolves the hashed filename and dependency array, and in dev mode points at the Vite dev
  server for HMR.
- `assets/` moves to `build/` and goes into `.gitignore`.

Backward compatible: the existing `Enqueue::admin()->script('js/react/app.js')` API keeps
working for hand-written files.

---

## Phase 3 — WordPress 7.x surface (2–3 weeks, minor release 1.3)

Detailed in [05](05-wordpress-7-alignment.md).

1. **i18n** — `load_plugin_textdomain()`, literal text domains everywhere, `/languages`,
   `wp_set_script_translations()`, `wp i18n make-pot` in the build.
2. **Blocks** — a `Block` facade + `blocks/` declaration directory that wraps
   `register_block_type()` and `wp_register_block_metadata_collection()`, with `block.json`
   generated or hand-written and built by Vite.
3. **Interactivity API** — first-class support for `viewScriptModule`, `wp_interactivity_state()`,
   and `data-wp-*` directives, so authors get front-end interactivity without shipping a
   framework at all.
4. **Script modules** — wrap `wp_register_script_module()` / `wp_enqueue_script_module()`
   as `Enqueue::module()`.
5. **Migrations** — replace the single static `Migration::handler()` with versioned
   migrations (`database/migrations/2026_08_07_create_notes_table.php`), a `pm_db_version`
   option, an upgrade routine on `plugins_loaded`, and `php artisan migrate` /
   `make:migration`.
6. **`uninstall.php`** and a `readme.txt` template.
7. **Settings API wrapper** — most plugins need options pages; `Setting::group()` over
   `register_setting()` with `show_in_rest` so options are REST-addressable.

---

## Phase 4 — AI, Abilities and MCP (2–3 weeks, minor release 1.4)

Detailed in [06](06-ai-abilities-mcp.md).

1. `abilities/` declaration file + `Ability::` facade over `wp_register_ability()`.
2. Auto-derive abilities from existing REST routes: `Api::get(...)->ability('…')`.
3. `wordpress/mcp-adapter` as a suggested dependency; abilities marked
   `meta.mcp.public` are exposed as MCP tools with zero extra code.
4. `AI::prompt()` facade over `wp_ai_client_prompt()` with a graceful fallback to the
   standalone `wordpress/php-ai-client` on WordPress < 7.0.
5. Repo-side **agent skills**: `CLAUDE.md` + `.claude/skills/` so AI coding assistants know
   the framework's conventions.

---

## Phase 5 — Quality and 2.0 (ongoing)

Detailed in [07](07-tooling-testing-ci.md).

- Container binding API (`bind`, `singleton`, `instance`, `alias`) — **prerequisite for
  testability**, and the one change that justifies a major version.
- Middleware pipeline (chained, before/after, response mutation) replacing the
  single-middleware-as-permission-callback hack.
- PHPStan level 6 + WPCS + PHPUnit/Pest + `wp-env` + Playwright + GitHub Actions.
- Release automation producing a `.zip` with `--no-dev` vendor and built assets.

### 2.0 breaking changes (batched, with codemod)

| Break | Replacement |
|---|---|
| PHP floor 7.4 → 8.2 | — |
| `Request::get()` returns unsanitized | typed accessors; `->raw()` to opt out |
| `View::render()` returns instead of echoing | `View::render()` echoes, `View::capture()` returns |
| `Foundation\View\*` removed | `Bootstrap\System\Helpers\View` |
| Sessions off by default | `config('session.driver')` |
| `assets/` → `build/` | manifest-driven `Enqueue::vite()` |
| Container auto-wires only | explicit `bind()` for interfaces |

---

## Timeline

```
Week  1  ██ Phase 0  monorepo
Week  2-3 ████ Phase 1  defect + security fixes        → 1.1
Week  4-5 ████ Phase 2  Vite / React 19 / Vue 3.5      → 1.2
Week  6-8 ██████ Phase 3  WP 7 surface (blocks, i18n)  → 1.3
Week  9-11 ██████ Phase 4  Abilities / MCP / AI        → 1.4
Week 12+  ████████ Phase 5  quality + 2.0
```

Phases 2 and 3 can overlap if two people are working; Phase 4 depends on Phase 3's block
work only for the demo, not structurally.
