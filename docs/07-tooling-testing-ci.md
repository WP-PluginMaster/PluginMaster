# 07 — Tooling, Testing, CI

Today: zero tests, zero static analysis, zero coding standards, no `.github/`, no local
environment definition, no release process. This is the phase that makes every other phase
maintainable.

---

## 1. Prerequisite: a container binding API

Nothing here is testable until the container can be told what to build. Today
`DependencyInjectionContainer` only auto-wires concrete classes — you cannot substitute a
fake `$wpdb`, a fake HTTP client, or a fake AI client.

Minimum viable addition (this is the 2.0 breaking change from
[03](03-modernization-roadmap.md)):

```php
public function bind( string $abstract, string|Closure $concrete ): void;
public function singleton( string $abstract, string|Closure $concrete ): void;
public function instance( string $abstract, object $instance ): void;
public function alias( string $alias, string $abstract ): void;
public function flush(): void;                    // test teardown
```

Plus `Application::setInstance( ?Application $app )` so tests can reset the singleton
between cases.

With bindings in place, `config/app.php` middleware can move from a name→class array to
real container bindings, and contracts finally mean something.

---

## 2. Local environment: `wp-env`

`@wordpress/env` (11.12.0) is the least-friction option — Docker-based, understands
plugins/themes, and matches what core contributors use.

`.wp-env.json`:

```json
{
	"core": "WordPress/WordPress#7.0.3",
	"plugins": [ "." ],
	"config": {
		"WP_DEBUG": true,
		"WP_DEBUG_LOG": true,
		"WP_DEBUG_DISPLAY": false,
		"SCRIPT_DEBUG": true,
		"PM_VITE_DEV": true
	},
	"env": {
		"tests": {
			"config": { "WP_DEBUG": true }
		}
	}
}
```

```bash
npx wp-env start                    # localhost:8888, tests on :8889
npx wp-env run cli wp plugin list
npx wp-env stop
```

Also define a matrix env for the oldest supported WordPress (6.7) so backward-compat
breakage is caught locally, not by users.

---

## 3. PHP static analysis and standards

### PHPStan

```neon
# phpstan.neon.dist
includes:
    - vendor/szepeviktor/phpstan-wordpress/extension.neon
parameters:
    level: 6
    paths:
        - app
        - bootstrap
        - database
        - packages
    bootstrapFiles:
        - vendor/php-stubs/wordpress-stubs/wordpress-stubs.php
    excludePaths:
        - packages/*/vendor/*
```

Start at level 5, get green, then ratchet to 6. Level 8 is unrealistic against WordPress's
loosely-typed API without a large baseline.

`php-stubs/wordpress-stubs` is at **v7.0.1**, so stubs match the target WordPress exactly.

### PHPCS / WPCS

`wp-coding-standards/wpcs` **3.4.1** requires `squizlabs/php_codesniffer ^3.13.5`.

```xml
<?xml version="1.0"?>
<ruleset name="PluginMaster">
	<file>app</file>
	<file>bootstrap</file>
	<file>database</file>
	<file>packages</file>
	<file>plugin-master.php</file>

	<exclude-pattern>*/vendor/*</exclude-pattern>
	<exclude-pattern>*/node_modules/*</exclude-pattern>
	<exclude-pattern>*/build/*</exclude-pattern>

	<arg name="extensions" value="php"/>
	<arg name="basepath" value="."/>
	<arg value="ps"/>
	<arg name="parallel" value="8"/>

	<config name="minimum_wp_version" value="6.7"/>
	<config name="testVersion" value="8.2-"/>

	<rule ref="WordPress">
		<!-- The framework is PSR-4 / PSR-12 internally, not WP-legacy naming. -->
		<exclude name="WordPress.Files.FileName"/>
		<exclude name="WordPress.NamingConventions.ValidVariableName"/>
		<exclude name="Universal.Arrays.DisallowShortArraySyntax"/>
	</rule>

	<rule ref="WordPress.WP.I18n">
		<properties>
			<property name="text_domain" type="array" value="plugin-master"/>
		</properties>
	</rule>

	<rule ref="PHPCompatibilityWP"/>
</ruleset>
```

