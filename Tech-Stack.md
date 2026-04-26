# Tech Stack

Full table of every significant technology used in Zentro, the version in use as of this writing, and its role in the codebase.

---

## Runtime & build

| Technology | Version | Role |
|---|---|---|
| [Wails](https://wails.io/) | v2.11.0 | Desktop shell — wraps Go backend + WebView frontend into a native binary |
| Go | 1.21+ (module declares `go 1.25.7`) | Backend language, compilation target |
| Node.js | 18+ | Frontend toolchain (Vite, npm) |
| Vite | (via `frontend/package.json`) | Frontend dev server and production bundler |

---

## Backend (Go)

| Package | Version | Role |
|---|---|---|
| `github.com/wailsapp/wails/v2` | 2.11.0 | IPC bridge, window management, event bus |
| `github.com/jackc/pgx/v5` | 5.8.0 | PostgreSQL driver (`pgx` stdlib adapter) |
| `github.com/go-sql-driver/mysql` | 1.9.3 | MySQL driver |
| `github.com/microsoft/go-mssqldb` | 1.9.8 | SQL Server driver |
| `modernc.org/sqlite` | 1.46.1 | SQLite driver (pure Go, no CGo) |
| `github.com/go-git/go-git/v5` | 5.13.2 | Git integration for script tracking |
| `github.com/google/uuid` | 1.6.0 | UUID generation for project/tab IDs |
| `github.com/zalando/go-keyring` | 0.2.6 | Secure credential storage (OS keychain) |
| `github.com/shopspring/decimal` | 1.4.0 | Precise numeric type mapping |
| `log/slog` | stdlib | Structured logging throughout backend |

All Go dependencies are in `/go.mod` and `/go.sum`.

---

## Frontend (TypeScript / React)

| Package | Version | Role |
|---|---|---|
| React | 18 | UI framework |
| TypeScript | 5.x (strict mode) | Type-safe frontend language |
| [Zustand](https://github.com/pmndrs/zustand) | 4.x | Lightweight global state management (16+ stores) |
| [@monaco-editor/react](https://github.com/suren-atoyan/monaco-editor-react) | — | SQL editor component wrapping VS Code's Monaco engine |
| [Tailwind CSS](https://tailwindcss.com/) | 3.x | Utility-first CSS — all styling must use Tailwind classes |
| [shadcn/ui](https://ui.shadcn.com/) | (copy-pasted components) | Pre-built accessible component library |
| [Radix UI](https://www.radix-ui.com/) | various | Headless primitive components underlying shadcn/ui |
| [Vitest](https://vitest.dev/) | — | Unit/integration test runner (260 tests across 62 files) |

---

## Frontend tooling & guardrails

| Tool | Purpose |
|---|---|
| `scripts/check-fe-guardrails.mjs` | Enforces style rules: no inline `px` spacing, interactive elements require `focus-visible`, Tailwind-only styling |
| `scripts/check-be-guardrails.mjs` | Enforces backend code conventions |
| `scripts/check-feature-boundaries.mjs` | Prevents cross-feature imports that violate module boundaries |
| `scripts/fe-debt-dashboard.mjs` | Reports migration warning count and deadlines |
| `scripts/be-debt-dashboard.mjs` | Reports backend technical debt metrics |
| ESLint | Linting via `npm run lint` |
| `tsc --noEmit` | Type-check without producing output |

---

## Platform support

Wails targets all three major desktop platforms from the same codebase:

| Platform | WebView engine | Notes |
|---|---|---|
| Windows | WebView2 (Chromium-based) | `go-webview2` v1.0.22 |
| macOS | WKWebView | Frameless + `NSAppearanceNameDarkAqua` |
| Linux | WebKitGTK | Requires `libgtk-3-dev`, `libwebkit2gtk-4.0-dev` |

Build scripts: `build_zentro.ps1` (PowerShell, Windows-focused), `wails build`.
