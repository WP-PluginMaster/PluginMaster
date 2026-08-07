# 01 — Current Architecture

## Repository layout

The project is split across **nine** repositories. This repo (`emrancu/PluginMaster`) is
the *application skeleton* — the thing a plugin author clones. The framework itself lives
in the `WP-Plugin-Master` GitHub organization and is pulled in via Composer.

| Composer package | Repo | Latest tag | Namespace | Role |
|---|---|---|---|---|
| — (this repo) | `emrancu/PluginMaster` | — | `PluginMaster\App`, `\Bootstrap`, `\Database` | Plugin skeleton + system layer |
| `plugin-master/contracts` | `WP-Plugin-Master/contracts` | 1.0.1 | `PluginMaster\Contracts\` | 23 interfaces, no implementation |
| `plugin-master/foundation` | `WP-Plugin-Master/foundation` | 1.0.5 | `PluginMaster\Foundation\` | DI container + all handlers |
| `plugin-master/db` | `WP-Plugin-Master/db` | 1.0.2 | `PluginMaster\DB\` | Fluent `$wpdb` query builder |
| `plugin-master/request` | `WP-Plugin-Master/request` | 1.0.0 | `PluginMaster\Request\` | Request abstraction |
| `plugin-master/validator` | `WP-Plugin-Master/validator` | 1.0.5 | `PluginMaster\Validator\` | Rule-based validator |
| `plugin-master/schema` | `WP-Plugin-Master/schema` | 1.0.0 | `PluginMaster\Schema\` | `CREATE TABLE` builder |
| `plugin-master/cli` | `WP-Plugin-Master/cli` (+ duplicate `console`) | — | `PluginMaster\Console\` | Symfony Console scaffolder |
| `bundle-master` (npm) | `WP-Plugin-Master/bundle-master` | 1.1.4 | — | Webpack config wrapper |

> Note: `WP-Plugin-Master/console` and `WP-Plugin-Master/cli` are byte-identical clones —
> same `composer.json` (`"name": "plugin-master/cli"`), same commit `85cb45a`. One is dead.

## Boot sequence

```
plugin-master.php
  └─ require vendor/autoload_packages.php        (jetpack-autoloader 2.10.1, pinned exact)
  └─ Bootstrap::boot(__FILE__)
       ├─ Application::getInstance($path)        singleton, extends DependencyInjectionContainer
       │    ├─ setBasePath()                     plugin_dir_path / plugin_basename
       │    ├─ setAppConfig()                    ConfigHandler->resolveData('app')  → config/app.php
       │    └─ setVersion()
       ├─ session_start()                        ← unconditional, see gap analysis
       ├─ register_activation_hook   → Activation::index()
       ├─ register_deactivation_hook → DeActivation::index()
       ├─ add_action('plugins_loaded', fn => $app->boot(), 100)
       └─ Session::destroyFlush()
