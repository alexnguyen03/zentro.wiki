# SQL Autocomplete

Zentro provides context-aware SQL autocomplete powered by Monaco's completion API and a live schema cache fetched from the connected database.

## Triggering Autocomplete

| Method | Description |
|--------|-------------|
| Just type | Suggestions appear automatically after a short delay |
| **Ctrl+Space** | Force-open the suggestion list at the current cursor position |

## What Gets Suggested

### SQL Keywords

Standard SQL keywords (`SELECT`, `FROM`, `WHERE`, `JOIN`, `GROUP BY`, `ORDER BY`, `HAVING`, `LIMIT`, `OFFSET`, `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `ALTER`, `DROP`, etc.) are always available regardless of connection state.

### Table Names

When the schema cache is loaded, table names from all visible schemas appear as completions. The suggestion includes the table name and, where applicable, the schema prefix.

### Column Names (Schema-Aware)

Once you have referenced a table name in your query, column suggestions narrow to only the columns that belong to that table. For example:

```sql
SELECT u.| -- completions show columns of the "users" table
FROM users u
```

### JOIN Suggestions

When you type `JOIN`, Zentro suggests related tables based on foreign key relationships detected in the schema.

### Function Names

Built-in database functions (aggregates, string functions, date functions, etc.) are suggested based on the active driver dialect.

### Aliases

Tables aliased in the current query are tracked, and their alias is used as a prefix for column suggestions.

## Schema Cache

The schema cache is populated automatically when you connect. If the schema changes (e.g., you ran a `CREATE TABLE` or `ALTER TABLE`), refresh the cache:

- Click the **Refresh** icon at the top of the Left Sidebar schema tree, or
- Use the context menu on a schema node → **Refresh**.

## Context Search (Cmd/Ctrl+K)

The **Context Search** dialog (Cmd+K on macOS, Ctrl+K on Windows/Linux) is a separate fast-search for navigating the schema without leaving the editor:

- Type to filter tables, views, and columns by name.
- Press **Enter** or click an item to jump to its Table Info tab.
- Type `#` as the first character to switch to **Script Search** — this searches your saved SQL scripts by name instead of schema objects.

The Context Search dialog is not the same as autocomplete; it is a modal navigator.
