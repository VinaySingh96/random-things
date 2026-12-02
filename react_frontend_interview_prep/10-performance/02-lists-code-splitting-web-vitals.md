# Lists, Bundle Optimization and Web Vitals

## Virtualization
Render visible list rows plus an overscan buffer. Reduces DOM and render cost for large lists.
Trade-offs: variable heights, keyboard navigation, accessibility, scroll restoration and measurement complexity.

## Pagination vs infinite scrolling
Pagination provides explicit location and shareable pages. Infinite scroll supports continuous discovery but complicates footer access, accessibility and restoration. Cursor pagination is often safer for datasets changing during traversal.

## Code splitting
Use dynamic imports and route/component-level chunks. Smaller initial bundles can improve startup, but too many tiny chunks create request/coordination overhead. Preload likely next routes when justified.

## Tree shaking
Bundlers remove unused statically analyzable exports. Side effects, CommonJS patterns and package metadata can limit removal.

## Images and fonts
Use responsive image sizes, modern formats, lazy-load below-the-fold images, set dimensions, subset fonts and avoid loading unnecessary weights.

## Core Web Vitals
- LCP: loading performance of main content.
- INP: interaction responsiveness.
- CLS: visual stability/layout shifts.
Track field data as well as lab metrics; segment by device/network and route.

## Caching
Use content-hashed static assets with long immutable cache lifetimes. HTML should revalidate so it points to the newest hashed assets.