```

`Application::boot()` iterates `config('system_providers')` then `config('providers')` and
calls `boot()` on each through the container (`$this->call([$class, 'boot'])`), so
providers get constructor + method injection.

## System service providers

Each provider wires a declaration file to a foundation handler:

| Provider | Declaration file | Handler | WP hook |
|---|---|---|---|
| `SideMenuServiceProvider` | `routes/sidemenu.php` | `Foundation\SideMenu\SideMenuHandler` | `admin_menu` |
| `ApiServiceProvider` | `routes/api.php` | `Foundation\Api\ApiHandler` | `rest_api_init` |
| `ActionServiceProvider` | `hooks/action.php` | `Foundation\Action\ActionHandler` | direct `add_action` |
| `ShortcodeServiceProvider` | `hooks/shortcode.php` | `Foundation\Shortcode\ShortcodeHandler` | `add_shortcode` |
| `EnqueueServiceProvider` | `enqueues/enqueue.php` | `Foundation\Enqueue\EnqueueHandler` | `init` (prio 12) → `wp_enqueue_scripts` / `admin_enqueue_scripts` (prio 12) |
| `InitialDataProvider` | — | — | localizes `plugin_master` JS object onto `jquery-core` |

The declaration files use static facades (`Api::`, `SideMenu::`, `Enqueue::`, `Action::`,
`Shortcode::`) that accumulate into an array on a container-managed singleton; the handler
later drains that array and calls the real WordPress functions.

## The DI container

`Foundation\DIC\DependencyInjectionContainer` — ~160 lines, reflection-based:

- `make($class, $params)` — reflects the constructor, recursively resolves class-typed
  params, caches the instance in `$this->instances[$class]`.
- `call($callable, $params)` — resolves `'Controller@method'` / `[$class, 'method']` /
  `[$object, 'method']` via `Foundation\Resolver\CallbackResolver`, then reflects the
  method and invokes it.
- `get($id)` / `has($id)` — PSR-11-shaped but **not** PSR-11 compliant (no
  `NotFoundExceptionInterface`, and `has()` is inverted — see [02](02-gap-analysis.md)).

There is **no binding API**: you cannot `bind(Interface::class, Concrete::class)` or
register a factory closure. Everything is auto-wired concrete classes, which is why
`config/app.php` lists middleware as a name→class map instead of container bindings.

## REST routing

`Bootstrap\System\Api` is the fluent front-end; `Foundation\Api\ApiHandler` does the work.

- `Api::group(['prefix' => …, 'middleware' => …], fn)` — sets static state, runs the
  closure, resets. Not re-entrant (nested groups clobber the parent).
- Route params: `{id}` → `(?P<id>[-\w]+)`, `{id?}` → optional group.
- `Api::dynamic($route, Controller::class)` — one registered route, action segment maps to
  `getProductsName()` style methods via `makeMethodName()`.
- Auth: non-public routes fall back to `current_user_can('manage_options')`; public routes
  get a `permission_callback` that returns `true` unconditionally.
- Middleware: exactly one, resolved to `[$instance, 'handler']` and used *as* the
  `permission_callback`. No chaining, no before/after, no response mutation.

## Views

Two competing implementations:

1. `Bootstrap\System\Helpers\View::render()` — dot-path → `resources/views/<path>.php`,
   `extract()`s data, `include`s the file.
2. `Foundation\View\ViewHandler` — same idea plus a Twig branch. Twig was removed from
   `composer.json` in commit `236bcb5`, but `ViewHandler` and `TwigHandler` still exist
   upstream and still `use Twig\Error\LoaderError`. Dead code that will fatal if reached.

## Data layer

- **`PluginMaster\DB\DB`** — fluent builder over `$wpdb`. Values are bound with `%s`
  placeholders and passed through `$wpdb->prepare($sql, $values)`. Identifiers (table,
  columns, `select()`, `orderBy()`, join conditions) are concatenated raw.
- **`PluginMaster\Schema\Schema`** — `CREATE TABLE` builder, `execute()` guards with
  `SHOW TABLES LIKE %s` and appends `$wpdb->get_charset_collate()`.
- **`database/Migration.php`** — a single static `handler()`, called from activation. No
  versioning, no down migrations, no migration table.

## Front-end today

```js
// webpack.config.js
let builder = require("bundle-master")
module.exports = builder
    .react('resources/js/react/app.js', 'assets/js/react/app.js')
    .vue('resources/js/vue/app.js',   'assets/js/vue/app.js')
    .scss('resources/scss/app.scss',  'assets/css/app.css')
    .init();
```

`bundle-master` is a thin class that maps `.react()/.vue()/.scss()/.js()/.postCss()` onto
prebuilt webpack config objects (`webpack/ReactConfig.js`, `VueConfig.js`, …). Notable:

- React 17 with `ReactDOM.render()` — removed API in React 18+.
- Vue 3.2 with `vue-loader` 17.
- Babel `preset-env` + `preset-react` (classic runtime, requires `import React`).
- Output is written straight into `assets/` and committed to git.
- No manifest, no content hashing, no HMR. Cache-busting is `->version(time())` in
  `enqueues/enqueue.php`, which busts on *every page load*.
- `bundle-master`'s own `package.json` declares its build tools as `devDependencies`, so
  consumers must duplicate webpack/sass/loaders in their own `package.json` — which this
  repo does.

## CLI

`artisan` → `PluginMaster\Console\ConsoleApplication::run(__DIR__)` with three generators:
`ControllerCreateCommand`, `MiddlewareCreateCommand`, `ProviderCreateCommand`.

`plugin-master/cli` is **not listed in `composer.json`**, so `php artisan` fatals on a
fresh install.

## What is good and worth keeping

- The declaration-file model (`routes/`, `hooks/`, `enqueues/`) is genuinely pleasant and
  is the framework's main selling point.
- Contracts are cleanly separated into their own package.
- The service-provider boot cycle is simple and predictable.
- `Schema` and `DB` cover the 90% case of plugin data access with far less ceremony than
  raw `$wpdb`.
- Fluent `Enqueue` with `->dependency()`, `->inFooter()`, `->attributes()` maps neatly onto
  `wp_enqueue_script()` and already supports `script_loader_tag` attribute injection.
