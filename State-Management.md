# State Management

Zentro uses [Zustand](https://github.com/pmndrs/zustand) for all global frontend state. There are 16+ stores, each scoped to one domain. Stores never call each other's action functions directly — shared data flows through the store's state (read), or through the command bus for side-effects.

---

## Slice pattern

Simple stores are a single flat `create()` call. Complex stores — where state and actions are logically grouped — use the **slice pattern**: each slice is a pure function that receives `set` / `get` and returns its portion of the store's interface.

**Example — `editorStore` slice composition:**

```ts
// stores/editor/tabSlice.ts
export function createTabSlice(set: SetState, get: GetState) {
    return {
        openTab: (tab: Tab) => set((s) => ({ ... })),
        closeTab: (tabId: string) => set((s) => ({ ... })),
    };
}

// stores/editor/groupSlice.ts
export function createGroupSlice(set: SetState, get: GetState) {
    return {
        addGroup: () => set((s) => ({ ... })),
        removeGroup: (groupId: string) => set((s) => ({ ... })),
    };
}

// stores/editorStore.ts
export const useEditorStore = create<EditorState>()(
    persist(
        (set, get) => ({
            ...createTabSlice(set, get),
            ...createGroupSlice(set, get),
            projectSessions: {},
        }),
        {
            name: STORAGE_KEY.EDITOR_SESSION,
            storage: safeEditorSessionStorage,  // quota-safe wrapper
            partialize: (state) => buildPersistedState(state),
        }
    )
);
```

---

## Store inventory

| Store file | Persistence | Purpose |
|---|---|---|
| `editorStore.ts` | `localStorage` (per-project session) | Tabs, tab groups, active tab, query content per tab |
| `connectionStore.ts` | in-memory | Active connection profile, connection status, database list |
| `projectStore.ts` | `localStorage` (recent IDs only) | Projects list, active project, environment metadata |
| `resultStore.ts` | in-memory (per project bucket) | Query rows, filter/sort expressions, pending edits/deletes |
| `schemaStore.ts` | in-memory (TTL cache) | Schema trees keyed by `ProfileName:DBName`, column definitions |
| `scriptStore.ts` | in-memory | Saved scripts per connection (loaded on demand from Go) |
| `bookmarkStore.ts` | in-memory | Line bookmarks per tab/connection |
| `settingsStore.ts` | Go preferences file (via `SetPreferences`) | Theme, font family, density, timeouts |
| `shortcutStore.ts` | Go preferences file | Keyboard bindings and user-defined shortcut rules |
| `layoutStore.ts` | `localStorage` | Sidebar/panel visibility, split sizes |
| `templateStore.ts` | in-memory | SQL snippet templates (loaded from Go on open) |
| `environmentStore.ts` | in-memory | Active environment key for current project |
| `statusStore.ts` | in-memory | Status bar text, transaction indicator |
| `rowDetailStore.ts` | in-memory | Selected-row detail panel content |
| `zoomStore.ts` | `localStorage` | Application zoom level |
| `sidebarUiStore.ts` | `localStorage` | Sidebar section expansion state |
| `connectionTreeUiStore.ts` | `localStorage` | Connection tree node expansion state |

---

## editorStore in depth

The editor store is the most complex. Its persisted unit is a **`ProjectEditorSession`** keyed by project ID:

```
projectSessions: {
    "<projectId>": {
        activeGroupId: "g1",
        groups: [
            {
                id: "g1",
                activeTabId: "t1",
                tabs: [
                    { id: "t1", type: "query",    query: "SELECT ...", title: "Query 1" },
                    { id: "t2", type: "table",     tableTabId: "...", title: "users"   },
                    { id: "t3", type: "git_diff",  ...                                  },
                ]
            }
        ]
    }
}
```

Tab types are defined in `constants.ts`:

```ts
export const TAB_TYPE = {
    QUERY:     'query',
    TABLE:     'table',
    SETTINGS:  'settings',
    SHORTCUTS: 'shortcuts',
    GIT_DIFF:  'git_diff',
} as const;
```

**Session persistence limits** — enforced in `buildPersistedProjectSessions` before writing to `localStorage`:

| Limit | Value | Rationale |
|---|---|---|
| Max stored project sessions | 12 | Prevent unbounded `localStorage` growth |
| Max groups per session | 6 | Realistic tab group ceiling |
| Max tabs per group | 30 | Practical per-group limit |
| Max query length stored | 20,000 chars | Reduced to 3,000 on `QuotaExceededError` |

Fields stripped before persistence: `isRunning`, `content`, `gitDiffBefore`, `gitDiffAfter`.

---

## resultStore in depth

Results live in a two-level map: `projectResults[projectId][tabId]`. `switchProject(projectId)` swaps the active bucket into `results` for O(1) per-tab access during rendering.

```ts
interface TabResult {
    columns: string[];
    columnTypes?: string[];
    rows: string[][];         // all streamed rows accumulated here
    isDone: boolean;
    hasMore: boolean;         // backend signals more pages available
    offset: number;           // current pagination offset
    isFetchingMore: boolean;
    filterExpr: string;       // user-typed filter (client-side)
    orderByExpr: string;      // user-applied sort
    pendingEdits?: Map<string, string>;   // unsaved cell edits keyed "rowIdx:colIdx"
    pendingDeletions?: Set<number>;       // row indices queued for DELETE
    pendingDraftRows?: DraftRow[];        // new rows from INSERT mode
    executionState: QueryExecutionState; // idle | running | done | error | cancelled
    progress: QueryProgress;
    cappedRows: number;
    wasRowCapApplied: boolean;
}
```

The store is fed by Wails events via `onQueryChunk` / `onQueryDone` helpers in `frontend/src/lib/events.ts`.

---

## schemaStore in depth

```
trees: {
    "MyProfile:mydb": [SchemaNode, ...]
}
cachedColumns: {
    "MyProfile:mydb:public:users": {
        columns: ColumnDef[],
        fetchedAt: 1710000000000   // unix ms
    }
}
cachedRelationships: {
    "MyProfile:mydb:public:users": {
        relationships: TableRelationship[],
        fetchedAt: ...
    }
}
pendingColumnRequests: {
    "MyProfile:mydb:public:users": Promise<ColumnDef[]>  // dedup in-flight
}
```

`checkAndFetchColumns` checks TTL (5 minutes), returns from cache if valid, or fires a single network call and stores the promise so concurrent callers get the same `Promise`.

---

## settingsStore in depth

Settings are persisted in a Go `utils.Preferences` struct (JSON file on disk, location managed by the backend). The store loads on app startup and writes on user change:

```ts
interface SettingsState {
    theme: string;          // 'dark' | 'light' | 'system'
    fontSize: number;       // 8–48 px
    fontFamily: string;     // key from FONT_PRESETS
    monoFamily: string;     // key from MONO_PRESETS
    accentColor: string;    // CSS color or ''
    density: DensityLevel;  // 'compact' | 'comfortable' | 'spacious'
    defaultLimit: number;   // rows per page (100–100000)
    queryTimeout: number;   // seconds
    connectTimeout: number; // seconds
    autoCheckUpdates: boolean;
    viewMode: boolean;      // read-only mode — disables all writes
}
```

`applyThemeToDOM` is called after every `save()` — it sets `data-theme`, `data-density`, and CSS custom properties on `document.documentElement` without a React re-render.

---

## Subscription patterns

**Selector subscription** — re-renders only when the selected slice changes:

```ts
const activeTabId = useEditorStore((s) => s.getCurrentSession()?.activeTabId ?? null);
```

**Out-of-render read** — in event handlers and service functions, never inside render:

```ts
const profile = useConnectionStore.getState().activeProfile;
```

**External subscription** — for non-React code that needs to react to state changes:

```ts
useSchemaStore.subscribe(
    (state) => state.trees,
    (trees) => {
        registerContextAwareSQLCompletion(monaco); // refresh completion on schema change
    }
);
```

---

## Store interaction flow

```
Wails event: "query:chunk"
    ↓
onQueryChunk(payload) [events.ts]
    ↓
resultStore.appendRows(tabId, columns, rows, tableName, primaryKeys)
    ↓
React grid component subscribed to resultStore[tabId].rows re-renders
```

```
User clicks "Run Query"
    ↓
emitCommand(DOM_EVENT.RUN_QUERY_ACTION, { tabId })
    ↓
MonacoEditor onCommand listener reads editorStore.getState().getActiveTab().query
    ↓
queryService.executeQuery(tabId, query)
    ↓
Wails IPC → App.ExecuteQuery() → Go QueryService → streams events back
```
