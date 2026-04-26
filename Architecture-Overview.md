# Architecture Overview

Zentro is a desktop database client built with [Wails v2](https://wails.io/), which embeds a Go backend and a React/TypeScript frontend inside a single native binary. The two sides communicate over a WebView bridge that Wails manages — the frontend never opens raw sockets to the database; all I/O goes through Go.

---

## High-level component map

```
┌─────────────────────────────────────────────────────────────┐
│                     Native OS Window                        │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              React / TypeScript (WebView)              │  │
│  │                                                        │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐ │  │
│  │  │ Zustand  │  │ Services │  │  Monaco / shadcn/ui  │ │  │
│  │  │  stores  │◄─│  layer   │  │   components         │ │  │
│  │  └──────────┘  └────┬─────┘  └──────────────────────┘ │  │
│  │                     │ wailsjs/* (auto-generated)        │  │
│  └─────────────────────┼────────────────────────────────── ┘  │
│                        │  Wails IPC bridge (JSON-RPC/WS)      │
│  ┌─────────────────────┼──────────────────────────────────┐  │
│  │            Go backend (internal/app/)                  │  │
│  │                     │                                  │  │
│  │  ┌──────────────────▼──────────────────────────────┐  │  │
│  │  │              App struct (facades)                │  │  │
│  │  │  ConnectionFacade  QueryFacade  ProjectFacade   │  │  │
│  │  │  ScriptFacade   BookmarkFacade  GitFacade  …    │  │  │
│  │  └──────────┬──────────────────────────────────────┘  │  │
│  │             │ calls                                    │  │
│  │  ┌──────────▼──────────────────────────────────────┐  │  │
│  │  │         Domain services (internal/app/)          │  │  │
│  │  │  QueryService  ConnectionService  SchemaService  │  │  │
│  │  │  ProjectService  ScriptService  BookmarkService  │  │  │
│  │  │  HistoryService  GitTrackingService  …           │  │  │
│  │  └──────────┬──────────────────────────────────────┘  │  │
│  │             │ driver.DatabaseDriver interface           │  │
│  │  ┌──────────▼──────────────────────────────────────┐  │  │
│  │  │      Driver adapters (internal/driver/)          │  │  │
│  │  │   postgres   mysql   mssql   sqlite              │  │  │
│  │  └──────────┬──────────────────────────────────────┘  │  │
│  └─────────────┼──────────────────────────────────────────┘  │
│                │  database/sql + driver-specific libraries     │
│           ┌────▼─────────────────────────────┐               │
│           │   PostgreSQL / MySQL / MSSQL / SQLite             │
│           └──────────────────────────────────┘               │
└─────────────────────────────────────────────────────────────┘
```

---

## Event flow

Two separate event channels exist, and they never collide:

### Wails events — Go → Frontend

Emitted by `EventEmitter` (`internal/app/event_emitter.go`) via `runtime.EventsEmit`. The frontend listens through typed helpers in `frontend/src/lib/events.ts`.

```
Go service                  Wails bridge               Frontend store
──────────                  ────────────               ──────────────
QueryService.streamSelect
  → emitter.Emit(ctx,       ─── WebSocket ──►  onQueryChunk()
      "query:chunk", data)                       resultStore.appendRows()

ConnectionService.connect
  → emitter.Emit(ctx,       ─── WebSocket ──►  onConnectionChanged()
      "connection:changed")                      connectionStore.set*()
```

Key event names (`frontend/src/lib/events.ts`):

| Constant | Direction | Purpose |
|---|---|---|
| `connection:changed` | Go → FE | Connection status / profile |
| `schema:databases` | Go → FE | Database list after connect |
| `schema:loaded` | Go → FE | Full schema tree ready |
| `schema:error` | Go → FE | Schema fetch failed |
| `query:started` | Go → FE | Statement about to run |
| `query:chunk` | Go → FE | Rows streamed (paginated) |
| `query:done` | Go → FE | Statement finished |
| `transaction:status` | Go → FE | TX begin / commit / rollback |

### DOM custom events — Frontend intra-component

`emitCommand` / `onCommand` in `frontend/src/lib/commandBus.ts` dispatch typed `CustomEvent` on `window`. This decouples UI components without requiring a shared prop or store.

```
Toolbar button click
  → emitCommand(DOM_EVENT.RUN_QUERY_ACTION, { tabId })
      → window.dispatchEvent(new CustomEvent(...))
          → MonacoEditor listener
              → queryService.executeQuery(tabId, query)
                  → App.ExecuteQuery() [Wails IPC]
```

---

## Key design patterns

### Facade pattern (Go)

The single `App` struct in `internal/app/app.go` is the only object Wails binds to the frontend (`Bind: []interface{}{app}`). Its methods are split across domain-specific facade files, each thin — they validate inputs and delegate to a dedicated service:

```
app_connection_facade.go  → ConnectionService
app_query_tx_facade.go    → QueryService + TransactionService
app_project_facade.go     → ProjectService
app_misc_facades.go       → ScriptService, BookmarkService, TemplateService, …
app_git_tracking_facade.go→ GitTrackingService
app_source_control_facade.go → SourceControlService
```

### Hexagonal / Ports & Adapters (Go driver layer)

`internal/driver/driver.go` defines three focused interfaces (`Connector`, `SchemaFetcher`, `QueryDialect`) composed into `DatabaseDriver`. Each database has an adapter in `internal/driver/<name>/`. The core registry (`internal/core/registry.go`) stores them by name; `main.go` registers all four at startup — no reflection, no magic.

### Service layer (Go)

Services (`QueryService`, `ConnectionService`, etc.) hold all business logic. They accept their dependencies (DB handle, logger, preference getter, emitter) as constructor arguments, making them independently testable. Facade methods are one-liners that call the service.

### Zustand slice pattern (TypeScript)

Complex stores (`editorStore`) split state into named slices (`tabSlice`, `groupSlice`) using composer functions and assemble them in the top-level `create()` call. Simpler stores are single flat objects. All stores expose only action functions — components never mutate state directly.

### Command Bus (TypeScript)

`commandBus.ts` wraps the browser's native `CustomEvent` API with a typed `CommandPayloadMap`. This lets any component emit a command (e.g., `FORMAT_QUERY_ACTION`) without importing the target component, keeping the dependency graph acyclic.

### Auto-generated Wails bindings

`frontend/wailsjs/go/` is generated by `wails dev` / `wails build` from exported `App` methods. Never edit these files by hand. The TypeScript types in `wailsjs/go/models.ts` are also auto-generated from Go model structs.
