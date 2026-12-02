# LLD: OOP and SOLID

## SOLID
- **S — Single Responsibility:** one reason to change. Avoid god classes; too many tiny classes can add indirection.
- **O — Open/Closed:** extend behavior without repeatedly modifying stable code. Use strategy/polymorphism; avoid speculative abstractions.
- **L — Liskov Substitution:** subtype must preserve base-type behavioral contract.
- **I — Interface Segregation:** small focused interfaces; clients should not depend on unused methods.
- **D — Dependency Inversion:** high-level policy depends on abstractions, not concrete details.

## Composition vs inheritance
Composition delegates behavior to collaborators; it is flexible and reduces fragile base-class coupling. Inheritance is appropriate for a genuine substitutable `is-a` relationship.

## Encapsulation and invariants
Objects should protect valid state. Prefer methods such as `reserve()` over public setters that allow impossible states.

## LLD interview flow
1. Clarify scope and use cases.
2. Identify entities and responsibilities.
3. Define relationships and invariants.
4. Define interfaces and key methods.
5. Implement core flow first.
6. Add edge cases, extensibility and tests.
7. Explain trade-offs; do not over-engineer.
