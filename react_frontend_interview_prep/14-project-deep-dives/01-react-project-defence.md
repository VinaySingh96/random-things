# React Project Deep-Dive Preparation

Use these prompts to prepare truthful stories from your own React / React Native work.

## Architecture
- How did you divide screens, components, hooks, services and shared utilities?
- How did you decide what state was local vs global vs server state?
- How did you handle navigation and deep links?
- How did you enforce consistent UI and reusable components?

## Performance
- What was the actual bottleneck: JS thread, React renders, network, image loading or native rendering?
- How did you measure it?
- Did you use memoization, list virtualization, pagination or code splitting?
- What did the before/after measurement show?

## Data and reliability
- How did you handle loading, empty, error and retry states?
- How did you prevent stale API responses?
- How did you handle offline behavior and duplicate submissions?
- How were auth/session expiry and refresh handled?

## React Native-specific follow-ups
- JS thread vs UI thread.
- Native bridge / JSI at a high level.
- FlatList virtualization and key extraction.
- App lifecycle, permissions and secure storage.
- Android build size, Gradle, native dependencies and release debugging.

## Answer format
Context → user problem → constraints → options → decision → implementation → measured result → what you would improve.
