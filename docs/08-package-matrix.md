# 08 — Package Matrix

All versions resolved live on **2026-08-07** from `repo.packagist.org`,
`registry.npmjs.org` and `api.wordpress.org`. Re-verify before implementing.

---

## Platform

| | Current | Target | Note |
|---|---|---|---|
| WordPress | unstated | 6.7 min · tested to **7.0.3** | 7.0.3 is current; core's own PHP min is 7.4 |
| PHP | `^7.0\|^8.0` (code needs 7.4) | **`^8.2`** | 8.1 is EOL; the WP AI Client documents 8.1+ |
| MySQL | — | 5.5.5+ / MariaDB 10.4+ | matches core's stated minimum |
| Node | unstated | **22 LTS** | Vite 8 requirement |

---

## Composer — runtime

| Package | Current | Target | Why |
|---|---|---|---|
| `php` | `^7.0\|^8.0` | `^8.2` | Code already needs 7.4+; 8.2 is the lowest supported line |
| **`plugin-master/framework`** | — | **`^2.0`** | **New merged package** — absorbs all six runtime packages below. See [03 Phase 0](03-modernization-roadmap.md) for the rationale. |
| ~~`plugin-master/contracts`~~ | `^1.0` (1.0.1) | merged | → `packages/framework/src/Contracts/` |
| ~~`plugin-master/foundation`~~ | `^1.0` (1.0.5) | merged | → `packages/framework/src/Foundation/` |
| ~~`plugin-master/db`~~ | `^1.0` (1.0.2) | merged | → `packages/framework/src/DB/` |
| ~~`plugin-master/request`~~ | `^1.0` (1.0.0) | merged | → `packages/framework/src/Request/` |
| ~~`plugin-master/validator`~~ | `^1.0` (1.0.5) | merged | → `packages/framework/src/Validator/` |
| ~~`plugin-master/schema`~~ | `^1.0` (1.0.0) | merged | → `packages/framework/src/Schema/` |
| `psr/container` | `^1.0` (via contracts) | `^2.0` | 2.0 adds return types; safe on a PHP 8.2 floor |
| `automattic/jetpack-autoloader` | `2.10.1` **exact, in require-dev** | `^5.0` **in require** | Loaded at runtime by `plugin-master.php`; a `--no-dev` install currently fatals |

**Six packages → one.** Namespaces are unchanged (`PluginMaster\DB\DB` etc. stay put), so
no `use` statement in any consumer changes. `plugin-master/framework` declares
`"replace": { … "self.version" }` for all six, so existing `^1.0` constraints resolve to it
instead of conflicting. The six are then marked `"abandoned": "plugin-master/framework"` on
Packagist.

Download counts that justify this (2026-08-07): contracts 287, request 297, foundation 280,
db 267, validator 258, schema 241 — a 56-download spread over their entire lifetime, with
zero external dependents. Nobody consumed them standalone.

### `suggest` (never `require`)

| Package | Latest | Why suggest |
|---|---|---|
| `wordpress/abilities-api` | v0.4.0 (v0.5.0-rc) | In core on WP 7.0; polyfill only for 6.7–6.9 |
| `wordpress/mcp-adapter` | v0.5.0 | Ships as a **separate plugin**, not a library dependency |
| `wordpress/php-ai-client` | 1.4.0 | Bundled in core 7.0 as `wp_ai_client_prompt()`; a second copy risks collisions |

---

## Composer — dev

| Package | Latest available | Pin to | Why not latest |
|---|---|---|---|
| `plugin-master/cli` | — | `^2.0` | **Currently missing entirely** — `php artisan` fatals |
| `symfony/console` | **v8.1.2** | **`^7.0`** | v8.1 requires **PHP >= 8.4.1**; we support 8.2 |
| `phpunit/phpunit` | **13.2.6** | **`^11.5 \|\| ^12.0`** | 13.x requires **PHP >= 8.4.1** |
| `wp-coding-standards/wpcs` | 3.4.1 | `^3.4` | — |
| `phpcompatibility/phpcompatibility-wp` | — | `^2.1` | PHP-version compatibility scanning |
| `phpstan/phpstan` | — | `^2.0` | — |
| `szepeviktor/phpstan-wordpress` | — | `^2.0` | WordPress extension for PHPStan |
| `php-stubs/wordpress-stubs` | **v7.0.1** | `^7.0` | Stubs match the target WordPress exactly |
| `brain/monkey` | — | `^2.6` | Mocking WP functions in unit tests |
| `yoast/phpunit-polyfills` | — | `^4.0` | Required by the WP core test suite |

> **The recurring trap:** the newest release of several PHP dev tools now requires
> **PHP 8.4.1+**. `symfony/console` v8.1.2, `phpunit` 13.2.6 and their dependency trees all
> do. With a PHP 8.2 floor these must be pinned to the previous major, and
> `config.platform.php = "8.2.0"` must be set so `composer update` on a maintainer's 8.4
> machine cannot silently resolve to versions users can't install.

---

## npm — runtime

