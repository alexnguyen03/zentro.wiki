# Context Search

Context Search is a fast command palette for finding schema objects and saved scripts without leaving the keyboard.

## Opening and Closing

| Action | Shortcut |
|--------|----------|
| Open Context Search | **Ctrl+E** |
| Close | **Escape** or click outside |

## Searching Schema Objects

When the dialog opens it is in **schema search mode** by default.

1. Start typing — results update as you type using fuzzy matching.
2. Press **Enter** to immediately browse the top result (opens Table Info or a query tab).
3. Use arrow keys to move through results; press **Enter** on any result.
4. Results show the object name, kind badge, and schema name.

### Kind Filter Chips

Below the search input, filter chips let you restrict results by object kind:

| Chip | Objects shown |
|------|---------------|
| Table | Regular tables |
| View | Views |
| Index | Indexes |
| Function / SP | Functions and stored procedures |

Click the **expand/collapse** button (chevrons icon, top-right of dialog) to reveal additional kinds:

- Foreign Table
- Materialized View
- Sequence
- Data Type
- Aggregate Function

Click a chip to toggle that kind on or off. At least one kind must remain active.

### Right-Click Context Menu on Results

Right-click any result to choose a specific action instead of the default Browse:

| Action | Available for |
|--------|---------------|
| Browse | Tables, views, materialized views, foreign tables |
| Select | Tables, views, materialized views, foreign tables |
| Insert | Tables, views, materialized views, foreign tables |
| Update | Tables, views, materialized views, foreign tables |
| Alter | Tables, views, materialized views, foreign tables |
| Open | Functions, indexes, sequences, data types, aggregates |

**Browse** opens the Table Info panel. **Select / Insert / Update / Alter** open a new query tab pre-filled with a SQL template for that operation.

## Script Search Mode

Prefix your query with **`#`** to switch to script search mode.

```
# orders
```

In script search mode:

- Zentro searches the **content** of all saved scripts for the current project and connection.
- Results show the script name and matching lines with line numbers highlighted.
- Click a **matched line** to open the script in a new tab and jump directly to that line.
- If the script is already open in a tab, Zentro focuses that tab and jumps to the line.

To switch back to schema mode, clear the `#` prefix.

## Tips

- The dialog loads the schema automatically if it has not been cached yet.
- Results are capped at 400 items for performance.
- The active database name is shown in the top-right of the dialog.
