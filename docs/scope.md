# @shortcut – Project Scope

Framework-agnostic keyboard shortcut library with high-quality React and Angular adapters.

## Design Decisions (final)

| Topic | Decision |
|-------|----------|
| Bundle format | ESM only |
| `preventDefault` | Opt-in: `{ preventDefault: true }` |
| Sequences | Separate API (not via `register`), configurable timeout, default 500ms |
| React scope reactivity | `useSyncExternalStore` – no Context/Provider needed |
| Angular min version | 17+ (Signals required) |
| `mod` modifier | `Meta` (Cmd) on macOS, `Ctrl` on Windows/Linux; resolved once at init via `navigator`; SSR default: `isMac = false` |

## Core Architecture

**SSR-safe by design:** The core never touches browser APIs directly. It receives a `ShortcutEnvironment` object:

```ts
interface ShortcutEnvironment {
  addEventListener: (type: string, handler: EventListener) => void
  removeEventListener: (type: string, handler: EventListener) => void
  isMac: boolean
}
```

Browser adapters pass real `window`-based implementations; server adapters pass no-ops.

**Event matching – dual key+code:** Matches `event.key` first, then falls back to `event.code` (US-layout mapping). Solves non-US keyboard layouts (e.g. `/` = `Shift+7` on German layout).

**Scoping:** Stack-based in core. Global scope (`"global"`) always fires. Adapters push/pop scopes (e.g. on modal open/close). React uses `useSyncExternalStore`; Angular exposes the stack as a Signal.

**Priority / conflict resolution:** Default priority `0`. Highest priority wins; ties resolved LIFO. Dev-mode warns on conflicts.

**Sequences:** Registered via dedicated APIs, not `register()`. Timeout configurable per call.

## Public APIs

### `@shortcut/core`
- `register(pattern, handler, options?)` → cleanup fn
- `ShortcutEnvironment` injection
- `subscribe` / `getSnapshot` for scope stack (external store pattern)
- Zero dependencies, target < 3kb gzip

### `@shortcut/react`
- `useShortcut(keys, handler, options?)`
- `useSequence(steps, handler, options?)` – default timeout 500ms
- `useShortcutScope(scopeName)`
- `configure(options)` – one-time core singleton setup
- `<CheatSheet />` – headless-capable with default styling
- SSR: `'use client'` boundary, registration only in `useEffect`

### `@shortcut/angular`
- `ShortcutService` – DI-based imperative registration (`providedIn: 'root'`)
- `[shortcut]="'mod+k'" (shortcutFired)="..."` directive
- `[sequence]="['g','i']" [sequenceTimeout]="600" (sequenceFired)="..."` directive
- `shortcut.toSignal('mod+k')` – Signal integration
- `<CheatSheet />` standalone component
- SSR: uses `PLATFORM_ID` + `isPlatformBrowser()`

## Cheat Sheet
Auto-generated from registered shortcuts. Shortcuts accept `description` and `group` options. Triggered by `?` key by default.

## Quality Targets
- Core bundle: **< 3kb gzip**, zero dependencies
- 100% test coverage on event-matching and conflict resolution logic
- All public APIs documented with JSDoc

## Out of Scope (Backlog)
Touch/mobile gestures, gamepad, full non-US layout mapping, user-defined shortcut overrides, visual shortcut recorder.
