# Hook Rules, `useState` and `useReducer`

## Rules of Hooks
Call Hooks at the top level of function components or custom Hooks. Do not call them inside conditions, loops, callbacks or nested functions. React relies on stable call order to associate Hook state with the correct component.

## `useState`
Stores state between renders. The setter queues an update. Use functional updates when next state depends on prior state. Replace objects/arrays instead of mutating them.

## Lazy initialization
Pass a function to `useState` when initial calculation is expensive:
`useState(() => createInitialState())`.
The initializer should be pure; Strict Mode may call it more than once in development.

## `useReducer`
Use when transitions are complex, action-driven or involve related state fields. Reducers are pure:
`nextState = reducer(previousState, action)`.
Benefits: centralized transitions and easier tests. Costs: more structure and potentially verbose actions.

## State design
Avoid redundant state. Derive values during render when possible. Keep state near the components that own it; lift it only to the closest common owner that needs to coordinate it.