The `WordPress.WP.I18n` rule is what catches gap B2 (`__( $variable, $variable )`)
automatically — worth enabling first and fixing what it reports.

### Composer scripts

```jsonc
"scripts": {
  "lint":     "phpcs",
  "lint:fix": "phpcbf",
  "analyse":  "phpstan analyse --memory-limit=1G",
  "test":     "phpunit",
  "test:cov": "XDEBUG_MODE=coverage phpunit --coverage-html build/coverage",
  "check":    [ "@lint", "@analyse", "@test" ]
}
```

---

## 4. PHP tests

Three layers.

### 4.1 Unit tests — no WordPress

The pure-logic parts of the framework have no WordPress dependency and should be tested in
plain PHPUnit with no bootstrap:

- `DependencyInjectionContainer` — constructor injection, method injection, scalar params,
  defaults, union types, circular-dependency detection, `has()` (regression test for gap A2/A3)
- `CallbackResolver` — all four callback forms
- `Validator` — every rule
- `Schema` — assert generated SQL strings
- `DB` — assert generated SQL with a mocked `$wpdb`
- `ApiHandler::formatApiPath()` — `{id}` and `{id?}` regex generation

### 4.2 Integration tests — with WordPress

Use **Brain Monkey** or the WP test suite via `wp-env`:

```php
final class ApiHandlerTest extends WP_UnitTestCase
{
	public function test_public_post_route_rejects_missing_nonce(): void
	{
		$request  = new WP_REST_Request( 'POST', '/PluginMaster/v1/notes' );
		$response = rest_get_server()->dispatch( $request );

		$this->assertSame( 403, $response->get_status() );
	}
}
```

Priority integration coverage:

- REST route registration, params, capability enforcement, nonce enforcement
- Enqueue → correct `wp_enqueue_script` args, correct hook, correct dependency array
- Side menu → correct `add_menu_page`/`add_submenu_page` calls
- Migrations → run on activation *and* on version bump, idempotent
- Ability registration on `wp_abilities_api_init`, and `wp_get_ability()->execute()`

### 4.3 PHPUnit version

**PHPUnit 13.2.x requires PHP >= 8.4.1.** With a PHP 8.2 floor, pin PHPUnit to the newest
line that supports 8.2 (the 11.x/12.x lines) — or use `yoast/phpunit-polyfills` if you also
need the WP core test suite, which lags. Do not let `composer update` pull 13.x.

Same trap for **`symfony/console` v8.1.x, which requires PHP >= 8.4.1** — the `cli` package
must pin `^7.0`, not `^8.0`, to keep working on PHP 8.2.

---

## 5. JS tests

- **Vitest** for unit tests of `resources/js/shared/` and React/Vue components
  (`@testing-library/react`, `@vue/test-utils`).
- **Playwright** (`@playwright/test` 1.62.1) for e2e against `wp-env`. `@wordpress/e2e-test-utils-playwright`
  provides `admin.visitAdminPage()`, `requestUtils.activatePlugin()`, etc.

```js
// tests/e2e/admin.spec.js
import { test, expect } from '@wordpress/e2e-test-utils-playwright';

test( 'React admin page mounts', async ( { admin, page } ) => {
	await admin.visitAdminPage( 'admin.php', 'page=plugin-master-react' );
	await expect( page.locator( '#pm-react-app' ) ).toContainText( 'Hello' );
} );

test( 'only one React instance is on the page', async ( { admin, page } ) => {
	await admin.visitAdminPage( 'admin.php', 'page=plugin-master-react' );
	// Regression guard for gap D1 — core's React must be the only one.
	const version = await page.evaluate( () => window.React?.version );
	expect( version.startsWith( '19.' ) ).toBe( true );
} );
```

