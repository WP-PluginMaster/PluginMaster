# PluginMaster Modernization Plans

Planning documents for bringing PluginMaster in line with WordPress 7.x, a Vite-based
build pipeline, React 19 / Vue 3.5, and the WordPress AI stack (Abilities API, MCP
Adapter, PHP AI Client).

**Status:** planning only. No code in these docs has been applied to the repo.

**Date of research:** 2026-08-07. All version numbers were resolved live from
packagist.org, registry.npmjs.org and api.wordpress.org on that date.

## Documents

| # | Document | What it covers |
|---|----------|----------------|
| 01 | [Current architecture](01-current-architecture.md) | How the framework actually works today, across all 8 repos |
| 02 | [Gap analysis](02-gap-analysis.md) | Concrete defects, WP-compliance gaps, and security findings |
| 03 | [Modernization roadmap](03-modernization-roadmap.md) | Phased plan, sequencing, and release strategy |
| 04 | [Build pipeline: Vite + React + Vue](04-build-pipeline-vite.md) | Replacing webpack/`bundle-master` with Vite 8 |
| 05 | [WordPress 7.x alignment](05-wordpress-7-alignment.md) | Blocks, Interactivity API, i18n, REST, security, plugin headers |
| 06 | [AI: Abilities, MCP, skills](06-ai-abilities-mcp.md) | Abilities API, MCP Adapter, `wp_ai_client_prompt()`, agent skills |
| 07 | [Tooling, testing, CI](07-tooling-testing-ci.md) | PHPCS, PHPStan, PHPUnit, wp-env, Playwright, GitHub Actions |
| 08 | [Package matrix](08-package-matrix.md) | Exact pinned versions and the reasoning behind each |

## The one-paragraph version

PluginMaster is a Laravel-flavoured application layer for WordPress plugins: a
reflection DI container, service providers, route/hook/enqueue declaration files, a
fluent `$wpdb` query builder, a schema builder, a validator, and a Symfony-console
scaffolder. The design is sound and the DX is genuinely good. What has aged is
everything around it: the build chain is webpack 5 + React 17 + Babel behind a private
wrapper package, the PHP baseline claims `^7.0` while the code needs 7.4+, several
runtime defects exist in the DI container and helper layer, the plugin does none of the
things WordPress.org now expects (i18n loading, `uninstall.php`, `readme.txt`, modern
plugin headers), and it has no answer at all for blocks, the Interactivity API, or the
WordPress 7.0 AI stack. The roadmap in [03](03-modernization-roadmap.md) fixes those in
five phases without throwing away the DX that makes the framework worth using.
