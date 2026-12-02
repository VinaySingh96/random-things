# HTML and Accessibility

## Semantic HTML
Use elements for meaning: `main`, `nav`, `header`, `footer`, `button`, `form`, `label`, `article`. Semantic markup improves accessibility, maintainability and browser behavior.

## Forms
Associate labels with controls; use correct input types; expose validation errors; preserve keyboard operation. Client validation improves UX but server validation is mandatory.

## Accessibility essentials
- Keyboard navigation and visible focus.
- Correct heading hierarchy and landmarks.
- Accessible names for controls.
- Alt text for meaningful images; empty alt for decorative images.
- Sufficient contrast and reduced-motion support.
- Do not convey status by color alone.

## ARIA
Prefer native semantic HTML. ARIA adds accessibility semantics but does not add keyboard behavior automatically. Incorrect ARIA can make interfaces less accessible.

## Responsive design
Use flexible layouts, relative units, media/container queries and content-driven breakpoints. Test zoom, touch targets and narrow widths—not just device presets.
