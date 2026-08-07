# 05 — WordPress 7.x Alignment

Current WordPress at time of writing: **7.0.3** (`api.wordpress.org/core/version-check/1.7/`),
minimum PHP 7.4, minimum MySQL 5.5.5.

Target for PluginMaster: **Requires at least 6.7, Requires PHP 8.2, tested to 7.0.3.**

Why 6.7 and not 7.0 as the floor: script modules (6.5), the Interactivity API (6.5), and
`wp_register_block_metadata_collection()` (6.7) are all available by then, and 6.7 still
covers a large share of live installs. Features that genuinely need 7.0 (the Abilities API,
`wp_ai_client_prompt()`) get feature-detected — see [06](06-ai-abilities-mcp.md).

---

## 1. Plugin header

```php
<?php
/**
 * Plugin Name:       Plugin Master
 * Plugin URI:        https://wppluginmaster.com
 * Description:       PluginMaster is an application development framework for WordPress plugins.
 * Version:           2.0.0
 * Requires at least: 6.7
 * Requires PHP:      8.2
 * Author:            Plugin Master
 * Author URI:        https://wppluginmaster.com
 * License:           GPL-2.0-or-later
 * License URI:       https://www.gnu.org/licenses/gpl-2.0.html
 * Text Domain:       plugin-master
 * Domain Path:       /languages
 * Update URI:        false
 *
 * @package PluginMaster
 */

defined( 'ABSPATH' ) || exit;

$pm_autoload = __DIR__ . '/vendor/autoload_packages.php';
if ( ! is_readable( $pm_autoload ) ) {
	add_action( 'admin_notices', static function () {
		echo '<div class="notice notice-error"><p>'
			. esc_html__( 'Plugin Master: run "composer install" before activating.', 'plugin-master' )
			. '</p></div>';
	} );
	return;
}
require_once $pm_autoload;

PluginMaster\Bootstrap\Bootstrap::boot( __FILE__ );
```

Two things to settle:

- **`Text Domain`** must be the slug `plugin-master`, matching the plugin folder name. The
  current value (`Plugin Master`, with a space) is invalid.
- **Licence.** `plugin-master.php` says GPL-3.0, `composer.json` says MIT. WordPress.org
  requires GPL-2.0-or-later or compatible; GPL-3.0 is *not* compatible with GPL-2.0-only
  code. **Recommendation: GPL-2.0-or-later across the board**, and update `composer.json`
  to match. If the framework packages are meant to stay MIT (MIT is GPL-compatible), that's
  fine — but the shipped plugin must be GPL.

---

## 2. Internationalization

Three separate fixes (gap B2):

### 2.1 Load the text domain

Since WP 4.6 core auto-loads .org-hosted translations, and WP 6.7 warns if you call
`load_plugin_textdomain()` too early. Register on `init`:

```php
add_action( 'init', static function () {
	load_plugin_textdomain(
		'plugin-master',
		false,
		dirname( plugin_basename( PM_PLUGIN_FILE ) ) . '/languages'
	);
} );
```

### 2.2 Stop passing variables to `__()`

`Foundation\SideMenu\SideMenuHandler` currently does:

```php
$pageTitle = __( $sidemenu['title'], $this->appInstance->config( 'slug' ) );   // ✗
```

Neither argument is a literal, so `wp i18n make-pot` extracts nothing and the string can
never be translated. Two problems: dynamic string, and dynamic text domain.

**Fix:** the framework must not translate developer-supplied strings at all. The *author*
translates them in their own declaration file, with their own literal text domain:

```php
// routes/sidemenu.php — author's code, extractable
SideMenu::parent( __( 'Plugin Master', 'plugin-master' ) )
	->menuTitle( __( 'Home | Plugin Master', 'plugin-master' ) )
	->child( __( 'Home', 'plugin-master' ), 'pluginmaster-home' )
	->callback( 'SideMenuController@home' );
```

and `SideMenuHandler` passes the value straight to `add_menu_page()`. Same change applies
anywhere else the framework wraps author strings in `__()`.

### 2.3 JS translations

```php
wp_set_script_translations( $handle, 'plugin-master', PM_PATH . '/languages' );
```

Build step: `npm run makepot && npm run makejson` (see [04](04-build-pipeline-vite.md)).

---

## 3. Blocks

The biggest functional gap. Design a `Block` facade consistent with the rest of the
framework.

`blocks/blocks.php` (new declaration file, loaded by a new `BlockServiceProvider`):

