# Building from Source

---

## Prerequisites

| Requirement | Minimum version | Install |
|---|---|---|
| Go | 1.21 | https://go.dev/dl/ |
| Node.js | 18 | https://nodejs.org/ |
| Wails CLI | v2.x latest | `go install github.com/wailsapp/wails/v2/cmd/wails@latest` |
| Git | any recent | https://git-scm.com/ |

Verify the Wails CLI is on your PATH:

```bash
wails version
```

### Platform-specific dependencies

**Linux only** — install WebKitGTK development libraries before building:

```bash
# Debian / Ubuntu
sudo apt install libgtk-3-dev libwebkit2gtk-4.0-dev

# Fedora
sudo dnf install gtk3-devel webkit2gtk4.0-devel
```

**Windows** — WebView2 Runtime is included with Windows 10/11. No extra setup needed.

**macOS** — Xcode command-line tools are sufficient:

```bash
xcode-select --install
```

---

## Clone & install

```bash
git clone https://github.com/alexnguyen03/zentro.git
cd zentro

# Install frontend dependencies
npm install
# (npm install in frontend/ is also run automatically by wails dev/build)
```

---

## Development mode

`wails dev` starts both the Go backend and the Vite dev server. Hot-module replacement is active for the frontend; the Go binary recompiles on file changes.

```bash
wails dev
```

The Vite dev server URL is auto-detected (`"frontend:dev:serverUrl": "auto"` in `wails.json`). You do not need to run `npm run dev` separately.

---

## Production build

```bash
# Build for the current platform (outputs to build/bin/)
wails build

# Cross-compile targets (run on the target OS or with a cross-compiler)
wails build -platform windows/amd64
wails build -platform darwin/amd64
wails build -platform darwin/arm64
wails build -platform linux/amd64
```

The output binary embeds the compiled frontend (`frontend/dist/`) via Go's `//go:embed` directive in `main.go`. No separate web server is needed at runtime.

### Build flags

Inject the version string at build time:

```bash
wails build -ldflags "-X 'zentro/internal/app.Version=v0.3.0'"
```

---

## Running tests

```bash
# All frontend tests (Vitest)
npm test
# or: npm run test

# Frontend tests with coverage
npm run coverage

# Backend tests
go test ./...

# Backend tests with race detector
go test -race ./...
```

---

## Guardrail checks (required before committing)

```bash
# Frontend guardrails — must pass before every FE commit
node scripts/check-fe-guardrails.mjs

# Backend guardrails — must pass before every BE commit
node scripts/check-be-guardrails.mjs

# TypeScript type check
npx tsc --noEmit -p frontend/tsconfig.json
```

---

## Windows convenience scripts

| Script | Purpose |
|---|---|
| `run.ps1` | Launch in dev mode via PowerShell |
| `build_zentro.ps1` | Production build with signing options |
| `scripts/bootstrap-local-postgres-envs.ps1` | Seed local PostgreSQL for integration testing |

---

## Troubleshooting

**`wails: command not found`** — Ensure `$(go env GOPATH)/bin` is on your `PATH`.

**WebView2 not found (Windows)** — Install the [WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/).

**Frontend hot-reload not working** — Make sure port 34115 (Wails default dev server) is not blocked by a firewall. Check `wails.json` `frontend:dev:serverUrl`.

**`go: updates to go.sum needed`** — Run `go mod tidy` then retry.
