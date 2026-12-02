# Render Props and Compound Components

## Render Props
A component receives a function prop describing what to render:
```jsx
<DataProvider
  render={({ data, loading }) =>
    loading ? <Spinner /> : <List items={data} />
  }
/>
```
The provider owns behavior/data; caller controls output.

**Pros:** flexible rendering, explicit data flow, useful in libraries.

**Cons:** nested callbacks can reduce readability; inline functions can affect memoization; custom Hooks often provide simpler logic reuse.

## Compound Components
A parent and related children cooperate through context or shared composition:
```jsx
<Tabs>
  <Tabs.List>
    <Tabs.Trigger value="profile">Profile</Tabs.Trigger>
  </Tabs.List>
  <Tabs.Panel value="profile">...</Tabs.Panel>
</Tabs>
```
The parent owns selected state and children coordinate through context.

**Pros:** expressive API, flexible markup, clear component family.

**Cons:** more internal coordination, context and validation complexity, implicit parent-child requirements.

## When to use
Use render props where consumers need to control rendering from supplied state. Use compound components for cohesive interactive widgets with multiple coordinated parts (tabs, menus, accordions).

## Avoid
Do not create abstractions just to demonstrate a pattern. A few explicit props may be clearer for a small component.
