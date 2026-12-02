# CSS Layout and Styling

## Box model
Content + padding + border + margin. `box-sizing: border-box` makes declared width include padding and border; commonly set globally.

## Flexbox vs Grid
- Flexbox: one-dimensional layout (row or column); great for alignment and distribution.
- Grid: two-dimensional rows and columns; good for page and card layouts.
- They complement each other.

## Positioning
- static: normal flow.
- relative: remains in flow; offsets relative to normal position.
- absolute: removed from flow; positioned relative to containing block.
- fixed: positioned relative to viewport (subject to containing-block rules).
- sticky: switches between flow and stuck position within scroll container constraints.

## Specificity and cascade
Cascade considers origin/importance, layers, specificity and source order. Avoid escalating selector specificity; prefer component-scoped classes and design tokens.

## CSS architecture
CSS Modules, scoped styles, utility classes and CSS-in-JS each trade locality, reuse, runtime/build cost and conventions. Choose based on project needs.

## Stacking contexts
`z-index` is evaluated within stacking contexts. Properties such as transforms, opacity and positioned elements with z-index can create contexts; a huge z-index cannot escape its parent context.
