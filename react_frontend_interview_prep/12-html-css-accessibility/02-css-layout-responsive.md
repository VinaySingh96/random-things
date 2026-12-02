# CSS Layout, Cascade and Responsive Design

## Box model
Content + padding + border + margin. `box-sizing: border-box` makes width include padding and border; commonly applied globally.

## Flexbox vs Grid
- Flexbox: one-dimensional layout and alignment.
- Grid: two-dimensional rows and columns.
Use them together rather than treating them as competitors.

## Positioning
- static: normal flow.
- relative: remains in flow; offsets from normal position.
- absolute: removed from normal flow; positioned against containing block.
- fixed: viewport-relative in common cases, with containing-block caveats.
- sticky: behaves relative until threshold, then sticks within scroll container limits.

## Cascade and specificity
Cascade includes origin/importance, cascade layers, specificity and source order. Avoid escalating specificity; use clear component classes and design tokens.

## Stacking contexts
`z-index` works within stacking contexts. Transforms, opacity and other properties can create new contexts. A huge z-index cannot escape a parent stacking context.

## Responsive design
Use flexible grids, percentages, `minmax`, `clamp`, media/container queries and content-driven breakpoints. Test zoom, small screens, touch and long localized content.

## CSS architecture trade-offs
CSS Modules, utility classes, CSS-in-JS and global styles trade off locality, reuse, runtime/build cost, theming and conventions. Choose based on project constraints.
