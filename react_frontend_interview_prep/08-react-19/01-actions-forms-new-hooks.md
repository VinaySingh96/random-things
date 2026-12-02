# React 19: Actions, Forms and New Hooks

## Actions
React 19 supports Actions as a model for handling async mutations, pending state, errors and optimistic updates. Actions integrate with form submission and transition behavior.

## Function-valued form actions
A form can use an action function:
```jsx
<form action={async formData => {
  await saveProfile(formData);
}}>
  ...
</form>
```
In framework/server setups, the action may be a Server Function; in client-only apps it can be a client function. Understand the execution environment.

## `useActionState`
Manages the result/state of an Action and exposes pending state plus a dispatcher. Useful for form submissions with returned validation or server results.

## `useOptimistic`
Shows an optimistic state while an Action is pending, then reconciles with the final result. Rollback/reconciliation behavior must be considered when the action fails or concurrent updates occur.

## `use`
Reads a supported resource such as a Promise or Context during render. A pending Promise can activate the nearest Suspense boundary; rejection can reach an Error Boundary. Unlike ordinary Hooks, `use` has special conditional/loop calling rules, but must still be used within a component or Hook and follow its documented constraints.

## `useFormStatus`
From `react-dom`; reads status of the nearest parent form submission. It must be called from a descendant of that form, not the component rendering the form itself.

## Trade-offs
These APIs reduce hand-written pending/error/optimistic plumbing but are most valuable when the app's framework/data layer supports the Action model end to end.
