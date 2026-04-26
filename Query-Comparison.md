# Query Comparison

The Query Compare view lets you diff the SQL content of two query tabs side-by-side using Monaco's built-in diff editor.

## Opening Query Compare

Right-click any query tab → **Compare Queries** (or use the editor toolbar compare button). The Compare modal opens as a full-screen overlay.

## Selecting Queries to Compare

The modal has two dropdowns — **Left** and **Right** — each listing every open query tab by name, ordered by group and tab position. Select the tabs you want to compare. The diff view updates in real time as you change the selection.

The active tab when you opened the modal is pre-selected as the **Left** side. The next available tab is pre-selected as **Right**.

## The Diff View

The main area shows Monaco's side-by-side diff editor:

| Left pane | Right pane |
|-----------|-----------|
| "Original" query (Left selection) | "Modified" query (Right selection) |

Differences are highlighted using standard diff colors (red for removed lines, green for added lines, with inline character-level highlights).

## Options

| Option | Effect |
|--------|--------|
| **Sync scroll** | Scrolling one pane also scrolls the other to the same position. On by default. |
| **Normalize whitespace** | Before diffing, trims leading/trailing whitespace on each line and collapses multiple spaces to one. Useful for comparing queries that differ only in indentation. |

## Unified Diff

Click **Unified Diff** to generate a unified diff patch string (using the `--- query1 / +++ query2` format) and display it in a read-only editor pane below the side-by-side view. This is useful if you want to copy the diff to share it.

## Closing the Modal

Click **Close** or press **Escape**. Your selections (left tab, right tab, scroll sync, whitespace option) are saved in the tab context and restored the next time you open Compare for the same tab.