```php
<?php
use PluginMaster\Bootstrap\System\Block;
use PluginMaster\App\Http\Controllers\Blocks\NoticeBlockController;

// Static block — metadata lives in build/blocks/notice/block.json
Block::register( 'notice' );

// Dynamic block — server-rendered through a controller
Block::register( 'stats' )->render( NoticeBlockController::class . '@render' );

// Block category
Block::category( 'plugin-master', __( 'Plugin Master', 'plugin-master' ) );

// Block bindings source (WP 6.5+)
Block::binding( 'plugin-master/meta', NoticeBlockController::class . '@binding' );
```

Handler responsibilities:

- On `init`, call `wp_register_block_metadata_collection( PM_PATH . '/build/blocks', PM_PATH . '/build/blocks/blocks-manifest.php' )`
  (WP 6.7+) for a single-file metadata read instead of N `block.json` reads, falling back to
  per-block `register_block_type()` on older versions.
- Resolve `render` callbacks through the container using the existing `CallbackResolver`,
  so block render callbacks get DI exactly like controllers do.
- Hook `block_categories_all` for categories.
- Hook `register_block_bindings_source()` for bindings.

`resources/blocks/notice/block.json`:

```json
{
	"$schema": "https://schemas.wp.org/trunk/block.json",
	"apiVersion": 3,
	"name": "plugin-master/notice",
	"title": "Notice",
	"category": "plugin-master",
	"icon": "info",
	"textdomain": "plugin-master",
	"editorScript": "file:./index.js",
	"style": "file:./style.css",
	"viewScriptModule": "file:./view.js"
}
```

`apiVersion: 3` is required — it opts the block into the iframed editor, which WordPress
7.0 makes unconditional for the post editor. Blocks still on apiVersion 1/2 render in a
compatibility path that is being removed.

Build: `@wordpress/scripts` handles `block.json` + `*.asset.php` natively. Add a second
npm script rather than forcing Vite to reimplement it:

```jsonc
"build:blocks": "wp-scripts build --webpack-src-dir=resources/blocks --output-path=build/blocks",
"build": "npm run build:blocks && vite build"
```

---

## 4. Interactivity API

The Interactivity API (stable since 6.5, used by core's Search, Query, Navigation and File
blocks) is how front-end interactivity is meant to be written in 2026 — no React or Vue
shipped to visitors at all.

PHP side:

```php
wp_interactivity_state( 'plugin-master', [
	'apiEndpoint' => rest_url( 'PluginMaster/v1' ),
	'isOpen'      => false,
] );
```

Markup:

```php
<div
	data-wp-interactive="plugin-master"
	<?php echo wp_interactivity_data_wp_context( [ 'count' => 0 ] ); ?>
>
	<button data-wp-on--click="actions.increment">
		<?php esc_html_e( 'Increment', 'plugin-master' ); ?>
	</button>
	<span data-wp-text="context.count"></span>
</div>
```

`resources/blocks/notice/view.js`:

```js
import { store, getContext } from '@wordpress/interactivity';

store( 'plugin-master', {
	actions: {
		increment() {
			getContext().count += 1;
		},
	},
} );
```

Framework support needed:

- `Enqueue::module( 'blocks/notice/view' )` wrapping `wp_enqueue_script_module()`.
- An `Interactivity::state( $namespace, array $state )` helper that can be called from a
  service provider or controller.
- A `View` helper for `wp_interactivity_data_wp_context()`.

**Guidance for the docs:** React/Vue for *admin screens* (settings, dashboards, complex
forms); Interactivity API for *front-end* behaviour. Shipping Vue to every visitor for a
toggle is the wrong trade in 2026.

---

## 5. Script modules

`wp_register_script_module()` / `wp_enqueue_script_module()` (WP 6.5+) handle ESM, import
maps, and static vs dynamic dependencies. This is the correct target for Vite output.

```php
Enqueue::admin()->module( 'react/app' )
	->dependsOn( [ '@wordpress/interactivity' ] );   // static dep
```

maps to:

```php
wp_register_script_module( $id, $src, $deps, $version );
wp_enqueue_script_module( $id );
```

Fall back to `wp_enqueue_script()` with `attributes(['type' => 'module'])` on WP < 6.5.

---

## 6. REST API hardening

Beyond gap B3/B4:

| Change | Detail |
|---|---|
| Schema per route | `Api::post('notes', …)->args([...])` → `register_rest_route`'s `args` with `validate_callback` / `sanitize_callback` per field. Core then validates before your controller runs. |
| Middleware chain | Replace the single-middleware-as-`permission_callback` with a real pipeline: `permission_callback` runs auth middleware; a `rest_pre_dispatch` filter runs the rest. |
| Nonce by default | Public write routes verify `X-WP-Nonce` unless `->withoutNonce()`. |
| Capability mapping | `Api::get(...)->can('edit_posts')` instead of the hardcoded `manage_options` default. |
| Rate limiting | Optional `->throttle(60, MINUTE_IN_SECONDS)` using transients — useful for public endpoints. |
| `_fields` / pagination | Wrap `WP_REST_Response` with `X-WP-Total` / `X-WP-TotalPages` helpers. |

