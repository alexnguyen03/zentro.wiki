# Query Templates

Templates are reusable SQL snippets you can insert into the editor with a single click. They support custom names, trigger abbreviations, and arbitrary SQL content.

## Opening the Template Popover

Click the **Templates** button in the editor toolbar (the template/snippet icon) to open the Template popover. The popover floats next to the toolbar button.

Close it by pressing **Escape** or clicking outside the popover.

## Template Table Columns

| Column | Description |
|--------|-------------|
| # | Row number |
| Name | Display name for the template |
| Shortcut | A short trigger abbreviation (shown in orange) |
| SQL Content | The SQL snippet that will be inserted |

## Inserting a Template

Click the **Insert** (file-plus) icon on the right of any template row to append the template's SQL content to the current editor tab.

- The content is appended after the last non-whitespace line in the editor, separated by a blank line.
- The Insert button is disabled if no query tab is active or if the editor is in read-only mode.

## Creating a Template

1. Click the **+** button in the top-right of the Template popover.
2. A new row appears with placeholder values ("New Template", "abbr", "SELECT * FROM table;").
3. Double-click any cell to edit it inline:
   - **Name** — a descriptive label.
   - **Shortcut** — a short abbreviation (optional, for your reference).
   - **SQL Content** — the SQL snippet.
4. Press **Enter** or click outside the cell to save. Changes are persisted automatically.

## Editing a Template

Double-click any cell in the template table to edit that field inline. Press **Enter** to confirm or **Escape** to cancel.

## Deleting Templates

- Click the **trash** icon on a template row to delete that single template (confirmation dialog shown).
- Select one or more templates (click to select, Ctrl+click for multiple) and click the **trash** icon in the header to delete all selected templates.
- Press **Delete** while templates are selected to trigger the deletion dialog.

## Filtering Templates

Use the **Filter** input in the top-right of the popover to search templates by name, shortcut, or SQL content. The list updates as you type.

## Tips

- Templates are shared across all connections and projects.
- There is no limit on the number of templates.
- The shortcut field is a label for your reference — it does not auto-expand text in the editor.
