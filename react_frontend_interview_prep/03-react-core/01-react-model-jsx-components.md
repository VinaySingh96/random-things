# React's Model, JSX and Components

## Declarative UI
Describe the desired UI for the current props/state. React determines how to update the host environment. Do not manually mutate DOM nodes that React owns unless integrating through a deliberate imperative boundary.

## Component
A component is a reusable unit of UI and behavior. Function components are the default. Keep render pure: same inputs should produce the same UI description, without side effects.

## JSX
JSX is syntax transformed into JavaScript element descriptions.
- Use `{}` for JavaScript expressions.
- `className`, `htmlFor` and camel-cased event props are React conventions.
- Components must be capitalized; lowercase names refer to intrinsic elements.
- Use fragments when grouping without adding DOM wrappers.

## Props
Props are read-only inputs. Pass data down and callbacks up. Avoid mutating props or using a prop as hidden mutable state.

## Composition
Prefer `children`, slots and small cooperating components over components with many boolean flags. Composition keeps combinations explicit and reduces conditional complexity.

## Conditional rendering
Use `&&`, ternaries or early returns carefully. Remember that `0 && <Child />` renders `0`; convert conditions to booleans where needed.

## Component identity
Defining a component function inside another component creates a new component type on each parent render. Define components at module scope unless there is a deliberate reason otherwise.
