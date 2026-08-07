# 04 — Build Pipeline: Vite + React 19 + Vue 3.5

Replaces webpack 5 / Babel / `bundle-master` (see gap D1–D4).

## Decision: Vite 8 with `@kucrut/vite-for-wp`

Three options were considered:

| Option | Verdict |
|---|---|
| Keep webpack, upgrade in place | Rejected. Slow dev loop, no HMR, and `bundle-master` would still need a rewrite to externalize WP handles and emit a manifest — i.e. the same work for a worse result. |
| `@wordpress/scripts` (wp-scripts) | Good for **blocks** specifically — it understands `block.json`, emits `*.asset.php`, and externalizes `@wordpress/*` automatically. But it's webpack under the hood, has no HMR for non-block code, and forces its opinions on the Vue side. |
| **Vite 8 + `@kucrut/vite-for-wp`** | **Chosen.** Native HMR, first-class React *and* Vue plugins, `manifest.json` out of the box, and `vite-for-wp` ships both the JS plugin and a PHP helper (`Kucrut\Vite\enqueue_asset()`) that already handles dev-server vs production and dependency arrays. |

**Hybrid recommendation:** use Vite for the admin SPAs and front-end apps, and keep
`@wordpress/scripts` available for anyone building blocks who wants the `block.json`
conventions. They coexist fine — different `npm` scripts, different output directories.
Phase 3's `Block` facade will read `*.asset.php` if present and the Vite manifest
otherwise.

## Key decision: externalize React, bundle Vue

WordPress 7.x ships React 19 as the registered script handles `react`, `react-dom`,
`react-jsx-runtime`. Bundling your own React means two copies on one page — broken hooks,
broken context, ~45 KB wasted.

- **React:** externalized via `vite-for-wp`'s `wp_scripts` plugin → `import React from 'react'`
  compiles to `window.React`, and `react`/`react-dom` go into the enqueue dependency array.
- **Vue:** core does not ship Vue, so it is bundled normally. Use the runtime-only build.

## Target file layout

```
resources/
├── js/
│   ├── react/
│   │   ├── app.jsx           ← entry
│   │   └── components/
│   ├── vue/
│   │   ├── app.js            ← entry
│   │   └── App.vue
│   └── shared/
│       └── api.js            ← REST client using the localized nonce
├── scss/
│   └── app.scss              ← entry
└── blocks/                   ← Phase 3
    └── example/
        ├── block.json
        ├── index.js
        └── view.js           (Interactivity API, script module)

build/                        ← .gitignore'd, shipped in the release zip
├── .vite/manifest.json
├── react/app.<hash>.js
├── vue/app.<hash>.js
└── css/app.<hash>.css
```

`assets/` is deleted; committed bundles stop being tracked (gap D2).

## `vite.config.js`

```js
import { defineConfig } from 'vite';
import { v4wp, wp_scripts } from '@kucrut/vite-for-wp';
import react from '@vitejs/plugin-react';
import vue from '@vitejs/plugin-vue';

export default defineConfig( {
	plugins: [
		v4wp( {
			input: {
				'react/app': 'resources/js/react/app.jsx',
				'vue/app':   'resources/js/vue/app.js',
				'css/app':   'resources/scss/app.scss',
			},
			outDir: 'build',
		} ),
		// Rewrites `react`, `react-dom`, `@wordpress/*` imports to their
		// window globals and records them as script dependencies.
		wp_scripts(),
		react(),
		vue(),
	],
	resolve: {
		alias: { '@': '/resources/js' },
	},
	build: {
		sourcemap: process.env.NODE_ENV !== 'production',
	},
} );
```

## `package.json`

```jsonc
{
  "name": "plugin-master",
  "version": "2.0.0",
  "private": true,
  "type": "module",
  "engines": { "node": ">=22" },
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint:js": "eslint resources/js",
    "lint:css": "stylelint \"resources/**/*.{css,scss}\"",
    "format": "prettier --write \"resources/**/*.{js,jsx,ts,tsx,vue,scss}\"",
    "test": "vitest run",
    "test:e2e": "playwright test",
    "makepot": "wp i18n make-pot . languages/plugin-master.pot --exclude=node_modules,vendor,build",
    "makejson": "wp i18n make-json languages --no-purge"
  },
  "dependencies": {
    "vue": "^3.5.41"
  },
  "devDependencies": {
    "@kucrut/vite-for-wp": "^0.12.0",
    "@vitejs/plugin-react": "^6.0.5",
    "@vitejs/plugin-vue": "^6.0.8",
    "@wordpress/eslint-plugin": "^23.0.0",
    "@playwright/test": "^1.62.1",
    "eslint": "^10.8.0",
    "prettier": "^3.6.0",
    "sass-embedded": "^1.94.0",
    "stylelint": "^17.0.0",
    "vite": "^8.2.1",
    "vitest": "^4.0.0"
  }
}
```

`react` / `react-dom` are **not** listed as runtime deps — they come from WordPress. Add
`@types/react` to devDependencies only if adopting TypeScript.

> `sass-embedded` replaces `sass`: the legacy JS API that `sass-loader` used is deprecated,
> and `sass-embedded` is what Vite 8 recommends.

## PHP side: manifest-aware enqueueing

Add a `vite()` method to `Bootstrap\System\Enqueue` that resolves entries through the
manifest, so `enqueues/enqueue.php` stays declarative:

```php
<?php
use PluginMaster\Bootstrap\System\Enqueue;

