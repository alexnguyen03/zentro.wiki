# Plugin and Command System

Zentro has two related but distinct extension mechanisms:

1. **commandBus** — a typed DOM `CustomEvent` bus for intra-app communication between any components, no matter where they are in the React tree.
2. **Plugin registry** — a lightweight contribution system that allows external (or internal) plugins to declare commands, menu items, and data providers.

---

## commandBus

**Location:** `frontend/src/lib/commandBus.ts`

The command bus wraps the browser's native `window.dispatchEvent` / `window.addEventListener` with a fully typed API. It is the standard way components signal each other without shared props or direct imports.

### API

```ts
// Emit a command (fire-and-forget)
emitCommand(name: CommandName, payload?: CommandPayloadMap[typeof name]): void

// Listen for a command (returns a cleanup function)
onCommand(name, handler, options?): () => void
```

### CommandPayloadMap

All valid commands and their payload types are declared in `frontend/src/lib/commandBus.ts`:

```ts
export type CommandPayloadMap = {
    [DOM_EVENT.OPEN_PROJECT_HUB]:         ProjectHubLaunchIntent | undefined;
    [DOM_EVENT.OPEN_CONTEXT_SEARCH]:      undefined;
    [DOM_EVENT.OPEN_ENVIRONMENT_SWITCHER]:undefined;
    [DOM_EVENT.CLOSE_ACTIVE_TAB]:         undefined;
    [DOM_EVENT.RUN_QUERY_ACTION]:         { tabId: string };
    [DOM_EVENT.RUN_EXPLAIN_ACTION]:       { tabId: string; analyze: boolean };
    [DOM_EVENT.FORMAT_QUERY_ACTION]:      { tabId?: string } | undefined;
    [DOM_EVENT.TOGGLE_BOOKMARK_ACTION]:   { tabId?: string } | undefined;
    [DOM_EVENT.NEXT_BOOKMARK_ACTION]:     { tabId?: string } | undefined;
    [DOM_EVENT.OPEN_QUERY_COMPARE]:       undefined;
    [DOM_EVENT.OPEN_TABLE_EXPORT]:        { tableTabId: string };
    [DOM_EVENT.OPEN_RESULT_EXPORT]:       { tabId: string };
    [DOM_EVENT.JUMP_TO_LINE_ACTION]:      { tabId: string; line: number };
    [DOM_EVENT.SAVE_TAB_ACTION]:          string | undefined;
    [DOM_EVENT.RENAME_TAB]:              string;
};
```

### DOM_EVENT constants

Defined in `frontend/src/lib/constants.ts`:

```ts
export const DOM_EVENT = {
    OPEN_PROJECT_HUB:          'open-project-hub',
    OPEN_CONTEXT_SEARCH:       'open-context-search',
    OPEN_ENVIRONMENT_SWITCHER: 'open-environment-switcher',
    CLOSE_ACTIVE_TAB:          'close-active-tab',
    RUN_QUERY_ACTION:          'run-query-action',
    RUN_EXPLAIN_ACTION:        'run-explain-action',
    FORMAT_QUERY_ACTION:       'format-query-action',
    TOGGLE_BOOKMARK_ACTION:    'toggle-bookmark-action',
    NEXT_BOOKMARK_ACTION:      'next-bookmark-action',
    OPEN_QUERY_COMPARE:        'open-query-compare',
    OPEN_TABLE_EXPORT:         'open-table-export',
    OPEN_RESULT_EXPORT:        'open-result-export',
    JUMP_TO_LINE_ACTION:       'jump-to-line-action',
    SAVE_TAB_ACTION:           'zentro:save-script',
    RENAME_TAB:               'zentro:rename-tab',
} as const;
```

### Usage examples

**Emit a command:**

```ts
import { emitCommand } from '../lib/commandBus';
import { DOM_EVENT } from '../lib/constants';

// Trigger the active query tab to run its query
emitCommand(DOM_EVENT.RUN_QUERY_ACTION, { tabId: activeTabId });

// Open the context search dialog (no payload)
emitCommand(DOM_EVENT.OPEN_CONTEXT_SEARCH);
```

**Listen for a command (in a React component):**

