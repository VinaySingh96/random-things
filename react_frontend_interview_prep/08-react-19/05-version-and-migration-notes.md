# React Versions and Migration Notes

## Version baseline
The official React version page currently lists React 19.3 as latest. This handbook describes modern React 19 concepts but keeps compatibility notes where behavior differs.

## React 18 concepts still important
- `createRoot` enables modern root behavior.
- Automatic batching expanded across async contexts.
- Concurrent rendering foundations power transitions and Suspense integration.
- `useId`, `useTransition`, `useDeferredValue` and `useSyncExternalStore` are important APIs.

## React 19 concepts
- Actions and form Actions.
- `useActionState`, `useOptimistic`, `use`.
- Ref as a prop for function components.
- Improved metadata/resource handling and Server Components support through compatible frameworks.

## React 19.2 / 19.3
See `04-react-19-2-and-19-3.md` for version-specific APIs such as `useEffectEvent`, Activity, View Transitions and Fragment refs.

## Migration checklist
- Upgrade React and React DOM together.
- Check third-party libraries for peer dependency compatibility.
- Review ref forwarding and deprecated patterns.
- Test forms/actions and server rendering behavior.
- Verify hydration warnings and Strict Mode cleanup.
- Run production build, tests and browser-level smoke tests.
- Confirm server/framework compatibility for RSC features.

## Interview-safe wording
Say which version an API belongs to. Do not assume a feature is available merely because it appears in current React docs.
