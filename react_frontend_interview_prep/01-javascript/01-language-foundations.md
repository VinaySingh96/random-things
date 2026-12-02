# JavaScript Language Foundations

## Execution context
A function/global execution context contains lexical environment, variable bindings, scope information and `this` binding rules. The call stack tracks active execution contexts.

## `var`, `let`, `const`
- `var`: function-scoped, redeclarable, hoisted and initialized to `undefined`.
- `let`: block-scoped, reassignable; inaccessible in the temporal dead zone before initialization.
- `const`: block-scoped and cannot be reassigned; referenced objects can still mutate.
Prefer `const`, then `let`; avoid `var` in new code.

## Primitive vs reference values
Primitive values are copied as values. Objects and arrays are accessed through references; assigning one variable to another copies the reference. Spread creates a shallow copy, not a deep clone.

## Equality
- `===`: strict equality; preferred in most application code.
- `==`: coercive equality; has non-obvious conversion rules.
- `Object.is`: differs for `NaN` and signed zero.
Objects compare by identity unless an explicit comparison is implemented.

## Scope and hoisting
Lexical scope follows source structure. Closures can access bindings from the scope where the function was created. `let`/`const` are hoisted in the sense that bindings exist, but the temporal dead zone prevents access before initialization.

## `this`
Regular function `this` depends on call-site. Arrow functions capture lexical `this`. `call`, `apply`, and `bind` can set `this` for regular functions. Extracting a method can lose its receiver.

## Prototypes and classes
Objects delegate property lookup through a prototype chain. `class` syntax provides a familiar constructor/inheritance model on top of prototypes. Prefer composition when inheritance does not represent a true substitutable relationship.
