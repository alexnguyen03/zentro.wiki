# Browsing and Sorting Results

Every query you run (or table you browse) displays its results in the **Result Panel** below the editor.

## The Result Grid

The result grid shows rows returned by the last executed query. Columns are sized automatically and can be resized by dragging their borders.

### Status Bar

The bottom of the result panel shows:

| Indicator | Meaning |
|-----------|---------|
| Row count | Number of rows in the current result (e.g., `1,000 rows`) |
| Duration | How long the query took (e.g., `42 ms`) |
| Limit selector | Quick dropdown to change the default fetch limit |

### Column Visibility

Click the **columns** icon in the result toolbar to open the column visibility picker. Check or uncheck columns to show or hide them in the grid. Visibility changes do not affect the underlying query.

## Sorting

Click any **column header** to sort the result by that column:

1. First click — sorts ascending (A to Z, 0 to 9)
2. Second click — sorts descending (Z to A, 9 to 0)
3. Third click — removes the sort (returns to original order)

A sort indicator (up/down arrow) appears next to the sorted column header. Sorting is applied client-side on the fetched rows — it does not re-execute the query.

## Copying Data

Right-click a cell or row to open the result context menu:

| Action | Copies |
|--------|--------|
| Copy Cell | The raw value of the clicked cell |
| Copy Row | All cell values in the clicked row, tab-separated |
| Copy Row as JSON | The row as a JSON object |
| Copy Column | All values in the clicked column |

You can also select a range of cells with the mouse and use **Ctrl+C** to copy the selection.

## Row Detail

Click any row to open the **Row Detail** sidebar on the right, which shows all column values expanded. See [Row Detail View](Row-Detail-View.md).

## Navigating Large Results

- Use the **mouse wheel** or scroll bar to scroll through rows.
- The grid is virtualized — only visible rows are rendered, so large result sets remain fast.
- To fetch more rows than the current limit, change the limit in the result status bar or increase the default in **Settings → Data → Fetch Row Limit**.

## Keyboard Navigation

| Key | Action |
|-----|--------|
| Arrow keys | Move the selected cell |
| Ctrl+C | Copy selected cell(s) |
| Ctrl+J | Toggle the result panel visibility |
