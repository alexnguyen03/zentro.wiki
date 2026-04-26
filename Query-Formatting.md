# Query Formatting

## Formatting a Query

Press **Ctrl+Shift+F** (Windows/Linux) or **Cmd+Shift+F** (macOS) to format the SQL in the active editor.

You can also trigger formatting from the editor toolbar button (the icon with horizontal lines).

## What Gets Formatted

| Selection state | Scope of formatting |
|-----------------|-------------------|
| Text is selected | Only the selected SQL is reformatted |
| No selection | The entire contents of the editor are reformatted |

The formatted output replaces the current content in place. The operation is undoable with **Ctrl+Z**.

## Formatting Rules

The formatter is a built-in, dialect-aware engine. It applies the following transformations:

- SQL keywords are uppercased (`select` → `SELECT`, `from` → `FROM`, etc.).
- Each major clause starts on a new line (`SELECT`, `FROM`, `WHERE`, `GROUP BY`, `ORDER BY`, `HAVING`, `SET`, `VALUES`, `JOIN` family).
- Column lists are broken after each comma.
- Sub-selects inside parentheses are indented by one level.
- `AND` and `OR` predicates are placed on their own lines and indented.
- Multiple statements separated by `;` are separated by a blank line after the semicolon.
- String literals and quoted identifiers are preserved exactly as-is.
- Inline comments (`--`) and block comments (`/* */`) are preserved.

## Supported Dialects

The formatter accepts the dialect of the active connection:

| Connection driver | Dialect applied |
|------------------|----------------|
| PostgreSQL | `postgres` |
| MySQL | `mysql` |
| SQL Server | `sqlserver` |
| SQLite | `sqlite` |
| No connection | Generic (no driver-specific adjustments) |

The current version applies the same formatting algorithm across all dialects. Driver-specific syntax elements (e.g., `TOP N` for SQL Server, backtick identifiers for MySQL) are preserved but not specially rewritten.

## When Formatting Fails

If the editor is empty or the selected text is blank, the formatter returns an error and no change is made.
