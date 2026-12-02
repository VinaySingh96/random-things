# React Project Defence Checklist

Use only claims you can support with actual implementation details and measurements.

## Architecture
- How did you split screens, shared components, hooks, services and feature modules?
- What state was local, shared, URL-owned or server-owned?
- How did you model loading, error, empty and success states?
- How did you handle navigation, deep links and permissions?

## Rendering and performance
- What was the performance problem and how was it measured?
- Was the bottleneck JavaScript, React rendering, DOM/native UI, network or assets?
- Did you use memoization, list virtualization, pagination or code splitting?
- What did the before/after metrics show?

## Data and reliability
- How did you prevent stale API responses?
- How did you handle retries, duplicate submissions and offline behavior?
- How were authentication expiry and refresh handled?
- How did you avoid leaking user/tenant-specific cached data?

## Reuse and patterns
- Where did you use custom Hooks?
- Did you use HOC, render props or compound components? Why?
- How did you avoid over-generalized components?
- How did you manage shared design tokens and accessibility?

## Testing and delivery
- What did you unit test vs integration/E2E test?
- How did you debug production errors?
- How were environment variables and secrets handled?
- How did you deploy and roll back frontend releases?

## Answer structure
Context → user/business problem → constraints → options → decision → implementation → measurable outcome → lessons/improvements.
