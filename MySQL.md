# MySQL

Zentro supports MySQL through the built-in `mysql` driver with first-class query, schema, and table-editing workflows.

## Connection Profile

Use driver `mysql` with:

- Host, port (`3306` default), database, username, password
- Connect timeout (seconds)

In MySQL mode, database and schema are effectively treated as the same namespace in most UI flows.

## Supported Workflows

- Full schema explorer and context search
- Table Info with column and key management
- Query formatting and autocomplete
- Query explain:
  - `EXPLAIN FORMAT=JSON`
  - `EXPLAIN ANALYZE` (when Analyze is enabled)
- Truncate table (basic form)
- Index and constraint management

## MySQL-Specific Behavior

- Column reorder is supported natively and does not require full table recreation.
- Identifier quoting in generated SQL uses backticks: `` `name` ``.

## Limitations Compared to PostgreSQL

- `Drop (Cascade)` is not available.
- Truncate options like `CASCADE` and `RESTART IDENTITY` are not supported.

## Related

- [Supported Databases](Supported-Databases.md)
- [Object Operations](Object-Operations.md)
- [SQL Autocomplete](SQL-Autocomplete.md)
