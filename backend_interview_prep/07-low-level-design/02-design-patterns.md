# Design Patterns

## Creational
- **Factory:** centralizes object creation when concrete type depends on input/config. Adds abstraction; avoid for trivial construction.
- **Builder:** constructs complex objects stepwise; useful for many optional fields. Adds code.
- **Singleton:** one instance per scope; global state and test coupling are risks. DI-managed singleton is often preferable.

## Structural
- **Adapter:** makes incompatible interfaces work together.
- **Decorator:** adds behavior by wrapping an object; wrappers can become layered.
- **Facade:** simplifies a complex subsystem behind one API.
- **Proxy:** controls access or adds behavior (lazy loading, security, remote access).

## Behavioral
- **Strategy:** interchangeable algorithms behind one interface.
- **Observer:** one-to-many event notification; beware lifecycle leaks and synchronous fan-out.
- **Command:** encapsulates an operation as an object; useful for queues, undo and audit.
- **Template Method:** base class defines algorithm skeleton; subclasses customize steps.

## Pattern selection
Name the changing behavior first, then choose the smallest pattern that addresses it. Patterns are tools, not requirements; plain functions/classes are often clearer.
