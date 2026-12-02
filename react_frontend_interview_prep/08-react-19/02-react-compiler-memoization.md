# React Compiler and Memoization

## React Compiler
The React Compiler analyzes component code and can automatically memoize values/functions/components to reduce unnecessary recalculation and rerender work.

## What it changes
In a compatible setup, many manual `useMemo`, `useCallback` and `React.memo` optimizations may be unnecessary. Compiler behavior depends on configuration, supported syntax and library/tooling integration.

## What it does not solve
- It does not make expensive algorithms cheap.
- It does not fix excessive network requests or poor data models.
- It does not make impure rendering correct.
- It does not remove the need to measure performance.

## Manual memoization
Still understand `useMemo`, `useCallback` and `React.memo` for existing codebases and compiler opt-outs/limitations. Do not blindly remove all memoization without checking compiler setup and performance.

## Interview answer
Explain the classic manual memoization model, then mention the compiler as an evolving optimization that can infer many memoization opportunities in supported builds.
