# Common Frontend Interview Follow-Ups

## Rendering
- What causes a component to re-render?
- Does re-render always update the DOM?
- How do keys affect state preservation?
- Why can an effect run more than once in development?

## Hooks
- Why are hooks restricted to top-level calls?
- How do stale closures happen?
- When should an effect be removed in favor of derived state or an event handler?
- What is the difference between `useMemo` and `useCallback`?

## Performance
- How would you debug a slow page?
- When does `React.memo` help or hurt?
- How do you render 50,000 rows?
- How do you prevent request waterfalls?

## Architecture
- When would you use Context vs Redux Toolkit?
- How do you isolate server state from UI state?
- How do you design reusable components without over-generalizing?
- How do you handle feature-level errors?

## Browser and security
- Explain event bubbling and delegation.
- Explain CORS and preflight.
- localStorage vs cookies for tokens?
- How do you prevent XSS and CSRF?

## Testing
- What should be unit tested vs integration tested?
- Why query by role/label?
- How do you test loading and retry behavior?
- What makes E2E tests flaky?
