# TypeScript Fundamentals

## `type` vs `interface`
Both describe object shapes and support extension/composition. Interfaces can be declaration-merged; type aliases support unions, intersections and primitives. Choose consistently.

## `any` vs `unknown` vs `never`
- `any`: disables checking; avoid where possible.
- `unknown`: value must be narrowed before use; safer boundary type.
- `never`: impossible value; useful for exhaustive checks and functions that never return.

## Union and intersection
- Union `A | B`: value may be either; narrow before accessing variant-specific members.
- Intersection `A & B`: value must satisfy both shapes.

## Narrowing
Use `typeof`, `in`, `instanceof`, discriminant fields and custom type guards. Validate untrusted runtime data separately; TypeScript types disappear at runtime.

## Generics
Parameterize reusable functions/components while preserving type relationships. Constraints (`T extends ...`) restrict accepted types. Avoid generic complexity that makes call sites harder to understand.

## Utility types
`Partial`, `Required`, `Pick`, `Omit`, `Record`, `Readonly`, `ReturnType`, `Parameters` and `Awaited` transform existing types.

## `as` and non-null assertion
Type assertions tell the compiler to trust you; they do not validate data. Use sparingly and prefer runtime guards at API boundaries.

## React typing
Type props explicitly; use `ReactNode` for renderable content, event types such as `React.ChangeEvent<HTMLInputElement>`, and typed state when inference is insufficient.
