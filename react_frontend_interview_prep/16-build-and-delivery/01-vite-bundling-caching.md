# Vite, Bundling and Asset Delivery

## Vite
Provides a fast dev server using native ES modules and a production build pipeline. Development and production execution differ; verify the production build.

## Bundling pipeline
Transform modules/assets, resolve dependencies, tree-shake, split chunks, minify and emit hashed assets.

## Tree shaking
Removes unused statically analyzable exports. Dynamic patterns, side effects and package metadata can limit removal.

## Source maps
Map bundled/minified output to source for debugging. Decide whether maps are public or uploaded privately to error monitoring.

## Asset caching
Use content-hashed filenames for immutable assets and long cache lifetimes. HTML should revalidate so users obtain current asset references.

## SPA fallback
Configure the server to return the app entry HTML for supported client routes, while still returning real 404s for missing static assets/API routes.

## Build-time configuration
Values exposed to frontend code are public. Keep secrets on the backend and expose only safe public configuration.
