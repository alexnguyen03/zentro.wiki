# Multi-tab and Tab Groups

## Tabs

Each tab in Zentro is an independent workspace. Query tabs have their own:

- SQL editor content and cursor position
- Result panel state
- Bookmark set
- Running query (cancelling one tab does not affect others)
- Transaction state (transactions are scoped to the active connection, but the tab tracks its own query lifecycle)

### Opening a New Tab

| Method | Action |
|--------|--------|
| **Ctrl+T** | New query tab in the active group |
| Click **+** button | New query tab in that group's tab bar |
| Toolbar → new tab icon | New query tab |

### Closing a Tab

- Click the **X** on the tab.
- **Ctrl+W** closes the active tab.
- Right-click a tab → **Close**, **Close Others**, or **Close All**.

If a query is still running when you close its tab, Zentro cancels it automatically.

### Renaming a Tab

Query tabs can be renamed. Table info tabs cannot be renamed.

| Method | Action |
|--------|--------|
| **F2** | Begin renaming the active tab |
| Double-click the tab label | Begin renaming |
| Right-click → **Rename** | Begin renaming |

Type the new name and press **Enter** to confirm, or **Escape** to cancel. Duplicate names within the same group are not allowed.

## Tab Groups (Side-by-Side)

Zentro supports multiple tab groups displayed side-by-side. This lets you write and run queries in parallel while viewing results from different connections or databases at the same time.

### Splitting a Tab into a New Group

Right-click any query tab → **Split Right**. The tab moves into a new group to the right of the current one.

### Dragging Tabs Between Groups

Tabs are draggable. Click and drag a tab from one group's tab bar and drop it onto another group's tab bar to move it.

You can also drag a tab into the empty space of another group's tab bar.

### Closing a Tab Group

A tab group is automatically removed when all its tabs are closed.

## Session Persistence

Open tabs (and their query content) are saved automatically. When you reopen Zentro, your previous tabs are restored exactly as you left them, including editor content and the active tab in each group. Results are not persisted — you will need to re-run queries after restarting.
