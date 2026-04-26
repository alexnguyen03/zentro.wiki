# PostgreSQL

PostgreSQL is the most complete driver path in Zentro v1 and is the recommended default for teams that need full DDL workflows.

## Connection Profile

Use driver `postgres` with:

- Host, port (`5432` default), database, username, password
- `SSL mode`: `disable` or `require`
- Connect timeout (seconds)

Default schema in editor features is `public`.

## Supported Workflows

- Full schema explorer and context search
- Table Info: columns, keys, constraints, DDL, ERD
- Object operations: create/drop/truncate
- `Drop (Cascade)` in object menu
- `Truncate Cascade` and `Truncate Restart Identity`
- Query formatting and autocomplete
- Query explain:
  - `EXPLAIN (FORMAT JSON)`
  - `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` when Analyze is enabled

## Notes

- Stored procedure snapshot support in Git tracking is currently implemented for PostgreSQL only.
- If a query already has `LIMIT/OFFSET`, Zentro does not inject another paging clause.

## Related

- [Supported Databases](Supported-Databases.md)
- [Object Operations](Object-Operations.md)
- [Table Info Panel](Table-Info-Panel.md)
