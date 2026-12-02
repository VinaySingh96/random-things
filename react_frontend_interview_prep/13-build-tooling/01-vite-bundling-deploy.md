# Build Tooling, Bundling and Deployment

## Vite
Uses native ES modules for a fast dev server and a production bundler pipeline. Dev and production behavior differ; validate production builds and chunk loading.

## Bundling
Combines/transforms modules, handles assets and may minify/tree-shake. Tree shaking relies on static analyzability and correct side-effect metadata.

## Development vs production
Development prioritizes fast feedback and diagnostics. Production optimizes output, caching and loading; test the actual production build.

## Source maps
Help map minified code to source for debugging. Control whether production maps are public or uploaded privately to monitoring tools.

## Asset caching
Use content-hashed filenames for immutable assets and long cache lifetimes; HTML should revalidate so it points to current asset hashes.

## Environment variables
Build-time frontend variables are embedded in the output. Keep secrets server-side and expose only public configuration.

## Deployment
Serve SPA fallback routes correctly, configure compression and cache headers, use HTTPS, monitor errors and keep rollback capability.
