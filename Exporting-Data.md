# Exporting Data

Zentro can export query results or full table data to CSV, JSON, or SQL INSERT statements.

## Opening the Export Dialog

**From the result toolbar:**

1. Run a query or open a table (Data tab).
2. Click the **Export** button (download icon) in the result toolbar.
3. The export configuration dialog appears.

**From the sidebar context menu:**

1. Right-click a table in the Schema Explorer.
2. Choose **Import/Export Data... → Export...**
3. The table's Data tab opens and the export dialog launches automatically.

## Export Dialog Options

### Format

| Format | Description |
|--------|-------------|
| CSV | Comma-separated values, UTF-8 encoded, column headers on the first row |
| JSON | JSON array of objects, one object per row |
| SQL INSERT | A series of `INSERT INTO table (cols) VALUES (...)` statements |

### Scope

| Scope | Description |
|-------|-------------|
| In View | Exports only the rows currently loaded in the result grid (respects the fetch limit) |
| All (no paging) | Streams all rows from the database, ignoring the fetch limit — suitable for full backups |

> **Large exports:** The "All" scope fetches data in chunks server-side. A progress indicator shows the percentage complete. You can cancel a running export.

### Column Selection

A column picker lists all columns in the result. Check or uncheck columns to include or exclude them from the export. By default all columns are selected.

### Table Name (SQL INSERT only)

For the SQL INSERT format, enter the target table name that will appear in the generated `INSERT INTO` statements. Defaults to the source table name.

## Running the Export

Click **Export** to open a system save-file dialog. Choose a destination and file name. The export runs in the background — a progress toast appears while it runs and a success toast shows the file path when complete.

## Export from the Data Tab (Table Info)

The Data tab inside Table Info uses the same export flow. Click the export icon in the Data tab toolbar, or trigger it via the sidebar context menu as described above.

## Canceling an Export

While an export is running, a cancel button appears in the export progress indicator. Click it to stop the export. Partially written files may be left on disk.
