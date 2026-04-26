# Entity-Relationship Diagram

The ERD view renders a visual map of foreign-key relationships between tables in a schema.

## Opening the ERD

**From the Table Info panel:**

1. Open any table (double-click it in the sidebar or via Context Search).
2. Click the **ERD** tab (network icon) in the tab bar at the top of the panel.

The diagram loads all tables related to the current table via foreign keys.

**Refreshing:** Click the reload button in the toolbar or press **F5**.

## Reading the Diagram

### Table Nodes

Each table appears as a card with:

- **Table name** at the top (bold)
- **Column list** below — each row shows the column name and its data type
- Columns that are primary keys are marked with a **PK** badge
- Columns that participate in foreign keys are marked with a **FK** badge

### Relationship Arrows

Arrows connect foreign-key columns to their referenced primary-key columns:

- The arrow **tail** is on the table that holds the foreign key
- The arrow **head** points to the referenced (parent) table
- Hovering over an arrow shows the constraint name and the column mapping

### Arrow Styles

| Style | Meaning |
|-------|---------|
| Solid line | Active foreign key relationship |
| Arrow with label | Constraint name or column pair label shown on hover |

## Navigating the Canvas

| Action | How |
|--------|-----|
| Pan | Click and drag on an empty area of the canvas |
| Zoom in | Scroll up, or use the + button in the canvas controls |
| Zoom out | Scroll down, or use the − button |
| Fit to view | Click the fit-to-screen button in the canvas controls |
| Move a node | Click and drag a table card |

## Tips

- The ERD is scoped to the **current table and its directly related tables**. Tables with no foreign-key link to the selected table are not shown.
- If a related table is in a different schema, it still appears in the diagram.
- Layout positions are not persisted — the ERD is re-rendered each time you switch to the tab.
