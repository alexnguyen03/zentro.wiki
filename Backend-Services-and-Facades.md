# Backend Services and Facades

---

## Wails binding model

Wails exposes Go methods to the frontend by taking a pointer to a struct and reflecting over its exported methods. Zentro passes a single `*App` value:

```go
// main.go
app := zentroapp.NewApp()
wails.Run(&options.App{
    Bind: []interface{}{app},
    ...
})
```

Wails generates TypeScript wrappers for every exported method of `App` into `frontend/wailsjs/go/app/`. The frontend imports those wrappers and calls them like normal async functions.

**Generated binding example:**

```ts
// frontend/wailsjs/go/app/App.js  (auto-generated, do not edit)
export function ExecuteQuery(tabID, query) {
    return window['go']['app']['App']['ExecuteQuery'](tabID, query);
}
```

```ts
// frontend/src/services/queryService.ts
import { ExecuteQuery } from '../../wailsjs/go/app/App';
export async function executeQuery(tabId: string, query: string) {
    return ExecuteQuery(tabId, query);
}
```

---

## Facade pattern

The `App` struct contains all domain services as fields, and its methods are organized into **facade files** — one file per domain. Each facade method is a thin delegation call: it validates caller context (e.g., write safety), then calls the real service.

```
internal/app/
├── app.go                       ← App struct + lifecycle (Startup, Shutdown, OnBeforeClose)
├── app_connection_facade.go     ← Connect, Disconnect, SwitchDatabase, FetchTableColumns, …
├── app_query_tx_facade.go       ← ExecuteQuery, CancelQuery, ExplainQuery, BeginTransaction, …
├── app_project_facade.go        ← ListProjects, CreateProject, OpenProject, SaveProject, …
├── app_misc_facades.go          ← GetScripts, SaveScript, GetBookmarks, FormatSQL, Export*, …
├── app_git_tracking_facade.go   ← EnableGitTracking, DisableGitTracking, ListGitTimeline, …
└── app_source_control_facade.go ← CommitAllIfDirty, GetDiff, …
```

Example — a facade method:

```go
// app_query_tx_facade.go
func (a *App) ExecuteQuery(tabID, query string) {
    a.query.ExecuteQuery(tabID, query)
}

func (a *App) AlterTableColumn(schema, table string, old, updated models.ColumnDef) error {
    if err := a.ensureWritable("alter table column"); err != nil {  // write-safety check
        return err
    }
    return a.conn.AlterTableColumn(schema, table, old, updated)
}
```

---

## Service layer

Each service holds business logic and stateful resources. Services are constructed in `NewApp()` and receive their dependencies via constructor arguments (no global state, easily testable).

| Service | File | Responsibility |
|---|---|---|
| `QueryService` | `query_service.go` | Execute SQL statements, stream rows as events, cancel, explain, export |
| `ConnectionService` | `connection_service.go` | Open / close connections, switch databases, fetch schema |
| `TransactionService` | `transaction_service.go` | BEGIN / COMMIT / ROLLBACK, provide executor to query service |
| `SchemaService` | `schema_service.go` | Coordinate schema fetch; delegates to driver `SchemaFetcher` |
| `ProjectService` | `project_service.go` | Project CRUD using filesystem JSON storage |
| `ScriptService` | `script_service.go` | Saved scripts — filesystem-backed per `(projectID, connectionName)` |
| `BookmarkService` | `bookmark_service.go` | Line bookmarks persisted as JSON |
| `HistoryService` | `history_service.go` | In-memory query history ring buffer |
| `TemplateService` | `template_service.go` | SQL snippet templates |
| `QueryFormatterService` | `query_formatter.go` | SQL pretty-print |
| `QueryCompareService` | `query_compare.go` | Diff two SQL result sets |
| `GitTrackingService` | `git_tracking_service.go` | Auto-commit scripts/bookmarks on save |
| `SourceControlService` | `source_control_service.go` | Manual git operations (commit, diff) |
| `UpdateService` | `update_service.go` | Poll GitHub releases API |

---

## Write-safety enforcement

`app_query_policy.go` provides `ensureWritable`. All mutating facade methods call it before delegating:

```go
func (a *App) ensureWritable(op string) error {
    // Blocks writes when viewMode is enabled in preferences
    if a.prefs.ViewMode {
        return fmt.Errorf("%s: view mode is active — writes are disabled", op)
    }
    return nil
}
```

---

## EventEmitter

The `EventEmitter` interface (`event_emitter.go`) abstracts `runtime.EventsEmit` so services can emit events during testing without a real Wails context. The production implementation wraps `runtime.EventsEmit`:

```go
type EventEmitter interface {
    Emit(ctx context.Context, eventName string, payload any)
}
```

Services receive an `EventEmitter` at construction time. Tests inject a mock that records emitted events.

---

## Query streaming architecture

`QueryService.ExecuteQuery` is the hottest path in the application. It runs in a goroutine, never blocking the Go main thread:

```
ExecuteQuery(tabID, query)
  └─ goroutine:
       parseStatements(query)               // split on ";"
       for each statement:
           emitStarted(tabID, statement)    // → "query:started" event
           if SELECT:
               streamSelect(ctx, executor, statement, offset=0)
                   driver.InjectPageClause(query, limit+1, 0)
                   rows := executor.QueryContext(ctx, normalized)
                   for each chunk of rows:
                       emitChunk(tabID, cols, rows)  // → "query:chunk" events
                   emitDone(tabID, ...)               // → "query:done" event
           else:
               executor.ExecContext(ctx, statement.Text)
               emitDone(tabID, affected, ...)
```

`CancelQuery(tabID)` calls the stored `context.CancelFunc` for that tab's goroutine.

---

## Driver interface

See [`Database-Driver-System.md`](Database-Driver-System.md) for the full driver interface and how to add a new driver.
