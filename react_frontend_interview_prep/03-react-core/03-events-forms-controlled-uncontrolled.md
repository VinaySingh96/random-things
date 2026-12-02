# React Events, Forms and Input Control

## Events
React exposes event props such as `onClick` and `onChange`. Event handlers should represent user interactions; effects should synchronize with external systems. React event behavior is normalized across browsers, but it is not a reason to ignore native event concepts.

## Controlled component
React state is the source of truth:
```jsx
<input value={email} onChange={e => setEmail(e.target.value)} />
```
Pros: predictable values, validation, conditional UI and easy synchronization. Cons: more state wiring and potential render work for large forms.

## Uncontrolled component
The DOM holds the current value; read it using a ref or `FormData`.
Pros: less state wiring and convenient for simple forms. Cons: less immediate control and harder cross-field interactions.

## Controlled vs uncontrolled: choosing
Use controlled fields when UI logic depends on each change. Consider uncontrolled fields or a form library for large forms where minimizing rerenders matters. Do not switch an input between controlled and uncontrolled during its lifetime.

## Form submission
Prevent the browser default only when implementing custom handling. Disable/indicate pending submission where appropriate, prevent accidental duplicate actions, and validate on the server regardless of client validation.

## Accessibility
Associate labels with controls, expose field errors, preserve keyboard use and focus order, and use appropriate input types and autocomplete hints.