---

## 6. CI

`.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [ master ]
  pull_request:

jobs:
  php:
    name: PHP ${{ matrix.php }}
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        php: [ '8.2', '8.3', '8.4' ]
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with:
          php-version: ${{ matrix.php }}
          coverage: none
          tools: composer:v2
      - run: composer install --prefer-dist --no-progress
      - run: composer lint
      - run: composer analyse
      - run: composer test

  js:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run lint:js
      - run: npm run build
      - run: npm run test

  e2e:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        wp: [ '6.7', 'latest' ]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci && npm run build
      - run: npx wp-env start --update
        env:
          WP_ENV_CORE: WordPress/WordPress#${{ matrix.wp }}
      - run: npx playwright install --with-deps chromium
      - run: npm run test:e2e
```

Add a second workflow for **plugin-check** — the official WordPress.org review tool — so
directory-compliance problems surface in CI rather than at submission:

```yaml
      - run: npx wp-env run cli wp plugin install plugin-check --activate
      - run: npx wp-env run cli wp plugin check plugin-master --format=json
```

---

## 7. Release automation

`.github/workflows/release.yml`, triggered on tag:

1. `composer install --no-dev --optimize-autoloader --classmap-authoritative`
2. `npm ci && npm run build`
3. `npm run makepot && npm run makejson`
4. Assemble a zip containing only: `plugin-master.php`, `app/`, `bootstrap/`, `config/`,
   `database/`, `enqueues/`, `hooks/`, `routes/`, `abilities/`, `resources/views/`,
   `build/`, `languages/`, `vendor/`, `uninstall.php`, `readme.txt`, `LICENSE`.
   Excluded: `resources/js`, `resources/scss`, `resources/blocks`, `node_modules`, `tests`,
   `docs`, `.github`, `.idea`, all dotfiles, `packages/*/tests`.
5. Attach to the GitHub release.
6. Optionally `10up/action-wordpress-plugin-deploy` to push to the .org SVN repo.

Use a `.distignore` file so the zip contents are declared in one place.

---

## 8. Repo hygiene

| File | Purpose |
|---|---|
| `.editorconfig` | 4-space PHP, 2-space JS/JSON/YAML, LF, trim trailing whitespace |
| `.gitattributes` | `export-ignore` for `tests/`, `docs/`, `.github/` |
| `.gitignore` | add `/build`, `/assets`, `/node_modules`, `/vendor`, `.phpunit.cache`, `.wp-env.override.json`, **`.idea/`** (currently untracked and unignored) |
| `.distignore` | release-zip exclusions |
| `CHANGELOG.md` | Keep a Changelog format |
| `CONTRIBUTING.md` | monorepo layout, how to run tests |
| `SECURITY.md` | disclosure contact — required for a framework |
| `LICENSE` | GPL-2.0-or-later, matching the header |
| `.github/dependabot.yml` | weekly for composer + npm + actions |

Add a pre-commit hook (husky + lint-staged, or a plain `.git/hooks` script) running
`phpcs` on staged PHP and `eslint`/`prettier` on staged JS.

---

## Checklist

- [ ] Container `bind`/`singleton`/`instance`/`alias`/`flush` + `Application::setInstance()`
- [ ] `.wp-env.json` with 7.0.3 and 6.7 matrix
- [ ] `phpcs.xml.dist` (WPCS 3.4 + PHPCompatibilityWP, i18n rule enabled)
- [ ] `phpstan.neon.dist` at level 5 → ratchet to 6
- [ ] PHPUnit pinned to a PHP-8.2-compatible line; regression tests for A1–A5
- [ ] Vitest + Playwright with `@wordpress/e2e-test-utils-playwright`
- [ ] `ci.yml` (PHP matrix, JS, e2e on WP 6.7 + latest)
- [ ] `plugin-check` in CI
- [ ] `release.yml` + `.distignore`
- [ ] Repo hygiene files, `.idea/` gitignored
