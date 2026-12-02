# TypeScript Type System

## TypeScript is erased
Types are checked at development/build time and generally removed from emitted JavaScript. Type annotations do not validate JSON or other runtime data.

## `type` vs `interface`
Both model object shapes. Interfaces support declaration merging and extension; type aliases support unions, intersections, primitives and mapped types. Use whichever communicates the model clearly.

## `any`, `unknown`, `never`
- `any`: disables type checking; avoid.
- `unknown`: requires narrowing before use; ideal for untrusted input.
- `never`: no possible value; useful for exhaustive branches and impossible states.

## Union and intersection
`A | B` means either shape; narrow before using variant-only fields. `A & B` means a value must satisfy both.

## Narrowing
Use `typeof`, `instanceof`, `in`, discriminant properties and custom type guards. Runtime validation is still needed for API input.

## `as` and non-null assertions
Assertions suppress compiler uncertainty; they do not transform or validate runtime values. Keep them at narrow, justified boundaries.