Enqueue::admin()->vite( 'react/app' )->onScreen( 'toplevel_page_plugin-master' );
Enqueue::admin()->vite( 'vue/app' )->onScreen( 'plugin-master_page_plugin-master-vue' );
Enqueue::admin()->vite( 'css/app' );
```

Implementation sketch in `Foundation\Enqueue\ViteResolver`:

```php
final class ViteResolver
{
	private const DEV_SERVER = 'http://localhost:5173';

	public function __construct(
		private readonly string $buildDir,
		private readonly string $buildUrl,
	) {}

	public function isDev(): bool
	{
		return defined( 'PM_VITE_DEV' ) && PM_VITE_DEV
			&& is_readable( $this->buildDir . '/.vite/hot' );
	}

	/** @return array{src:string,deps:string[],version:string,module:bool} */
	public function resolve( string $entry ): array
	{
		if ( $this->isDev() ) {
			return [
				'src'     => self::DEV_SERVER . '/' . $entry,
				'deps'    => [],
				'version' => null,
				'module'  => true,
			];
		}

		$manifest = $this->manifest();
		$key      = $this->keyFor( $entry, $manifest );

		return [
			'src'     => $this->buildUrl . '/' . $manifest[ $key ]['file'],
			'deps'    => $manifest[ $key ]['dependencies'] ?? [],   // from wp_scripts()
			'version' => $manifest[ $key ]['hash'] ?? null,          // hash is in the filename
			'module'  => true,
		];
	}

	private function manifest(): array
	{
		static $cache = null;
		if ( null !== $cache ) { return $cache; }

		$path = $this->buildDir . '/.vite/manifest.json';
		if ( ! is_readable( $path ) ) {
			return $cache = [];
		}
		return $cache = json_decode( file_get_contents( $path ), true ) ?: [];
	}
}
```

Because Vite emits ES modules, register with `type="module"` — the existing
`EnqueueHandler::processAttributes()` already supports arbitrary script attributes via the
`script_loader_tag` filter, so this needs no new plumbing:

```php
$enqueue->attributes( [ 'type' => 'module' ] );
```

On WordPress 6.5+ prefer `wp_enqueue_script_module()` (Phase 3, `Enqueue::module()`) which
handles module type, import maps and static/dynamic dependencies natively.

In dev mode also inject Vite's client and the React refresh preamble:

```php
if ( $resolver->isDev() ) {
	Enqueue::admin()->scriptCdn( ViteResolver::DEV_SERVER . '/@vite/client', 'vite-client' )
		->attributes( [ 'type' => 'module' ] );
}
```

Toggle it from `wp-config.php`:

```php
define( 'PM_VITE_DEV', true );
```

## Entry point rewrites

`resources/js/react/app.jsx` — React 19 `createRoot`, automatic JSX runtime (no
`import React` needed):

```jsx
import { createRoot } from 'react-dom/client';
import Home from './components/Home';

const el = document.getElementById( 'pm-react-app' );
if ( el ) {
	createRoot( el ).render( <Home /> );
}
```

`resources/js/vue/app.js` — unchanged in shape, Vue 3.5:

```js
import { createApp } from 'vue';
import App from './App.vue';

const el = document.getElementById( 'pm-vue-app' );
if ( el ) {
	createApp( App ).mount( el );
}
```

`resources/js/shared/api.js` — a REST client that finally uses the nonce
`InitialDataProvider` has been localizing all along:

```js
const cfg = window.plugin_master ?? {};

export async function request( route, { method = 'GET', body } = {} ) {
	const res = await fetch( `${ cfg.api_endpoint }/${ route.replace( /^\//, '' ) }`, {
		method,
		credentials: 'same-origin',
		headers: {
			'Content-Type': 'application/json',
			'X-WP-Nonce': cfg.nonce,
		},
		body: body ? JSON.stringify( body ) : undefined,
	} );

	if ( ! res.ok ) {
		throw new Error( `${ res.status } ${ res.statusText }` );
	}
	return res.json();
}
```

## Migration steps

1. `npm uninstall webpack webpack-cli webpack-dev-server bundle-master babel-loader @babel/core @babel/preset-env @babel/preset-react css-loader mini-css-extract-plugin ignore-emit-webpack-plugin sass sass-loader vue-loader react react-dom`
2. `npm i -D vite @vitejs/plugin-react @vitejs/plugin-vue @kucrut/vite-for-wp sass-embedded`
3. Delete `webpack.config.js`, add `vite.config.js`.
4. `git rm -r --cached assets/js assets/css`; add `build/` and `assets/` to `.gitignore`.
5. Rewrite the two entries for React 19 / `createRoot`.
6. Add `ViteResolver` + `Enqueue::vite()`; rewrite `enqueues/enqueue.php`.
7. Update `resources/views/react-app.php` / `vue-app.php` to the new mount IDs
   (`pm-react-app` / `pm-vue-app`) and add nonce-bearing container attributes if needed.
8. Verify: `npm run build && npm run dev`, HMR working in wp-admin, one React instance on
   the page (`window.React.version` === core's).

## Deprecations to communicate

- `bundle-master` npm package: **deprecate on npm** with a pointer to this doc. Nothing
  else uses it.
- `Enqueue::script('js/react/app.js')` still works for static files, but the docs should
  present `Enqueue::vite()` as the default path.

## Sources

- [kucrut/vite-for-wp](https://github.com/kucrut/vite-for-wp)
- [@kucrut/vite-for-wp on npm](https://www.npmjs.com/package/@kucrut/vite-for-wp)
- [vite-for-wp React example](https://github.com/kucrut/vite-for-wp-example-react)
