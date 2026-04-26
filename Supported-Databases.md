# Supported Databases

Zentro currently supports 4 built-in drivers out of the box:

| Database | Driver key | Default port | Notes |
|---|---|---|---|
| PostgreSQL | `postgres` | `5432` | Best feature coverage in current release |
| MySQL | `mysql` | `3306` | Native column reorder support |
| SQL Server | `sqlserver` | `1433` | Supports schema browsing and DDL tooling; EXPLAIN not available yet |
| SQLite | `sqlite` | n/a (file path) | File-based database, with some DDL limitations |

All 4 drivers implement the same core capabilities in the app:

- Connection management
- Schema fetching
- SQL dialect paging support

## Driver-Specific Pages

- [PostgreSQL](PostgreSQL.md)
- [MySQL](MySQL.md)
- [SQL Server](SQL-Server.md)
- [SQLite](SQLite.md)

## Quick Feature Matrix

| Feature | PostgreSQL | MySQL | SQL Server | SQLite |
|---|---|---|---|---|
| Context search and schema explorer | Yes | Yes | Yes | Yes |
| Table DDL view | Yes | Yes | Yes | Yes |
| `EXPLAIN` from editor | Yes (`EXPLAIN`, `ANALYZE`) | Yes (`EXPLAIN`, `ANALYZE`) | Not supported in current sprint | Yes (`EXPLAIN QUERY PLAN` only) |
| Truncate table | Yes (+ `CASCADE`, `RESTART IDENTITY`) | Yes (basic only) | Yes (basic only) | Not supported |
| Drop with `CASCADE` in UI | Yes | No | No | No |
| Alter constraints (PK/FK/unique/check) in Table Info | Yes | Yes | Yes | Limited (no FK management via ALTER path) |

## Related

- [Connecting to a Database](Connecting-to-a-Database.md)
- [Managing Connection Profiles](Managing-Connection-Profiles.md)
- [Database Driver System](Database-Driver-System.md)
