# Row Detail View

The Row Detail panel gives you an expanded, field-by-field view of a single result row.

## Opening Row Detail

1. Run a query or open a table's Data tab.
2. Click any row in the result grid.
3. The **Row Detail** panel opens on the right sidebar, showing all column values for that row.

If the right sidebar is not visible, press **Ctrl+Alt+B** to toggle it, then select the **Row Detail** tab.

## Panel Layout

Each field is shown as a labeled card with:

- **Column name** (top label) — primary-key columns are shown with a `PK` badge and highlighted
- **Value** — the cell value, rendered according to its type

### Field Types

| Field type | How it appears |
|------------|----------------|
| Text / number | Single-line display with copy button on hover |
| Long text | Multi-line area, scrollable |
| JSON / JSONB columns | Rendered as formatted, syntax-highlighted JSON using the Monaco editor |
| Likely-JSON values | Auto-detected objects (`{}`) or arrays (`[]`) are also formatted as JSON |
| NULL values | Shown as `null` in muted italic text |
| BLOB columns | Shown with byte size information rather than raw binary content |

## Filtering Fields

Use the **Filter fields...** input at the top of the panel to search by column name. Press **Escape** to clear.

## Copying Values

- **Hover** over a field row — a copy icon appears. Click it to copy the raw value to clipboard.
- Click the **Copy as JSON** button (file-json icon, top toolbar) to copy the entire row as a JSON object.
- Enable **Select Mode** (checkbox icon, top toolbar) to pick individual fields, then use Copy as JSON to copy only the selected fields.
- Click **Invert Selection** (refresh icon, visible in select mode) to invert the current field selection.

## JSON View Mode

Click the **{ }** (braces) icon in the top toolbar to switch the entire panel to a single JSON view showing all column values as one formatted JSON object. Click the icon again to return to the form view.

## Editing a Value from the Detail Panel

For non-primary-key columns in a direct table browse result:

1. Click the value area to enter edit mode.
2. Type a new value.
3. Press **Enter** to save, or **Escape** to cancel.

Primary-key columns are read-only in the detail panel.

## JSON Column Auto-Detection

Zentro automatically detects JSON columns by:

- Checking the column type for `json` or `jsonb`
- Matching common column name patterns: `json`, `data`, `config`, `settings`, `metadata`, `payload`, `attributes`, `properties`, `options`, `extra`, `content`, `details`
- Checking if the value starts and ends with `{}` or `[]`

Detected JSON columns render with a Monaco JSON editor instead of a plain text field.
