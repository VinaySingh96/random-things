# React Fiber and Reconciliation

## What Fiber is
Fiber is React's internal architecture for representing work on components. A Fiber node stores information such as component/type, pending props, state, effects/flags, and links to parent/child/sibling nodes.

## Why it exists
The older stack reconciler performed work recursively and could block until finished. Fiber enables React to split work, prioritize updates, pause/restart render work and coordinate concurrent features.

## Reconciliation
React creates/compares element descriptions and determines what needs to be inserted, updated or removed. Type, key and position influence identity and state preservation.

## Current tree and work-in-progress tree
React maintains the currently committed tree and builds a work-in-progress version for an update. If rendering completes, React commits the result; work may be restarted or abandoned before commit.

## Important distinction
Fiber is an implementation detail, not a public API. Do not depend on private Fiber fields or claim every render is asynchronous. Urgent work can still be handled promptly.
