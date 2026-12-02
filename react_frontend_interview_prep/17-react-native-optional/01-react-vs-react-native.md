# Optional: React vs React Native

This section is optional for web React interviews but useful when discussing React Native experience.

## Shared concepts
Both use React's component model, props/state, Hooks and reconciliation concepts. React Native uses native host components instead of browser DOM elements.

## Rendering target
Web React renders DOM through React DOM. React Native renders platform-native UI primitives through its renderer; CSS/DOM/browser APIs are not directly available.

## JS thread and UI thread
JavaScript logic runs on the JS runtime/thread; native UI work is handled by platform threads/rendering systems. Heavy JS can delay JS-driven interactions even if native rendering continues.

## FlatList
Virtualizes large lists. Use stable keys, `getItemLayout` when dimensions are fixed, and tune windowing only after measuring. Avoid expensive row renders.

## Native integrations
Permissions, secure storage, push notifications and device APIs often require native modules or platform-specific configuration.

## Interview link
Explain which React concepts transfer directly and which depend on the host renderer/platform.
