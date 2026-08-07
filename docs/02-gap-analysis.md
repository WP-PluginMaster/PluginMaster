# 02 — Gap Analysis

Findings from reading this repo plus all eight upstream packages. Severity is from the
point of view of *a plugin author shipping to WordPress.org on WordPress 7.0.3*.

Legend: 🔴 blocker · 🟠 significant · 🟡 cleanup

---

## A. Runtime defects

### 🔴 A1 — `View::render()` declares `: string` but returns `int`

`bootstrap/System/Helpers/View.php`:

```php
protected function resolvePHP(string $path, array $data = []): string
{
    if (count($data)) { extract($data); }
    return include App::get()->viewPath() . $path . '.php';   // include returns int(1)
}
```

`include` evaluates to `1` unless the included file has a top-level `return`. Under PHP 8
this is a `TypeError` on every render. `SideMenuController::home(): string` propagates it.

**Fix:** buffer and return the output.

```php
protected function resolvePHP(string $path, array $data = []): string
{
    if ($data) { extract($data, EXTR_SKIP); }
    ob_start();
    include $this->viewPath . $path . '.php';
    return (string) ob_get_clean();
}
```

Then decide, once, whether `render()` **echoes** (admin page callbacks need this) or
**returns** (shortcodes need this) and give the other behaviour its own method
(`View::render()` vs `View::capture()`).

### 🔴 A2 — `DependencyInjectionContainer::has()` returns the opposite of the truth

```php
public function has(string $id): bool
{
    if (!isset($this->instances[$id])) { return true; }   // ← inverted
    return false;
}
```

Also semantically wrong: `has()` should report *resolvability*, not "already
instantiated". PSR-11 compliance requires `class_exists($id) || isset($this->instances[$id])`.

### 🔴 A3 — Method injection breaks on any scalar-typed parameter

```php
// getMethodDependency()
if ($type instanceof ReflectionNamedType) {
    $name = $param->getClass()->newInstance();   // no isBuiltin() check
    $dependencies[] = $name;
}
```

Two problems: (1) `string $foo` hits `getClass()` → `null` → fatal; (2)
`ReflectionParameter::getClass()` is deprecated since PHP 8.0. It also ignores
`$parameters` entirely for typed params, so you cannot pass a typed argument by name.

`getClassDependencies()` has the same `getClass()` fallback in its else-branch.

