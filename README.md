# @shortcut

A framework-agnostic keyboard shortcut library for React and Angular applications, including full SSR support.

## Why

Existing shortcut libraries are either too simple (no conflict resolution, no scoping), poorly maintained, or tightly coupled to a single framework. `@shortcut` solves this with a zero-dependency core that handles all the hard parts, and thin framework adapters on top.

## Packages

| Package | Description |
|---|---|
| `@shortcut/core` | Framework-agnostic logic — pure TypeScript, zero dependencies |
| `@shortcut/react` | `useShortcut()`, `useSequence()`, `useShortcutScope()`, `<CheatSheet />` |
| `@shortcut/angular` | `ShortcutService`, `shortcut` directive, Signal support, `<CheatSheet />` |

## Key Features

**Shortcut registration** — register shortcuts as string patterns (`"mod+k"`, `"g i"`, `"Escape"`). A cleanup function is returned; no manual deregistration needed.

**`mod` abstraction** — `mod` resolves to `Cmd` on macOS and `Ctrl` on Windows/Linux automatically.

**Keyboard layout awareness** — matches on both `event.key` (what the user sees) and `event.code` (physical key) to handle non-US layouts correctly. Registering `"/"` works even on a German keyboard where the key is `Shift+7`.

**Scoping** — assign shortcuts to a named scope (`{ scope: "modal" }`). Only the active scope fires. A `"global"` scope always fires regardless of the scope stack. React uses `useSyncExternalStore`; Angular exposes the scope stack as a Signal.

**Conflict resolution** — when multiple handlers share the same shortcut and scope, the one with the highest `priority` wins. At equal priority, last registered wins (LIFO). Dev-mode logs a warning on conflict.

**Key sequences** — multi-step sequences (`"g"` then `"i"`) via a dedicated API (`useSequence` in React, `sequence` directive in Angular) with a configurable timeout (default 500ms).

**Cheat sheet** — auto-generated from all registered shortcuts. Shortcuts can carry `description` and `group` metadata. A ready-made UI component ships with each framework adapter. Default trigger: `?`.

**SSR safe** — the core never touches browser APIs directly. Framework adapters inject a `ShortcutEnvironment` (real `window` in the browser, no-op on the server). Works with Next.js App Router and Angular Universal out of the box.

## API Sketch

### React

```ts
// Register a shortcut
useShortcut("mod+k", () => openSearch(), { description: "Open search" })

// Key sequence
useSequence(["g", "i"], () => goToInbox(), { timeout: 600 })

// Activate a scope (e.g. when a modal opens)
useShortcutScope("modal")
```

### Angular

```html
<!-- Declarative shortcut -->
<div [shortcut]="'mod+k'" (shortcutFired)="openSearch()">...</div>

<!-- Key sequence -->
<div [sequence]="['g', 'i']" [sequenceTimeout]="600" (sequenceFired)="goToInbox()">...</div>
```

```ts
// Imperative (via DI)
this.shortcutService.register("mod+k", () => this.openSearch())

// Reactive signal
const searchOpen = this.shortcutService.toSignal("mod+k")
```

## Design Goals

- Core bundle **< 3 kb gzip**
- Zero runtime dependencies in `@shortcut/core`
- 100% test coverage on event-matching and conflict resolution logic
- Strict TypeScript throughout — no `any`, full autocomplete for modifiers and options
- ESM only

## Not in Scope (for now)

- Touch / mobile gesture support
- Gamepad support
- Full internationalized layout mapping beyond US reference layout
- User-configurable shortcut overrides / visual shortcut recorder