Also fix `Api::group()` re-entrancy (gap F4) by pushing/popping a stack instead of
resetting to `null`.

---

## 7. Database migrations

Replace the single static `Migration::handler()`:

```
database/
├── migrations/
│   ├── 2026_08_07_120000_create_notes_table.php
│   └── 2026_08_14_090000_add_status_to_notes.php
└── Migrator.php
```

```php
final class CreateNotesTable implements Migration
{
	public function up(): void
	{
		Schema::create( 'pm_notes', function ( Schema $t ) {
			$t->bigIntIncrements( 'id' );
			$t->bigInt( 'user_id' )->unsigned();
			$t->text( 'note' )->nullable();
			$t->enum( 'status', [ 'active', 'completed' ] );
			$t->timestamp( 'created_at' )->default( 'current_timestamp' );
			$t->timestamp( 'updated_at' )->nullable()->onUpdateTimeStamp();
		} )->execute();
	}

	public function down(): void
	{
		Schema::drop( 'pm_notes' );
	}
}
```

- Version tracked in the `pm_db_version` option.
- Run on activation **and** on `plugins_loaded` (activation hooks don't fire on plugin
  *update*, which is the classic WordPress migration bug).
- `Schema::drop()` and `Schema::table()` (ALTER) need to be added to `packages/framework/src/Schema/`,
  which today only supports `CREATE`.
- `php artisan make:migration` / `migrate` / `migrate:rollback`.
- Multisite: run per-site on `wp_initialize_site`, and provide `--network` handling.

---

## 8. `uninstall.php`

```php
<?php
defined( 'WP_UNINSTALL_PLUGIN' ) || exit;

require_once __DIR__ . '/vendor/autoload_packages.php';

PluginMaster\Bootstrap\Uninstall::run();
```

`Uninstall::run()` should be config-driven — `config/app.php` gains:

```php
'uninstall' => [
	'drop_tables'  => false,   // destructive; opt in
	'delete_options' => [ 'pm_db_version', 'pm_settings' ],
	'delete_user_meta' => [ 'pm_dismissed_notices' ],
],
```

Must handle multisite (`get_sites()` loop) and must be safe to run twice.

---

## 9. Settings API wrapper

Most plugins need an options screen. Wrapping `register_setting()` with
`show_in_rest` makes options readable by both the React admin app *and* MCP clients
(see [06](06-ai-abilities-mcp.md)) for free:

```php
// config/settings.php
Setting::group( 'plugin_master' )
	->option( 'api_key' )->type( 'string' )->default( '' )->sanitize( 'sanitize_text_field' )->showInRest()
	->option( 'enabled' )->type( 'boolean' )->default( true )->showInRest();
```

---

## 10. `readme.txt`

```
=== Plugin Master ===
Contributors:      emrancu
Tags:              framework, plugin development, mvc, rest api
Requires at least: 6.7
Tested up to:      7.0
Requires PHP:      8.2
Stable tag:        2.0.0
License:           GPLv2 or later
License URI:       https://www.gnu.org/licenses/gpl-2.0.html
```

Keep `Tested up to` current — .org shows a warning banner when it falls more than two
major versions behind.

---

## Checklist

- [ ] Plugin header complete; licence reconciled to GPL-2.0-or-later
- [ ] `load_plugin_textdomain()` on `init`; `/languages` created
- [ ] All `__()` calls use literal strings **and** literal text domains
- [ ] `wp_set_script_translations()` wired for React/Vue bundles
- [ ] `Block` facade + `blocks/` declaration file + `BlockServiceProvider`
- [ ] `block.json` at `apiVersion: 3`
- [ ] `wp_register_block_metadata_collection()` with 6.5/6.6 fallback
- [ ] `Enqueue::module()` over `wp_enqueue_script_module()`
- [ ] Interactivity API demo block replacing one of the SPA demos
- [ ] REST: per-route `args` schema, nonce default, `can()` capability, middleware chain
- [ ] Versioned migrations + upgrade-safe runner + multisite
- [ ] `uninstall.php` + config-driven cleanup
- [ ] `Setting` facade
- [ ] `readme.txt`

## Sources

- [WordPress core version check API](https://api.wordpress.org/core/version-check/1.7/)
- [Interactivity API Reference](https://developer.wordpress.org/block-editor/reference-guides/interactivity-api/)
- [What's new for developers (January 2026)](https://developer.wordpress.org/news/2026/01/whats-new-for-developers-january-2026/)
- [What's new for developers (March 2026)](https://developer.wordpress.org/news/2026/03/whats-new-for-developers-march-2026/)
