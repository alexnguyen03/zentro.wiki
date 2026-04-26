# Inline Data Editing

Zentro lets you edit, insert, and delete rows directly in the result grid without writing DML statements by hand.

> **Read-Only Mode:** If the toolbar shows a "View Mode" badge, editing is disabled globally. Press **Alt+Shift+V** to toggle view mode.

## Editing a Cell

1. Run a query that returns rows with an identifiable primary key.
2. **Double-click** any cell to enter edit mode for that cell.
3. Type the new value.
4. Press **Enter** or click another cell to stage the change.
5. The edited cell is highlighted with a yellow indicator (pending/dirty state).

Staged changes are not sent to the database yet — they are held locally until you commit.

## Committing Changes

Click **Save** (or **Ctrl+S**) in the result toolbar to write all staged changes to the database. Each changed row generates a parameterized `UPDATE` statement.

## Discarding Changes

Click **Discard** in the result toolbar (or press **Escape** when a cell is in edit mode) to revert all unsaved edits. Individual cells can also be discarded from the Row Detail sidebar.

## Adding a New Row

1. Click **Insert Row** (+ icon) in the result toolbar.
2. A blank row appears at the bottom of the grid with editable cells.
3. Fill in the values.
4. Click **Save** to execute the `INSERT` statement.

New rows are shown with a green indicator until saved.

## Deleting Rows

1. Select one or more rows by clicking the row number column (Shift+click for range, Ctrl+click for multiple).
2. Click the **Delete** (trash) button in the result toolbar.
3. Selected rows are marked with a red strikethrough indicator.
4. Click **Save** to execute the `DELETE` statement.

You can undo a staged deletion before saving by clicking **Discard**.

## Pending-Change Indicators

| Indicator | Meaning |
|-----------|---------|
| Yellow border | Cell value has been changed |
| Green row background | Newly inserted row (not yet saved) |
| Red strikethrough | Row marked for deletion (not yet saved) |

The save/discard buttons in the toolbar show a badge with the count of pending changes.

## Write Safety on Protected Environments

When connected to a **Staging** or **Production** environment, Zentro applies the write-safety guard:

| Safety Level | Behavior |
|--------------|----------|
| Strict | Blocks UPDATE/DELETE statements that have no WHERE clause; other writes still prompt |
| Balanced | All write operations prompt for confirmation before executing |
| Relaxed | Non-destructive writes (INSERT) proceed without prompting; destructive writes (DROP, DELETE, TRUNCATE) prompt |

If a write is blocked, a toast notification explains the reason. Change the safety level in **Settings → Data → Write Safety Level**.