| Package | Current | Target | Note |
|---|---|---|---|
| `vue` | ^3.2.31 | **^3.5.41** | Bundled — core does not ship Vue |
| `react` | ^17.0.2 | **removed** | Use core's `react` handle (React **19.2.x**) via `wp_scripts()` externalization |
| `react-dom` | ^17.0.2 | **removed** | Same |
| `bootstrap` | 5.2 | **removed** | Drop it. Use `@wordpress/components` for admin UI so screens match core, or plain CSS. Bootstrap fights wp-admin styles and adds ~60 KB. |
| `bootstrap-icons` | ^1.9.1 | **removed** | Use Dashicons or `@wordpress/icons` |

---

## npm — dev

| Package | Latest | Pin | Replaces |
|---|---|---|---|
| `vite` | **8.2.1** | `^8.2` | `webpack` 5, `webpack-cli`, `webpack-dev-server` |
| `@vitejs/plugin-react` | **6.0.5** | `^6.0` | `babel-loader`, `@babel/preset-react` |
| `@vitejs/plugin-vue` | **6.0.8** | `^6.0` | `vue-loader` 17 |
| `@kucrut/vite-for-wp` | **0.12.0** | `^0.12` | `bundle-master` (deprecate on npm) |
| `sass-embedded` | 1.94.x | `^1.94` | `sass` + `sass-loader` (legacy JS API is deprecated) |
| `@wordpress/scripts` | **34.0.0** | `^34.0` | For `block.json` builds only — coexists with Vite |
| `@wordpress/env` | **11.12.0** | `^11.12` | *(nothing — new)* |
| `@wordpress/eslint-plugin` | 23.x | `^23.0` | *(nothing — new)* |
| `@wordpress/e2e-test-utils-playwright` | — | latest | *(nothing — new)* |
| `@playwright/test` | **1.62.1** | `^1.62` | *(nothing — new)* |
| `vitest` | 4.x | `^4.0` | *(nothing — new)* |
| `eslint` | **10.8.0** | `^10.8` | *(nothing — new)* |
| `prettier` | 3.6.x | `^3.6` | *(nothing — new)* |
| `stylelint` | 17.x | `^17.0` | *(nothing — new)* |

**Removed outright:** `webpack`, `webpack-cli`, `webpack-dev-server`, `bundle-master`,
`babel-loader`, `@babel/core`, `@babel/preset-env`, `@babel/preset-react`, `css-loader`,
`mini-css-extract-plugin`, `ignore-emit-webpack-plugin`, `sass`, `sass-loader`,
`vue-loader`, `@vue/compiler-sfc` (now bundled with `@vitejs/plugin-vue`), `react`,
`react-dom`, `bootstrap`, `bootstrap-icons`.

That is **18 dependencies removed, 13 added**, and the added ones are all actively
maintained first-party or widely-adopted tooling.

---

## TypeScript — deferred, deliberately

`typescript` is at **7.0.2** (the Go-native rewrite). Tempting, but:

- It is a major rewrite of the compiler; give it a release cycle to settle before betting a
  framework's DX on it.
- The framework's JS surface is currently ~50 lines. TypeScript pays off once there are
  shared API clients, block attribute types, and generated REST types — i.e. after
  Phases 2–3.

**Recommendation:** ship Phase 2 in JS with JSDoc types, then adopt TypeScript in Phase 5
alongside generating types from the REST `args` schemas. Add `checkJs: true` in a
`jsconfig.json` now to get most of the benefit for free.

---

## Version-bump summary for `composer.json`

```jsonc
{
  "require": {
    "php": "^8.2",
    "automattic/jetpack-autoloader": "^5.0",
    "plugin-master/framework": "^2.0"
  },
  "require-dev": {
    "plugin-master/cli": "^2.0",
    "brain/monkey": "^2.6",
    "php-stubs/wordpress-stubs": "^7.0",
    "phpcompatibility/phpcompatibility-wp": "^2.1",
    "phpstan/phpstan": "^2.0",
    "phpunit/phpunit": "^11.5 || ^12.0",
    "szepeviktor/phpstan-wordpress": "^2.0",
    "wp-coding-standards/wpcs": "^3.4",
    "yoast/phpunit-polyfills": "^4.0"
  },
  "suggest": {
    "wordpress/abilities-api": "Abilities API polyfill for WordPress < 7.0",
    "wordpress/mcp-adapter": "Expose registered abilities as MCP tools",
    "wordpress/php-ai-client": "Standalone AI client for WordPress < 7.0"
  },
  "minimum-stability": "stable",
  "prefer-stable": true,
  "license": "GPL-2.0-or-later",
  "config": {
    "platform": { "php": "8.2.0" },
    "sort-packages": true,
    "allow-plugins": {
      "automattic/jetpack-autoloader": true,
      "dealerdirect/phpcodesniffer-composer-installer": true
    }
  }
}
```

Note the licence change from MIT to GPL-2.0-or-later, and the added
`dealerdirect/phpcodesniffer-composer-installer` allow-plugin (WPCS installs standards
through it).

---

## Verification commands

```bash
# Current WordPress + its PHP/MySQL minimums
curl -s https://api.wordpress.org/core/version-check/1.7/ | jq '.offers[0] | {version, php_version, mysql_version}'

# Latest of a Composer package, plus its PHP requirement
curl -s https://repo.packagist.org/p2/wordpress/mcp-adapter.json \
  | jq '.packages | to_entries[0].value[0] | {version, require}'

# Latest of an npm package
curl -s https://registry.npmjs.org/vite/latest | jq '.version'
```
