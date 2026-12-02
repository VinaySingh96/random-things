# TypeScript Generics, Utility Types and React

## Generics
Preserve relationships between input and output types:
```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}
```
Use constraints (`T extends { id: string }`) when operations require known fields. Avoid over-generalizing simple functions.

## Utility types
- `Partial<T>`: all properties optional.
- `Required<T>`: all properties required.
- `Pick<T, K>` / `Omit<T, K>`: select/remove fields.
- `Record<K, V>`: key-value mapping.
- `Readonly<T>`: readonly properties at type level.
- `ReturnType<T>`, `Parameters<T>`, `Awaited<T>`: derive function types.

## React typing
- Props: define an explicit interface/type.
- Renderable children: `React.ReactNode`.
- Events: use precise types such as `React.ChangeEvent<HTMLInputElement>`.
- Refs: type the referenced DOM element (`HTMLInputElement | null`).
- State: inference is often sufficient; specify a union when state can be multiple distinct shapes.

## Discriminated unions
Represent UI states explicitly:
```ts
type LoadState<T> =
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; message: string };
```
This prevents contradictory combinations such as `loading=true` and stale error/data flags at once.
