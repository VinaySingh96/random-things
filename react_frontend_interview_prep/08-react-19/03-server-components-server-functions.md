# React Server Components and Server Functions

## Server Components
Server Components render on the server and are not shipped as interactive component code to the browser. They can access server-side resources directly in a trusted server environment.

## Client Components
Client Components are included in the client bundle and can use browser APIs, state, effects and event handlers. Frameworks commonly use a client directive such as `"use client"` to mark a client boundary.

## Component boundary
A Server Component can render Client Components and pass serializable props. A Client Component cannot import a Server Component implementation as if it were ordinary client code; architecture and bundling are framework-aware.

## Benefits
- Less client JavaScript for server-rendered parts.
- Direct access to server data sources in appropriate environments.
- Composition of server data with interactive client islands.

## Costs and constraints
- Framework/build-tool integration is required.
- Serialization rules constrain props across boundaries.
- Client/server boundaries affect dependency placement and bundle size.
- Caching and authorization must be designed carefully.

## Server Functions / Server Actions
Server Functions run on the server and can be invoked through framework-integrated mechanisms. Treat them as network entry points: validate inputs, authenticate, authorize and handle replay/duplicate submissions. Never assume a hidden UI control protects a server function.

## Do not confuse
Server Components are about where components render and what code ships to the client. SSR can render HTML for components that still hydrate and run on the client; these are different concepts.
