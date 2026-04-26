# Database Driver System

Zentro uses a **Ports & Adapters** (Hexagonal Architecture) approach for database drivers. The port is defined in `internal/driver/driver.go`; each database has an adapter in its own sub-package.

---

## Driver interfaces

```go
// internal/driver/driver.go

// Connector — open connections and translate errors
type Connector interface {
    Name() string
    Open(p *models.ConnectionProfile) (*sql.DB, error)
    FriendlyError(err error) error
}

// SchemaFetcher — read database structure
type SchemaFetcher interface {
    FetchDatabases(ctx, db, currentDB, showAllSchemas, logger) ([]*models.DatabaseInfo, error)
    FetchSchema(ctx, db, showAllSchemas, logger) ([]*models.SchemaNode, error)
    FetchTablePrimaryKeys(ctx, db, schema, table) ([]string, error)
    FetchTableColumns(ctx, db, schema, table) ([]*models.ColumnDef, error)
    AlterTableColumn(ctx, db, schema, table, old, updated) error
    AddTableColumn(ctx, db, schema, table, col) error
    DropTableColumn(ctx, db, schema, table, column) error
    FetchTableRelationships(ctx, db, schema, table) ([]models.TableRelationship, error)
    ReorderTableColumns(ctx, db, schema, table, newOrder) error
}

// QueryDialect — SQL dialect differences
type QueryDialect interface {
    InjectPageClause(query string, limit, offset int) string
    DefaultSchema() string
}

// DatabaseDriver — full extension point
type DatabaseDriver interface {
    Connector
    SchemaFetcher
    QueryDialect
}
```

Services that only need connection accept `Connector`. Services that only need schema accept `SchemaFetcher`. This keeps dependencies narrow (Interface Segregation Principle).

---

## Driver registry

`internal/core/registry.go` is a thread-safe global map of `name → DatabaseDriver`. Drivers are registered once in `main.go` at startup:

```go
// main.go
core.Register(pgdriver.New())    // "postgres"
core.Register(msdriver.New())    // "sqlserver"
core.Register(mydriver.New())    // "mysql"
core.Register(sqdriver.New())    // "sqlite"
```

Retrieval:

```go
d, ok := core.Get("postgres")
if !ok {
    return fmt.Errorf("no driver registered for 'postgres'")
}
```

---

## Existing drivers

| Driver name | Package | Library |
|---|---|---|
| `postgres` | `internal/driver/postgres/` | `github.com/jackc/pgx/v5/stdlib` |
| `sqlserver` | `internal/driver/mssql/` | `github.com/microsoft/go-mssqldb` |
| `mysql` | `internal/driver/mysql/` | `github.com/go-sql-driver/mysql` |
| `sqlite` | `internal/driver/sqlite/` | `modernc.org/sqlite` (pure Go, no CGo) |

---

## How to add a new driver

### 1. Create the adapter package

```
internal/driver/mydb/
├── mydb.go           # MyDBDriver struct — implements DatabaseDriver
└── mydb_catalog.go   # (optional) helper queries for schema fetching
```

### 2. Implement the interface

```go
package mydb

import (
    "context"
    "database/sql"
    "log/slog"
    "zentro/internal/models"
)

type MyDBDriver struct{}

func New() *MyDBDriver { return &MyDBDriver{} }

// Connector
func (d *MyDBDriver) Name() string { return "mydb" }

func (d *MyDBDriver) Open(p *models.ConnectionProfile) (*sql.DB, error) {
    dsn := buildDSN(p)
    db, err := sql.Open("mydb-driver", dsn)
    if err != nil {
        return nil, err
    }
    db.SetMaxOpenConns(2)
    db.SetMaxIdleConns(1)
    return db, nil
}

func (d *MyDBDriver) FriendlyError(err error) error {
    // Map raw errors to human-readable messages
    return err
}

// QueryDialect
func (d *MyDBDriver) InjectPageClause(query string, limit, offset int) string {
    return fmt.Sprintf("%s LIMIT %d OFFSET %d", query, limit, offset)
}

func (d *MyDBDriver) DefaultSchema() string { return "public" }

// SchemaFetcher — implement all methods ...
func (d *MyDBDriver) FetchDatabases(ctx context.Context, db *sql.DB, currentDB string, showAllSchemas bool, logger *slog.Logger) ([]*models.DatabaseInfo, error) {
    // run driver-specific SQL
}
// ... (FetchSchema, FetchTableColumns, etc.)
```

### 3. Register the driver in main.go

```go
import mydbdriver "zentro/internal/driver/mydb"

// in main():
core.Register(mydbdriver.New())
```

### 4. Import the sql driver side-effect

If the database uses a `database/sql`-compatible library, add a blank import:

```go
import _ "github.com/my/mydb-driver"
```

### 5. Add the driver constant to the frontend

```ts
// frontend/src/lib/constants.ts
export const DRIVER = {
    POSTGRES:   'postgres',
    SQLSERVER:  'sqlserver',
    MYSQL:      'mysql',
    SQLITE:     'sqlite',
    MYDB:       'mydb',   // add here
} as const;
```

### 6. Add quoting style to the SQL completion engine

```ts
// frontend/src/lib/monaco/sqlDriverFacade.ts
// Register identifier quoting for the new driver
registerSqlDriverFacade('mydb', {
    quoteIdentifier: (id) => `"${id}"`,
    defaultSchema: 'public',
});
```

---

## `ConnectionProfile` fields used by drivers

```go
// internal/models/connection.go (excerpt)
type ConnectionProfile struct {
    Name           string
    Driver         string   // "postgres" | "sqlserver" | "mysql" | "sqlite"
    Host           string
    Port           int
    DBName         string
    Username       string
    Password       string
    SSLMode        string   // postgres only
    ConnectTimeout int      // seconds
    // ...
}
```

---

## Per-driver feature matrix

| Feature | postgres | sqlserver | mysql | sqlite |
|---|---|---|---|---|
| Multiple databases | yes | yes | yes | no (file-per-db) |
| Schemas | yes | yes | no (db = schema) | no |
| Stored procedures | yes | yes | yes | no |
| Materialized views | yes | no | no | no |
| Window functions | yes | yes | yes (8.0+) | yes (3.25+) |
| `EXPLAIN ANALYZE` | yes | `SET STATISTICS` | yes | yes (`EXPLAIN QUERY PLAN`) |
| Column reorder | DDL recreate | DDL recreate | native (MySQL 8+) | DDL recreate |

---

## Contract tests

`internal/driver/driver_contract_test.go` contains an interface compliance test that every registered driver must pass. Run with:

```bash
go test ./internal/driver/...
```
