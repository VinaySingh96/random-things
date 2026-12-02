# Core Java

## OOP pillars
- **Encapsulation:** keep state private; expose controlled operations. Improves invariants, but adds accessor/boilerplate.
- **Abstraction:** expose what an object does, hide implementation. Interfaces define contracts; abstract classes can share state/implementation.
- **Inheritance:** reuse/extend behavior through `is-a`. Powerful but couples subclasses to base-class behavior; prefer composition when reuse is the only goal.
- **Polymorphism:** same contract, different runtime implementation. Dynamic dispatch resolves overridden instance methods at runtime.

## `==` vs `equals`
- `==` compares primitive values or object references.
- `equals()` compares logical equality when overridden.
- If `equals()` is overridden, `hashCode()` must be consistent: equal objects must have equal hashes.

## `final`, `finally`, `finalize`
- `final`: prevents reassignment, overriding, or inheritance depending on target.
- `finally`: cleanup block; may not execute on abrupt JVM termination.
- `finalize()`: deprecated; do not use for resource management. Prefer try-with-resources.

## String, StringBuilder, StringBuffer
- `String` is immutable and may be interned.
- `StringBuilder` is mutable and not synchronized; best for local string construction.
- `StringBuffer` is synchronized; usually unnecessary unless shared mutation is truly required.

## Checked vs unchecked exceptions
- Checked: compiler requires handling/declaring; useful for recoverable conditions in APIs.
- Unchecked (`RuntimeException`): programming errors or failures callers may not reasonably recover from.
- Avoid swallowing exceptions; preserve cause and add meaningful context.

## Interface vs abstract class
| Interface | Abstract class |
|---|---|
| Defines capability/contract; multiple can be implemented | Shared base type/state; single class inheritance |
| Can have default/static methods | Can have constructors and instance fields |
| Good for decoupling | Good for closely related types |

## Generics
- Provide compile-time type safety and reduce casts.
- Java generics use type erasure; most parameterized type information is unavailable at runtime.
- PECS: Producer Extends, Consumer Super (`? extends T` for reading; `? super T` for writing).

## Immutability
- Make class/state non-mutable, fields private/final, avoid leaking mutable references, defensively copy collections.
- Pros: easier concurrency, caching, reasoning and testing.
- Cons: copying/allocation overhead; use persistent or carefully scoped mutable structures where justified.
