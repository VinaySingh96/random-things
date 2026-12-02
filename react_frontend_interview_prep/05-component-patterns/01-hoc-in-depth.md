# Higher-Order Components (HOC)

## Definition
A Higher-Order Component is a function that takes a component and returns an enhanced component:
```jsx
const Enhanced = withFeature(BaseComponent);
```
A HOC is a component-composition pattern, not a special React API.

## Example
```jsx
function withLoading(Component) {
  return function WithLoading({ isLoading, ...props }) {
    if (isLoading) return <p>Loading…</p>;
    return <Component {...props} />;
  };
}

const UserListWithLoading = withLoading(UserList);
```
The wrapper adds behavior/presentation while reusing the wrapped component.

## Common use cases
- Cross-cutting behavior shared by multiple screens.
- Legacy class-component reuse (e.g. subscriptions, data injection).
- Permission/feature gating or instrumentation where a wrapper is appropriate.
- Adapting a component to a library contract.

## HOC rules and pitfalls
1. Do not create HOCs during render; it creates a new component type and can remount the subtree.
2. Pass unrelated props through (`...props`).
3. Avoid prop-name collisions; define precedence and naming.
4. Preserve static methods when required (or use a hoisting utility).
5. Set a useful `displayName` for DevTools.
6. Forward refs deliberately; ordinary prop spreading does not automatically preserve refs in older React patterns.
7. Avoid mutating the wrapped component; return a new component.

## Pros
- Reuses behavior across components.
- Can wrap components without changing their implementation.
- Works with function and class components.

## Cons
- Wrapper nesting can make trees harder to debug.
- Prop collisions and implicit injected props complicate contracts.
- Ref/static-method handling needs care.
- Hooks often express reusable behavior with less indirection.

## HOC vs custom Hook
| HOC | Custom Hook |
|---|---|
| Reuses behavior by wrapping a component | Reuses logic inside a component |
| Can inject props or alter rendering | Returns values/functions; caller controls UI |
| Adds a component layer | No extra wrapper component by itself |
| Useful for component adaptation and legacy patterns | Usually preferred for modern shared stateful logic |

## HOC vs render props
Both reuse behavior. HOC injects behavior through a wrapper/props; render props pass behavior/data to a function child. Custom Hooks are often simpler for logic reuse, but render props remain useful when the caller needs control over the rendered UI.

## Interview follow-ups
- Why should a HOC not be declared inside render?
- How do you preserve refs and static properties?
- How do you avoid prop collisions?
- When is a custom Hook a better abstraction?
