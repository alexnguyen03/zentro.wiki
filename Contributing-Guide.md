# Contributing Guide

Thank you for contributing to Zentro. This guide covers everything from first setup through submitting a pull request.

---

## Prerequisites

| Tool | Version |
|---|---|
| Go | 1.21+ |
| Node.js | 18+ |
| Wails CLI | v2.x latest — `go install github.com/wailsapp/wails/v2/cmd/wails@latest` |
| Git | any recent |

---

## Fork, clone, and set up

```bash
# Fork on GitHub, then:
git clone https://github.com/<your-username>/zentro.git
cd zentro

# Install frontend dependencies
npm install

# Verify everything builds
wails build
```

---

## Branch naming

| Prefix | Use for |
|---|---|
| `feat/` | New features |
| `fix/` | Bug fixes |
| `chore/` | Tooling, config, dependency updates |
| `refactor/` | Code restructuring without behaviour change |
| `docs/` | Documentation only |
| `test/` | Adding or fixing tests |

Examples: `feat/query-history-search`, `fix/schema-ttl-race`, `chore/update-wails-v2.12`

Branch from and target `main` unless told otherwise.

---

## Development workflow

```bash
# Start dev mode (hot-reload for both Go and React)
wails dev

# Run frontend tests
npm test

# Run backend tests
go test ./...

# TypeScript type check
npx tsc --noEmit -p frontend/tsconfig.json
```

---

## Required checks before every commit

These **must pass** before you push. CI runs the same checks.

```bash
# Frontend style guardrails
node scripts/check-fe-guardrails.mjs

# Backend guardrails
node scripts/check-be-guardrails.mjs

# Feature boundary checks
node scripts/check-feature-boundaries.mjs

# Frontend tests
npm test

# TypeScript
npx tsc --noEmit -p frontend/tsconfig.json

# Go vet
go vet ./...
```

---

## Code style — TypeScript / React

- **TypeScript strict mode** is on. No `any` without a `// eslint-disable` comment and a justification.
- **Tailwind CSS only** for all styling. Do not use inline `px` values (`style={{ padding: '8px' }}`). Use Tailwind classes (`p-2`). The `check-fe-guardrails.mjs` script will fail on violations.
- **Functional components only.** No class components.
- **Zustand slice pattern** for stores with multiple logical groupings. Flat stores for simple state.
- **No cross-feature imports.** `features/editor/` must not import from `features/query/` internals. Use stores and the command bus instead. `check-feature-boundaries.mjs` enforces this.
- **Services are the only callers of Wails bindings.** Components and stores call service functions — not `wailsjs/go/` directly.
- **Interactive elements must have `focus-visible` styles.** The guardrail script checks for this in scoped files.

---

## Code style — Go

- Run `go fmt ./...` before committing. CI will reject unformatted files.
- Run `go vet ./...` — no warnings allowed.
- All exported functions and types must have a doc comment.
- Keep functions small and focused. If a file grows beyond ~300 lines, split it.
- Errors must be wrapped with context: `fmt.Errorf("connection service: open: %w", err)`.
- Never use `panic` outside of `main()` or `init()`.
- Services are dependency-injected — do not access global state from service methods.

---

## Commit message convention

Format: `<type>(<optional scope>): <short description>`

```
feat(editor): add multi-cursor SQL formatting
fix(schema): clear column cache on database switch
chore(deps): bump pgx to v5.8.0
refactor(query): extract streamSelect into own file
test(history): add ring-buffer overflow test
docs(wiki): add SQL completion engine page
```

Types: `feat`, `fix`, `chore`, `refactor`, `test`, `docs`, `perf`, `style`

- Subject line: max 72 characters, imperative mood, no trailing period.
- Body (optional): explain *why*, not *what*.
- No `Co-Authored-By: Claude` trailers.

---

## Adding a feature — recommended pattern

Follow the **store → service → component** pattern:

1. **Define the Wails method (Go):**
   - Add the service logic in `internal/app/<domain>_service.go`.
   - Expose it via the appropriate facade in `internal/app/app_<domain>_facade.go`.
   - Regenerate bindings: `wails dev` will do this automatically.

2. **Add the frontend service wrapper:**
   - Create or update `frontend/src/services/<domain>Service.ts`.
   - Import the auto-generated binding from `../../wailsjs/go/app/App`.

3. **Update the store:**
   - Add state and action to the relevant Zustand store in `frontend/src/stores/`.
   - If the store has slices, add the new slice function in `frontend/src/stores/editor/` (or equivalent).

4. **Build the component:**
   - Add/update a component in `frontend/src/components/` or `features/<domain>/`.
   - The component calls store actions — not the service directly (unless a one-off async call that does not need to be in global state).
   - Use Tailwind for all styling.

5. **Wire commands if needed:**
   - Add a `DOM_EVENT` constant if the feature needs keyboard-triggerable actions.
   - Add a `CommandId` to `shortcutRegistry.ts` and a default binding.

6. **Write tests:**
   - Backend: `internal/app/<domain>_service_test.go`
   - Frontend store: `frontend/src/stores/<domain>Store.test.ts`
   - Frontend service: `frontend/src/services/<domain>Service.test.ts`

---

## Pull request checklist

Before opening a PR, confirm:

- [ ] `node scripts/check-fe-guardrails.mjs` passes
- [ ] `node scripts/check-be-guardrails.mjs` passes
- [ ] `npm test` passes (all 260+ tests green)
- [ ] `npx tsc --noEmit -p frontend/tsconfig.json` passes
- [ ] `go test ./...` passes
- [ ] `go vet ./...` passes
- [ ] No `any` types introduced without justification
- [ ] No inline `px` values in new TSX files
- [ ] Auto-generated files in `frontend/wailsjs/` are committed if Go bindings changed

**PR description should include:**
- What the change does and why
- Steps to test manually
- Screenshots for UI changes

---

## Issue reporting

Use GitHub Issues with the provided templates:

- **Bug report** — steps to reproduce, OS, Zentro version, screenshots
- **Feature request** — the problem being solved, proposed solution

For security vulnerabilities: do **not** open a public issue. Email the maintainer directly.

---

## Project conventions cheat sheet

| Convention | Detail |
|---|---|
| Wails bindings location | `frontend/wailsjs/go/` — auto-generated, never hand-edit |
| Store access in callbacks | `useXStore.getState()` — not `useXStore()` hook |
| Store access in components | `useXStore(s => s.field)` — selector, not full state |
| Cross-component messaging | `emitCommand` / `onCommand` (commandBus) |
| Go error wrapping | `fmt.Errorf("context: %w", err)` |
| Driver registration | `core.Register(driver.New())` in `main.go` |
| Feature boundary | No `features/A` importing `features/B` internals |
