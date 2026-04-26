# SQLite

Zentro supports SQLite through the built-in `sqlite` driver, using a local database file path instead of host/port credentials.

## Connection Profile

Use driver `sqlite` with:

- Database path (stored in the profile database field)
- Username/password are not required for most local SQLite files

Default schema shown by Zentro is `main`.

## Supported Workflows

- Schema explorer, context search, and table browsing
- Table DDL view (from `sqlite_master`)
- Query formatting and autocomplete
- Query explain: `EXPLAIN QUERY PLAN ...`
- Basic table column add/drop support (subject to SQLite version/runtime support)

## Important Limitations

- `TRUNCATE TABLE` is not supported (SQLite limitation).
- `EXPLAIN ANALYZE` action is not supported in the current implementation.
- Full foreign key management (create/update/drop via ALTER path) is not supported.
- Altering an existing column definition or reordering columns is not supported directly and generally requires table recreation.
- Adding a new `PRIMARY KEY` column via ALTER is not supported.

## Related

- [Supported Databases](Supported-Databases.md)
- [Table Info Panel](Table-Info-Panel.md)
- [Object Operations](Object-Operations.md)