```ts
import { useEffect } from 'react';
import { onCommand } from '../../lib/commandBus';
import { DOM_EVENT } from '../../lib/constants';

useEffect(() => {
    return onCommand(DOM_EVENT.FORMAT_QUERY_ACTION, (payload) => {
        const targetTabId = payload?.tabId ?? activeTabId;
        formatQueryInEditor(targetTabId);
    });
}, [activeTabId]);
```

**Listen once:**

```ts
onCommand(DOM_EVENT.JUMP_TO_LINE_ACTION, ({ tabId, line }) => {
    editor.revealLineInCenter(line);
}, { once: true });
```

### Adding a new command

1. Add the constant to `DOM_EVENT` in `frontend/src/lib/constants.ts`.
2. Add the payload type to `CommandPayloadMap` in `frontend/src/lib/commandBus.ts`.
3. Emit with `emitCommand` in the source component.
4. Listen with `onCommand` in the target component.

No registration step is needed — it is just a typed `CustomEvent`.

---

## Keyboard shortcut system

The shortcut system is separate from the command bus, but the two are connected: shortcuts fire commands.

**Key files:**

- `frontend/src/lib/shortcutRegistry.ts` — `CommandId` union type and default bindings
- `frontend/src/lib/shortcutRules.ts` — `ShortcutRule`, binding normalization, conflict detection
- `frontend/src/stores/shortcutStore.ts` — persists user-customized bindings in Go preferences
- `frontend/src/features/shortcuts/useGlobalShortcuts.ts` — global `keydown` listener that maps key events to commands
- `frontend/src/features/shortcuts/whenExpression.ts` — evaluates `when` guards (e.g., `"editorFocused"`)

---

## Plugin registry (frontend)

**Location:** `frontend/src/features/plugin/`

### Concepts

| Type | Description |
|---|---|
| `PluginManifest` | Identity: `id`, `version`, `minAppVersion`, `capabilities[]` |
| `PluginCapability` | `'ui.commands'` \| `'ui.menu'` \| `'data.providers'` |
| `PluginContribution` | A manifest + optional commands, menus, dataProviders |
| `PluginCommandContribution` | A command with `id: ext.<name>`, `title`, `category`, `defaultBinding`, `handlerKey` |

### Registering a plugin contribution

```ts
import { registerPluginContribution } from '../features/plugin/registry';

const unregister = registerPluginContribution({
    manifest: {
        id: 'my-plugin',
        version: '1.0.0',
        minAppVersion: '0.2.0',
        capabilities: ['ui.commands'],
    },
    commands: [
        {
            id: 'ext.my-plugin.runSomething',
            title: 'My Plugin: Run Something',
            category: 'Editor',
            defaultBinding: 'ctrl+shift+m',
            handlerKey: 'runSomething',
        },
    ],
});

// Later, to remove:
unregister();
```

### Resolving plugin commands

`resolvePluginCommands` is called by the command palette / shortcut system to enumerate all registered extension commands:

```ts
import { resolvePluginCommands } from '../features/plugin/registry';

const commands = resolvePluginCommands((pluginId, handlerKey) => {
    // Return the actual handler function for this plugin+handlerKey
    return () => pluginHandlers[pluginId][handlerKey]();
});
```

### Command categories

| Category | Description |
|---|---|
| `'Editor'` | Actions on the SQL editor |
| `'Layout'` | Panel/sidebar visibility |
| `'Connection'` | Connection and database actions |
| `'View'` | UI modes |
| `'App'` | Application-level actions |

### Plugin command IDs

Plugin command IDs must be prefixed with `ext.` (enforced by the TypeScript type `id: \`ext.${string}\``). This prevents plugins from shadowing built-in command IDs.

---

## Backend plugin registry (Go)

`internal/extensions/plugin/` provides a backend `InMemoryRegistry` for Go-side plugins. It is currently used for the license system. Its API mirrors the frontend pattern:

```go
type Registry interface {
    Register(p Plugin) error
    Get(id string) (Plugin, bool)
    List() []Plugin
}
```

The `App` struct holds a `*pluginext.InMemoryRegistry` injected at construction time.

---

## usePluginCommandBridge

`frontend/src/features/plugin/usePluginCommandBridge.ts` is a React hook that runs at the top of the component tree. It reads all registered `ui.commands` contributions, resolves their handlers, and registers them with the shortcut store so they participate in binding conflict detection and the command palette.
