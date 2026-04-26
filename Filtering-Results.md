# Filtering Results

The **Filter Bar** sits between the editor and the result grid. It lets you refine results using SQL `WHERE` and `ORDER BY` expressions without rewriting your query.

## Opening the Filter Bar

The filter bar appears automatically below the editor when a result is loaded. It is always visible when a result panel is open.

## WHERE Filter

The left section of the filter bar is a mini SQL editor labeled **WHERE**.

1. Click in the WHERE area (or press **Enter** if the result panel is focused).
2. Type a SQL condition — the same syntax you would write after `WHERE` in a full query.

**Example conditions:**

```sql
status = 'active'
amount > 1000
name ILIKE '%smith%'
created_at > '2024-01-01' AND region = 'US'
```

3. Press **Enter** to apply the filter. The query re-executes with the condition appended.
4. Press **Escape** to clear the filter and reload the original result.

### Autocomplete

The filter editor provides autocomplete suggestions for:

- Column names from the current result
- Table aliases used in the base query
- Qualified column names (`alias.column_name`)
- SQL keywords and functions

Trigger autocomplete manually with **Ctrl+Space**.

### SQL Preview

Hover over the **WHERE** label to see the full query that will be executed, combining the base query with your filter and ORDER BY expressions. From the preview popup you can:

- Copy the full query to clipboard
- Append it to the current editor tab
- Open it in a new query tab

## ORDER BY Builder

The right section of the filter bar is labeled **ORDER BY**.

### Chip Mode (default)

Click the **+** button to add a sort term:

1. Choose a column from the dropdown.
2. Choose **ASC** or **DESC**.
3. Click **Add**.

Each sort term appears as a chip. Click a chip to edit it. Click the **x** on a chip to remove it.

### Text Mode

Click the **ORDER BY** label to toggle to free-text input. Type the expression directly:

```
created_at DESC, id ASC
```

Click the label again to switch back to chip mode (only available if the expression can be parsed into chips).

## Applying and Clearing

| Action | How |
|--------|-----|
| Apply filter | Press **Enter** in the WHERE editor |
| Apply ORDER BY | Add or edit a chip, or press Enter in text mode |
| Clear filter | Press **Escape** in the WHERE editor, or clear the text and press Enter |
| Clear ORDER BY | Remove all chips |

## Filter Persistence

The filter and ORDER BY values are stored **per tab**. Switching to another tab and back restores the last filter for that tab.
