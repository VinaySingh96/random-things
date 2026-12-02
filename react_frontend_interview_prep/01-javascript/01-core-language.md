# JavaScript Core Language

## `var`, `let`, `const`
- `var`: function-scoped, hoisted and initialized as `undefined`; redeclaration allowed.
- `let`: block-scoped, temporal dead zone before initialization; reassignment allowed.
- `const`: block-scoped and cannot be reassigned; object contents can still mutate.
- Prefer `const`, then `let`; avoid `var` in modern code.

## Primitive vs reference values
Primitives are copied by value. Objects/arrays are reference values: assigning them copies the reference, not the object. Spread syntax makes a shallow copy, not a deep clone.

## Equality
- `===` avoids coercion and is the default choice.
- `==` performs coercion; know its edge cases but generally avoid it.
- `Object.is` differs for `NaN` and signed zero.
- Objects compare by identity, not structural contents.

## Scope and hoisting
Lexical scope is determined by source structure. Closures retain access to the lexical environment where a function was created. `let`/`const` bindings exist in a temporal dead zone until initialization.

## Closures
A function plus access to its lexical environment. Useful for encapsulation, callbacks and factories.
- Risk: retaining large objects or stale values longer than intended.
- Common interview example: loop callbacks and `let` vs `var`.

## `this`
- In regular functions, `this` depends on how the function is called.
- Arrow functions capture lexical `this`.
- `call`, `apply`, `bind` set `this` for regular functions.
- Method extraction can lose its receiver.

## Prototype chain
Objects can inherit properties from another object through their prototype. Class syntax is primarily syntax over JavaScript's prototype-based model.

## Destructuring and spread
Destructuring extracts values. Spread copies enumerable properties/elements shallowly. Object spread is not a deep merge and later properties overwrite earlier ones.