**Fix:** mirror the constructor path — `!$type->isBuiltin()` → `make()`, else look in
`$parameters` by name, else use the default, else throw. Also handle `ReflectionUnionType`
and `ReflectionIntersectionType` (currently they silently fall through to the "not a named
type" branch and throw "Can not resolve parameters").

### 🟠 A4 — `DB::groupBy()` writes to the wrong property

```php
public function groupBy(string $column): self
{
    $this->orderQuery = " GROUP BY " . $column . " ";   // should be $this->groupQuery
    return $this;
}
```

Silently destroys any `orderBy()` set earlier, and `$groupQuery` is never populated
anywhere — so `GROUP BY` is either lost or corrupts `ORDER BY`.

### 🟠 A5 — `Enqueue::$data` is an uninitialized typed property

```php
protected array $data;                                    // no default
private function getCurrentIndex(): int { return count($this->data) - 1; }
```

Calling `->dependency()` / `->inFooter()` / `->version()` before any `script()` or
`style()` throws *"Typed property must not be accessed before initialization"*. Same for
`SideMenu`. Initialize to `[]`.

### 🟠 A6 — `Enqueue::$hook` is `static` on a shared singleton

`Enqueue::front()` and `Enqueue::admin()` both return the *same* instance and only mutate a
static `$hook`. It happens to work because the hook is copied into each row at push time,
but any refactor that reads `static::$hook` later will silently mis-target. There is also
`__call()` acting as a backdoor to the `private getData()` — make it `public` and drop the
magic method.

### 🟠 A7 — `Foundation\View\ViewHandler` still imports Twig

Commit `236bcb5` ("remove twig support") removed the Composer dependency but the upstream
`foundation` package still ships `View/ViewHandler.php` and `View/TwigHandler.php` with
`use Twig\Error\LoaderError;`. Any code path reaching `resolveTwig()` fatals with
"Class Twig\\Environment not found".

### 🟡 A8 — Typo in the shipped enqueue file

`enqueues/enqueue.php` line 6: `script('js/js/vue/app.js')` — double `js/`. The Vue bundle
is never loaded, which is why only the React demo page works.

### 🟡 A9 — `php artisan` fatals on a clean install

`artisan` requires `PluginMaster\Console\ConsoleApplication`, but `plugin-master/cli` is in
neither `require` nor `require-dev`.

### 🟡 A10 — Two identical upstream repos

`WP-Plugin-Master/console` and `WP-Plugin-Master/cli` are the same code at the same commit,
both declaring `"name": "plugin-master/cli"`. Archive one.

---

## B. WordPress compliance

### 🔴 B1 — `session_start()` on every request

```php
if (session_status() === PHP_SESSION_NONE) { session_start(); }
```

This runs in `Bootstrap::boot()`, before `plugins_loaded`, on *every* request including
REST, admin-ajax, cron and the front end. Consequences:

- Sends a `Set-Cookie` header on every response → defeats page caching (Varnish, Cloudflare,
  WP Super Cache, hosting-level caches all bypass on cookies).
- Locks `sess_*` files, serializing concurrent requests for the same visitor.
- WordPress.org plugin review and every managed host (WP Engine, Pantheon, Kinsta) flag it.

**Fix:** delete it. Reimplement `Bootstrap\System\Session` on transients keyed by
`wp_get_session_token()` for logged-in users, or a short-lived cookie-free transient for
flash messages. Make it opt-in via `config/app.php` if anyone depends on it.

### 🔴 B2 — No i18n

- `load_plugin_textdomain()` is never called, and there is no `/languages` directory.
- `SideMenuHandler` calls `__($sidemenu['title'], $slug)` — a **variable** as the first
  argument. `wp i18n make-pot` and GlotPress cannot extract those strings, so they can
  never be translated. The text domain must also be a **literal**, not a runtime value.
- No `wp_set_script_translations()` for JS strings.

Since WP 4.6 core auto-loads translations from `wp-content/languages/plugins/` for
WordPress.org-hosted plugins, so the fix is mostly: use literal `__( 'string', 'plugin-master' )`
everywhere and let the framework pass through untranslated developer-supplied titles.

### 🔴 B3 — Public REST routes have no nonce verification

```php
public function publicApi(): bool { return true; }
```

Combined with `Request` reading `$_POST`/`php://input` raw, a public `Api::post()` route is
a CSRF hole the moment it writes anything. `InitialDataProvider` already localizes a
`wp_rest` nonce — nothing consumes it.

**Fix:** default `permission_callback` for public *write* methods should verify
`X-WP-Nonce`; give authors `Api::post(...)->withoutNonce()` as the explicit escape hatch.

### 🟠 B4 — No input sanitization anywhere

`PluginMaster\Request\Request` copies `$_GET`, `$_POST` and the decoded JSON body verbatim
into `$this->data`. WordPress adds slashes to superglobals, so values are *also*
slash-escaped. There is no `wp_unslash()` and no sanitizer.

**Fix:** `wp_unslash()` on ingest; add `$request->string('key')`, `->int()`, `->email()`,
`->url()`, `->raw()` typed accessors that apply the matching `sanitize_*` function.

### 🟠 B5 — Plugin header is incomplete and the licence contradicts itself

`plugin-master.php` declares `License: GPL-3.0` while `composer.json` says `"license": "MIT"`.
Missing headers that WordPress 7.x and the .org directory expect:

```
 * Requires at least: 6.7
 * Requires PHP:      8.2
 * Requires Plugins:
 * Update URI:        false
 * Text Domain:       plugin-master
 * Domain Path:       /languages
```

Also `Text Domain: Plugin Master` is invalid — it must be the slug (`plugin-master`), and it
must match the folder name.

### 🟠 B6 — No `uninstall.php`, no `readme.txt`

Activation creates tables; nothing ever removes them or the options. WordPress.org requires
a `readme.txt` with `Tested up to:`.

### 🟠 B7 — Nothing for blocks or the Interactivity API

No `block.json`, no `register_block_type()`, no `wp-scripts build`-compatible asset
manifest, no `viewScriptModule`. For a 2026 plugin framework this is the single biggest
functional gap — see [05](05-wordpress-7-alignment.md).

### 🟡 B8 — Cache-busting with `time()`

`Enqueue::admin()->style('css/app.css')->version(time())` changes the URL on every request,
guaranteeing a 100% browser-cache miss rate. Replace with a build manifest hash.

### 🟡 B9 — `InitialDataProvider` localizes onto `jquery-core`

This force-loads jQuery on every admin *and* front-end page just to carry a settings
object. Use `wp_add_inline_script()` on your own handle, or better, `wp_localize_script()`
against the actual app handle.

---

## C. PHP / dependency baseline

### 🔴 C1 — Declared PHP range does not match the code

`composer.json` says `"php": "^7.0|^8.0"`. The code uses typed properties, nullable class
types (`?self`), and arrow-ish syntax that require **7.4+**. `foundation` and `contracts`
already correctly declare `^7.4|^8.0`.

Recommended new floor: **PHP 8.2**. Rationale: 8.1 reached end-of-life in December 2025;
8.2 has security support through 2026; WordPress 7.0's own minimum is 7.4 but the AI stack
(`wp_ai_client_prompt()`) documents PHP 8.1+. Targeting 8.2 unlocks readonly properties,
enums, `never`, and first-class callable syntax across the whole framework.

### 🟠 C2 — `jetpack-autoloader` pinned to an exact 4-year-old version

`"automattic/jetpack-autoloader": "2.10.1"` — exact pin, in `require-dev`, but
`plugin-master.php` requires `vendor/autoload_packages.php` at **runtime**. If anyone
installs with `--no-dev`, the plugin fatals on line 1.

**Fix:** move to `require`, loosen to `^5.0`, and guard:

```php
$autoload = __DIR__ . '/vendor/autoload_packages.php';
if ( ! is_readable( $autoload ) ) { return; }
require_once $autoload;
```

### 🟠 C3 — `minimum-stability: dev`

`composer.json` sets `"minimum-stability": "dev"` with `"prefer-stable": true`. The
`prefer-stable` flag saves it in practice, but `dev` minimum stability on a distributed
plugin means a transitive `dev-master` can land in someone's release build. Set
`"minimum-stability": "stable"`.

### 🟡 C4 — No `platform` config

Add `"config": { "platform": { "php": "8.2.0" } }` so `composer update` on a PHP 8.4
machine cannot resolve dependencies your PHP 8.2 users can't install.

---

## D. Front-end

### 🔴 D1 — React 17 + `ReactDOM.render()`

```js
ReactDOM.render(<Home/>, document.getElementById('reactApp'));
```

`ReactDOM.render` was removed in React 18. WordPress core has shipped React 18+ since 6.2
and is on React 19 in the 7.x line, exposed as the `react`/`react-dom`/`react-jsx-runtime`
script handles. Bundling your own React 17 alongside core's React 19 means **two React
copies on the same page** — broken context, broken hooks, doubled bundle size.

### 🟠 D2 — Build output is committed to git

`assets/js/react/app.js`, `assets/js/vue/app.js`, `assets/css/app.css` are all tracked.
Every build produces a diff. Build artifacts belong in `.gitignore` and in the release
zip only.

### 🟠 D3 — `bundle-master` is an unmaintained single-maintainer abstraction

It wraps webpack 5 + Babel + `vue-loader` + `sass-loader` in ~200 lines and forces
consumers to redeclare all the same devDependencies. It has no HMR, no manifest, no
tree-shaking config, and no way to externalize WordPress's own script handles.

### 🟡 D4 — No TypeScript, no linting, no formatting

No `tsconfig.json`, no ESLint, no Prettier, no `.editorconfig`.

---

## E. Quality infrastructure

Absent entirely:

- No tests of any kind (no PHPUnit, no Pest, no Vitest, no Playwright).
- No static analysis (no PHPStan, no Psalm).
- No coding standards (no PHPCS / WPCS ruleset).
- No CI (no `.github/` directory at all).
- No `CHANGELOG.md`, no `CONTRIBUTING.md`, no `SECURITY.md`.
- No local dev environment definition (`wp-env`, Lando, DDEV).
- No release automation — no way to produce a distributable zip.

---

## F. Structural

### 🟠 F1 — Nine repos, no monorepo

Changing `Foundation\Api\ApiHandler` means: commit to `foundation`, tag it, wait for
Packagist, bump the constraint here, `composer update`. There is no way to run the skeleton
against unreleased framework code short of a manual `path` repository. This is the main
reason `foundation` still ships Twig code that was "removed" months ago.

### 🟠 F2 — No container binding API

Without `bind()` / `singleton()` / `instance()`, contracts cannot be swapped for fakes,
which makes the whole framework effectively untestable. This is a prerequisite for
everything in [07](07-tooling-testing-ci.md).

### 🟡 F3 — Two view implementations

Pick `Bootstrap\System\Helpers\View` (simpler, no Twig), delete `Foundation\View\*`.

### 🟡 F4 — `Api::group()` is not re-entrant

Static `$prefix`/`$middleware` are reset to `null` after the closure rather than restored,
so nested groups lose the outer prefix. Use a stack.

---

## Priority order

| Rank | Items | Why first |
|---|---|---|
| 1 | A1, A2, A3, B1, C1, C2 | Crashes and cache-breakage on real installs |
| 2 | B3, B4, B5 | Security and .org-review blockers |
| 3 | D1, D3, D2 | Front-end is unshippable against WP 7 as-is |
| 4 | B2, B6, B7 | Feature parity with what a 2026 plugin needs |
| 5 | E, F | Makes everything above maintainable |
