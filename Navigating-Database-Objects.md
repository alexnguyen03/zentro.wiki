# Navigating Database Objects

The **Schema Explorer** (left sidebar) is your main tool for browsing everything that lives inside a connected database. It stays synchronized with the active editor tab — when you open a table, the sidebar highlights it automatically.

## Sidebar Layout

| Area | Description |
|------|-------------|
| Filter bar (top) | Type to narrow visible objects by name |
| Fuzzy toggle | The spell-check icon next to the filter toggles fuzzy matching |
| Schema selector | Scope the view to a single schema or show All schemas |
| Category tabs | Switch between object types (Tables, Views, etc.) |
| Expand/Collapse chevron | Shows or hides secondary categories |

## Object Categories

Primary categories are always visible:

- **Tables** — regular and foreign tables
- **Views** — standard and materialized views

Click the down-chevron to reveal secondary categories:

- Functions / Stored Procedures
- Indexes
- Sequences
- Data Types
- Aggregate Functions

Each category button shows a count badge of total objects in that category.

## Browsing Objects

1. Click a **category** button (e.g., Tables) to switch the object list.
2. Click a **schema row** to expand or collapse the list of objects in that schema.
3. Click an **object name** to open its Table Info panel in the editor.
4. The sidebar highlights the object that matches the currently active editor tab.

## Filtering

- Type in the **Filter objects...** box to narrow the list in real time.
- Press **Ctrl+F** while the sidebar has focus to jump straight to the filter input.
- Press **Escape** to clear the filter.
- The fuzzy match button (spell-check icon) enables approximate matching when enabled.

## Right-Click Context Menu

Right-click any table or view row to open the context menu:

| Action | Effect |
|--------|--------|
| Drop | Drops the table or view (confirmation dialog shown) |
| Drop (Cascade) | Drops with `CASCADE` (PostgreSQL only) |
| Truncate | Removes all rows (non-SQLite databases) |
| Truncate Cascade | Removes all rows with CASCADE (PostgreSQL only) |
| Truncate Restart Identity | Removes all rows and resets sequences (PostgreSQL only) |
| Import/Export Data... | Opens the export dialog for the table |
| Refresh... | Reloads the schema from the server |

> **Note:** Drop and Truncate require confirmation. On production environments the write-safety guard may require a second explicit confirmation.

## Refreshing the Schema

- Right-click any object and choose **Refresh...**
- The schema automatically refreshes after a successful Create Table, Drop, or Truncate action.
- Press **F5** while the sidebar has focus to reload.

## Creating a Table

Click the **+** icon that appears when you hover over a schema row (Tables category only) to open a new-table draft in the editor.
