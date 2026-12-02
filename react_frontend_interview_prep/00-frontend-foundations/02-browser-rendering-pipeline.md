# Browser Rendering Pipeline

## Main stages
1. Parse HTML → DOM.
2. Parse CSS → CSSOM.
3. Combine into render tree (conceptual model).
4. Layout calculates geometry.
5. Paint records visual drawing operations.
6. Composite layers onto screen.

Modern browsers optimize and interleave these steps; this is a useful mental model, not a strict one-pass pipeline.

## Reflow/layout vs repaint
- Layout/reflow: geometry changes; can affect many elements.
- Paint: pixels change without necessarily changing layout.
- Composite: layers are combined; some transform/opacity animations can avoid layout and paint.
Changing width/height/top/left often triggers layout; transform/opacity are generally more compositor-friendly.

## Forced synchronous layout
Reading layout (e.g. `getBoundingClientRect`) after a style/layout-invalidating write can force the browser to calculate layout immediately. Repeated read/write alternation causes layout thrashing.

## Performance practices
- Batch DOM reads, then writes.
- Animate transform/opacity when appropriate.
- Avoid huge DOM trees and unnecessary layout complexity.
- Reserve image/media dimensions to reduce layout shifts.
- Use DevTools Performance panel to identify scripting, style, layout, paint and long tasks.
