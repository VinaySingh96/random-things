# Controlled, Uncontrolled and Composition Patterns

## Controlled component
Parent owns the important state and passes it down via props/callbacks. Enables coordination, validation and external control. Cost: parent wiring and potentially more rerenders.

## Uncontrolled component
Component/DOM owns its current state and exposes it only when needed. Convenient for simple forms and encapsulated widgets. Cost: harder to coordinate across components.

## Controlled/uncontrolled hybrid
A reusable component may support both modes. Detect controlled mode based on whether a control prop is supplied; do not switch modes during its lifetime. Define clear behavior for defaults and callbacks.

## State initializer pattern
A component accepts `initialValue` for initial state. Clarify whether later prop changes reset state; do not assume `useState(initialValue)` tracks future prop changes.

## State reducer pattern
Expose a reducer or state-transition hook so consumers can customize transitions while preserving component structure. Powerful but increases API complexity.

## Composition over boolean props
Prefer:
`<Dialog><Dialog.Title />...</Dialog>`
over an overloaded `<Dialog showTitle showFooter compact dangerMode />` when combinations become complex.

## When not to use patterns
Simple component + explicit props is often best. Patterns are justified by real reuse, coordination or extensibility needs.
