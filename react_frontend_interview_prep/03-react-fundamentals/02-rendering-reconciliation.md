# Rendering and Reconciliation

## Render vs commit
Render phase calculates what UI should look like; commit phase applies changes. Rendering may be repeated or interrupted in concurrent-capable React; render logic must remain pure.

## What triggers a render?
- A component's state update.
- A parent re-render (unless skipped by a valid optimization).
- A context value it consumes changes.
- External-store subscription updates through its subscription mechanism.

A render does not necessarily mean every DOM node is changed.

## Reconciliation
React compares the new element tree with the previous one. Type, position and key influence whether state is preserved or a subtree is replaced.

## Keys and identity
Stable keys let React match list items across updates. Index keys can attach state to the wrong item after reorder. Random keys force remounts and lose local state.

## State preservation
State is associated with a component's position/identity in the rendered tree. Changing component type or key at a position resets that subtree's state.

## Strict Mode
In development, Strict Mode may intentionally re-run render logic and effect setup/cleanup to expose impure code and missing cleanup. It does not mean production always runs effects twice.
