# Writing and Running Queries

## The Editor

Each query tab contains a Monaco editor (the same engine as VS Code). SQL is syntax-highlighted and fully editable. Tabs are independent — each tab maintains its own query text, result, cursor position, and bookmark set.

## Running a Query

| Action | Shortcut |
|--------|----------|
| Run query | **Ctrl+Enter** (Windows/Linux) / **Cmd+Enter** (macOS) |
| Run explain | **F9** |
| Cancel running query | **Escape** (or the Stop button in the editor toolbar) |

### What Gets Executed

The behavior depends on what is selected in the editor:

| Selection state | What runs |
|-----------------|-----------|
| Text is selected | Only the selected text is sent to the database |
| No selection, cursor inside a SQL block | The entire block the cursor is in runs (blocks are separated by blank lines or `;`) |
| No selection, cursor on empty line | Nothing runs |

This means you can write multiple queries in one tab separated by blank lines and run each individually by placing the cursor inside it and pressing Ctrl+Enter.

## Cancelling a Query

Press **Escape** or click the **Stop** button in the editor toolbar while a query is running. The backend cancels the query context immediately. The result panel will show a "query cancelled" message.

## EXPLAIN / Query Plan

Press **F9** to run an `EXPLAIN` on the current query. Support by driver:

| Driver | Plan format |
|--------|-------------|
| PostgreSQL | `EXPLAIN (FORMAT JSON)` / `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` |
| MySQL | `EXPLAIN FORMAT=JSON` / `EXPLAIN ANALYZE` |
| SQLite | `EXPLAIN QUERY PLAN` |
| SQL Server | Not supported in the current version |

## Result Display

After a `SELECT` query completes, the Result Panel shows:

- Column headers with sort arrows.
- Data rows in a scrollable grid. Cells containing long text show a truncated preview; click to see the full value.
- Row count and query duration in the toolbar above the grid.
- A **Load more** button when results are paginated (the server returned more rows than the current limit).

For non-SELECT statements (`INSERT`, `UPDATE`, `DELETE`, etc.), the result panel shows the number of affected rows.

## Transaction Awareness

You can run queries inside a manual transaction using the transaction controls in the editor toolbar:

1. Click **Begin** to open a transaction.
2. Run one or more queries. The Status Bar shows `TX: active`.
3. Click **Commit** or **Rollback** to finalize.

If you close the tab or disconnect while a transaction is active, Zentro automatically rolls it back.

When **View Mode** is enabled, all write statements are blocked and `BeginTransaction` is also prevented.

## Write Safety in Strict Environments

For **Staging** and **Production** environments, Zentro applies additional write-safety checks:

- `UPDATE` without a `WHERE` clause is blocked.
- `DELETE` without a `WHERE` clause is blocked.

If a blocked statement is submitted, an error is returned before the query reaches the database.

## Query History

Every executed query is recorded automatically. Access the history panel from the **History** entry in the sidebar or via the editor toolbar. The last 500 entries are retained per project. Each entry shows the query text, profile name, database, duration, row count, and execution timestamp.
