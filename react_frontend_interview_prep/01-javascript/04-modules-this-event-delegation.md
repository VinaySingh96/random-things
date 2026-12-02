# Modules, `this` and Event Delegation

## ES modules
`import`/`export` use static module structure, support tree-shaking and are evaluated with module scope. CommonJS uses `require`/`module.exports` and has different loading semantics. Build tools may transform either format.

## Named vs default exports
Named exports make symbol identity explicit and support multiple exports. Default exports allow arbitrary import names. Consistency is more important than style preference.

## Event propagation
Browser events can travel through capture → target → bubble.
- `stopPropagation()` stops further propagation.
- `preventDefault()` prevents a cancelable default action.
- They solve different problems.

## Event delegation
Attach one handler to a common ancestor and inspect `event.target`/`closest()`. Efficient for many or dynamically created children. Ensure keyboard interactions and nested target matching are correct.

## Event loop and UI responsiveness
Long synchronous tasks block input, painting and timers. Split work, use Web Workers for CPU-heavy work where possible, and yield appropriately.
