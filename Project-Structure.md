# Project Structure

```
zentro/
├── main.go                      # Entry point: registers drivers, constructs App, runs Wails
├── wails.json                   # Wails project config (name, build commands, author)
├── go.mod / go.sum              # Go module definition and lock file
├── package.json                 # Root-level npm scripts (test, lint — delegates to frontend/)
│
├── cmd/                         # Standalone Go programs for local testing / debugging
│   ├── test_esc/                # Escape-sequence sandbox
│   ├── test_pg_conn/            # PostgreSQL connection smoke test
│   └── test_pref/               # Preferences load/save smoke test
│
├── internal/                    # All private Go packages (not importable externally)
│   ├── app/                     # Core application layer — see "Backend Services" wiki page
│   │   ├── app.go               # App struct definition and Wails lifecycle hooks
│   │   ├── app_connection_facade.go
│   │   ├── app_query_tx_facade.go
│   │   ├── app_project_facade.go
│   │   ├── app_misc_facades.go  # Script, bookmark, template, format, export facades
│   │   ├── app_git_tracking_facade.go
│   │   ├── app_source_control_facade.go
│   │   ├── connection_service.go
│   │   ├── query_service.go     # Streaming row execution, cancellation, explain
│   │   ├── query_execution.go   # streamSelect implementation
│   │   ├── query_events.go      # emitStarted / emitChunk / emitDone helpers
│   │   ├── query_export.go      # ExportAllRows for CSV / JSON / SQL insert
│   │   ├── query_explain.go     # EXPLAIN / EXPLAIN ANALYZE
│   │   ├── query_formatter.go   # SQL formatter service (FormatSQL)
│   │   ├── query_policy.go      # Write-safety policy enforcement
│   │   ├── query_scan.go        # Row scanning helpers
│   │   ├── transaction_service.go
│   │   ├── schema_service.go    # FetchDatabaseSchema coordinator
│   │   ├── schema_*.go          # DDL, constraints, FK, index, routine query files
│   │   ├── project_service.go   # Project CRUD and storage
│   │   ├── script_service.go    # Saved scripts (filesystem-backed)
│   │   ├── bookmark_service.go  # Line bookmarks
│   │   ├── history_service.go   # Query history ring buffer
│   │   ├── template_service.go  # SQL snippet templates
│   │   ├── git_tracking_service.go  # Automatic git commits on save
│   │   ├── source_control_service.go # Manual git operations
│   │   ├── update_service.go    # GitHub release checker
│   │   ├── event_emitter.go     # EventEmitter interface + Wails implementation
│   │   ├── event_payloads.go    # Typed event structs
│   │   └── helpers.go           # Internal utility functions
│   │
│   ├── driver/                  # Ports & Adapters — database driver extension points
│   │   ├── driver.go            # Connector, SchemaFetcher, QueryDialect interfaces
│   │   ├── driver_contract_test.go  # Interface-level compliance tests
│   │   ├── postgres/            # PostgreSQL adapter
│   │   ├── mysql/               # MySQL adapter
│   │   ├── mssql/               # SQL Server adapter
│   │   └── sqlite/              # SQLite adapter (pure Go, no CGo)
│   │
│   ├── db/                      # Low-level database execution helpers
│   │   ├── connector.go         # Open connection via driver registry
│   │   ├── executor.go          # sqlExecutor interface + implementations
│   │   ├── schema.go            # ExtractTableFromQuery, InjectPageClause
│   │   └── write_safety.go      # Detects destructive statement types
│   │
│   ├── core/                    # Driver registry (singleton)
│   │   ├── driver_catalog.go    # InjectPageClause / DefaultSchema dispatch
│   │   └── registry.go          # Register / Get / All
│   │
│   ├── models/                  # Shared Go data types (ConnectionProfile, Project, …)
│   ├── constant/                # App-wide string constants (event names, etc.)
│   ├── utils/                   # Logger, Preferences load/save, OS helpers
│   └── extensions/
│       ├── license/             # License validation service
│       └── plugin/              # Backend plugin registry (InMemoryRegistry)
│
├── frontend/
│   ├── wailsjs/                 # AUTO-GENERATED — do not edit
│   │   ├── go/                  # TypeScript wrappers for every exported App method
│   │   │   ├── app/             # Matches package names in internal/app/
│   │   │   └── models.ts        # Go struct → TypeScript interface mappings
│   │   └── runtime/             # Wails runtime helpers (EventsOn, EventsEmit, etc.)
│   │
│   ├── src/
│   │   ├── main.tsx             # React root mount
│   │   ├── App.tsx              # Top-level component: routing between project hub / editor
│   │   │
│   │   ├── components/          # Shared and layout UI components
│   │   │   ├── layout/          # Shell: Toolbar, Sidebar, StatusBar, OverlayDialog
│   │   │   ├── ui/              # shadcn/ui primitives (Button, Input, Select, …)
│   │   │   └── …               # Feature-specific dialogs
│   │   │
│   │   ├── features/            # Feature modules (each is self-contained)
│   │   │   ├── editor/          # Monaco editor wrapper, tab/group UI, autosave
│   │   │   ├── query/           # Query runtime types, result panel
│   │   │   ├── connection/      # Connection tree, profile forms
│   │   │   ├── project/         # Project hub, wizard
│   │   │   ├── shortcuts/       # Global keyboard shortcut dispatcher
│   │   │   ├── plugin/          # Plugin registry + command bridge
│   │   │   ├── app-runtime/     # App lifecycle hooks (startup, close guards)
│   │   │   └── telemetry/       # Optional usage analytics
│   │   │
│   │   ├── stores/              # Zustand stores
│   │   │   ├── editorStore.ts   # Tabs, groups, sessions (per-project)
│   │   │   ├── connectionStore.ts
│   │   │   ├── projectStore.ts
│   │   │   ├── resultStore.ts
│   │   │   ├── schemaStore.ts
│   │   │   ├── scriptStore.ts
│   │   │   ├── bookmarkStore.ts
│   │   │   ├── settingsStore.ts
│   │   │   ├── shortcutStore.ts
│   │   │   ├── layoutStore.ts
│   │   │   ├── templateStore.ts
│   │   │   ├── environmentStore.ts
│   │   │   ├── statusStore.ts
│   │   │   ├── rowDetailStore.ts
│   │   │   ├── zoomStore.ts
│   │   │   ├── sidebarUiStore.ts
│   │   │   ├── connectionTreeUiStore.ts
│   │   │   └── editor/          # editorStore slice files (tabSlice, groupSlice, …)
│   │   │
│   │   ├── services/            # Wails API call wrappers (thin TypeScript layer)
│   │   │   ├── queryService.ts
│   │   │   ├── connectionService.ts
│   │   │   ├── schemaService.ts
│   │   │   ├── projectService.ts
│   │   │   ├── scriptService.ts
│   │   │   ├── bookmarkService.ts
│   │   │   ├── settingsService.ts
│   │   │   ├── historyService.ts
│   │   │   ├── templateService.ts
│   │   │   ├── gitTrackingService.ts
│   │   │   ├── sourceControlService.ts
│   │   │   └── clipboardService.ts
│   │   │
│   │   ├── lib/                 # Pure utilities, no React
│   │   │   ├── commandBus.ts    # emitCommand / onCommand (DOM CustomEvent bus)
│   │   │   ├── constants.ts     # DOM_EVENT, TAB_TYPE, DRIVER, STORAGE_KEY, …
│   │   │   ├── events.ts        # Typed Wails event listeners
│   │   │   ├── commands.ts      # Command IDs for shortcut registry
│   │   │   ├── shortcutRegistry.ts / shortcutRules.ts
│   │   │   ├── queryBuilder.ts / orderByBuilder.ts
│   │   │   ├── sqlAliases.ts    # SQL alias extraction helpers
│   │   │   ├── dbTypes.ts       # DB type mappings
│   │   │   ├── dataEditing.ts   # In-grid row edit helpers
│   │   │   ├── profilePackage.ts # Connection package import/export
│   │   │   └── monaco/          # SQL completion engine (see SQL-Completion-Engine wiki)
│   │   │
│   │   ├── types/               # TypeScript interface definitions
│   │   ├── hooks/               # Shared React hooks
│   │   ├── shared/              # Shared constants/utilities used across features
│   │   ├── platform/            # OS-specific helpers (window controls, title bar)
│   │   ├── styles/              # Global CSS, Tailwind base
│   │   └── test/                # Test utilities and fixtures
│   │
│   └── vite.config.ts           # Vite build configuration
│
├── scripts/                     # Developer tooling (Node.js)
│   ├── check-fe-guardrails.mjs  # FE style rule checker — run before every FE commit
│   ├── check-fe-guardrails-lib.mjs  # Shared analysis library
│   ├── check-be-guardrails.mjs  # BE style rule checker
│   ├── check-feature-boundaries.mjs # Cross-feature import checker
│   ├── fe-debt-dashboard.mjs    # FE technical debt reporter
│   ├── be-debt-dashboard.mjs    # BE technical debt reporter
│   └── sql/                     # SQL fixtures used in tests
│
├── assets/                      # App icons and embedded static files
├── build/                       # Wails build output (gitignored binaries)
└── docs/wiki/                   # Developer documentation (this file lives here)
```

---

## Key rules for the directory layout

- **`frontend/wailsjs/`** is entirely auto-generated. Running `wails dev` or `wails build` regenerates it from the exported methods of `App`. Do not edit any file under this directory.
- **`internal/`** is private Go — nothing outside the module can import it. This enforces encapsulation at the language level.
- **`features/`** modules should not import from each other's internal files. Cross-feature communication uses stores or the command bus. The `check-feature-boundaries.mjs` script enforces this.
- **`stores/`** files should not import from `services/` — stores call services through action functions. Services call the Wails-generated bindings in `wailsjs/`.
