# Object Operations

Zentro supports creating, dropping, and truncating database objects directly from the UI.

## Create Table

### From the Sidebar

1. In the Schema Explorer, hover over a **schema row** inside the Tables category.
2. Click the **+** (plus) icon that appears on hover.
3. A new-table draft tab opens in the editor.

### From the Draft Tab

The Columns tab opens in create mode:

1. The table name field at the top of the breadcrumb is editable — type the name of the new table.
2. An initial `id` column (type `SERIAL` / `INTEGER` depending on the database driver) is pre-added.
3. Click **Add Column** (+) to add more columns.
4. Configure each column: name, data type, nullable, default value, primary-key flag.
5. Click **Create Table** (or press **Ctrl+S**) to execute the `CREATE TABLE` statement.

If the table is created successfully, the tab updates to show the existing-table view and the Schema Explorer refreshes automatically.

> **Tip:** The draft validates that at least one column with a non-empty name is defined before sending the request.

## Drop Table or View

1. Right-click the table or view in the Schema Explorer sidebar.
2. Choose **Drop** from the context menu.
3. A confirmation dialog appears — review the object name and click **Drop** to confirm.

### Drop with Cascade (PostgreSQL only)

Choose **Drop (Cascade)** to include `CASCADE` in the statement. This is useful when other objects depend on the table (e.g., views, foreign keys). The confirmation dialog clearly states that CASCADE will be applied.

## Truncate Table

Truncate removes **all rows** from a table without dropping its structure.

1. Right-click a table in the sidebar (Tables category).
2. Expand the **Truncate** submenu.
3. Choose an option:

| Option | Statement generated |
|--------|---------------------|
| Truncate | `TRUNCATE TABLE schema.table` |
| Truncate Cascade | `TRUNCATE TABLE schema.table CASCADE` (PostgreSQL) |
| Truncate Restart Identity | `TRUNCATE TABLE schema.table RESTART IDENTITY` (PostgreSQL) |

4. A confirmation dialog appears — click **Truncate** to confirm.

> **Warning:** Truncate cannot be undone outside of an explicit transaction. On production environments the write-safety guard will prompt for an additional confirmation.

## Refresh Schema

After any DDL operation (Create, Drop, Truncate) the schema refreshes automatically. To refresh manually:

- Right-click any object and choose **Refresh...**
- Press **F5** with the sidebar focused.

## Shortcut Reference

| Shortcut | Action |
|----------|--------|
| Alt+Shift+D | Drop selected object (sidebar context-menu shortcut) |
| F5 | Refresh schema |
| Ctrl+S | Create / Save table (in Table Info Columns tab) |
