# Semantic HTML and Accessibility

## Semantic HTML
Use elements for meaning: `main`, `nav`, `header`, `footer`, `button`, `form`, `label`, `article`. Semantics improve accessibility, keyboard behavior and maintainability.

## Keyboard access
All interactive controls must be operable by keyboard. Preserve visible focus, logical tab order and appropriate focus management in dialogs/menus.

## Accessible names
Buttons and inputs need accessible names. Associate labels with fields; use `aria-label` only when visible text/label is not suitable. Prefer native HTML over unnecessary ARIA.

## Images
Meaningful images need useful alt text. Decorative images should generally use empty alt text. Do not put critical text only inside images.

## Dynamic updates
Use live regions appropriately for important async status/error updates. Do not announce every trivial change; excessive announcements are disruptive.

## Forms
Expose validation errors in text, associate them with fields and focus the first invalid field when appropriate. Client validation is UX only; server validation is mandatory.

## Accessibility checklist
Contrast, zoom/reflow, reduced motion, target size, focus visibility, heading structure, landmarks, screen-reader labels and keyboard operation.
