# SQL Server

Zentro supports Microsoft SQL Server via the `sqlserver` driver for connection management, schema navigation, and most DDL operations.

## Connection Profile

Use driver `sqlserver` with:

- Host, port (`1433` default), database, username, password
- Connect timeout (seconds)
- `Trust server cert` toggle (adds `TrustServerCertificate=true`)

Default schema in SQL Server mode is `dbo`.

## Supported Workflows

- Full schema explorer and context search
- Table Info for columns, keys, constraints, DDL, and ERD
- Create/drop/truncate operations (basic truncate)
- Query formatting and autocomplete
- Git-backed script tracking (same as other drivers)

## Important Limitation

- Editor `EXPLAIN` is not supported for SQL Server in the current sprint. The app returns an explicit unsupported message for this action.

## SQL Server-Specific Behavior

- Paging injection uses `OFFSET ... FETCH NEXT ...` and auto-adds `ORDER BY 1` when the query has no `ORDER BY`.

## Related

- [Supported Databases](Supported-Databases.md)
- [Writing and Running Queries](Writing-and-Running-Queries.md)
- [Object Operations](Object-Operations.md)
