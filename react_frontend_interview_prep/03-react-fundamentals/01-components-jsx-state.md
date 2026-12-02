# React Fundamentals

## What React does
React describes UI as a function of state and props. When relevant state changes, React renders a new UI description and commits necessary changes to the host environment (usually the DOM).

## Components
- Function components are the standard approach.
- Keep components focused on a coherent responsibility.
- Component names start with uppercase.
- Hooks must be called at the top level of React function components or custom hooks.

## JSX
JSX is syntax transformed into JavaScript element descriptions. Use `{}` for expressions. Return one parent element or a fragment. JSX attributes use React conventions such as `className` and `htmlFor`.

## Props vs state
- Props are inputs from a parent; treat them as immutable.
- State is component-owned data that changes over time.
- Do not duplicate derived values in state unless there is a clear reason.

## State updates
State setters schedule an update; they do not mutate the current render's variable.
- Use functional updates when next state depends on previous state: `setCount(c => c + 1)`.
- Batch updates may be grouped by React.
- State should be treated immutably; replace objects/arrays rather than mutate them.

## Controlled vs uncontrolled inputs
- Controlled: React state is the source of truth (`value` / `checked`).
- Uncontrolled: DOM holds current value; use refs or form submission to read it.
- Controlled inputs offer predictable validation; uncontrolled inputs can reduce wiring for simple forms.

## Lists and keys
Keys identify siblings across renders. Use stable IDs, not array indexes when items can reorder, be inserted or deleted. A changed key can intentionally reset component state.
