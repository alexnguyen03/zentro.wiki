# Saved Scripts

Saved Scripts let you persist SQL queries across sessions and quickly find and reopen them.

## Saving a Script

1. Open a query tab with the SQL you want to save.
2. Right-click the tab in the tab bar.
3. Choose **Save Script** from the context menu.

The script is saved under the current project and connection. Scripts are stored per-project and per-connection, so they appear only when that project and connection are active.

## Viewing Saved Scripts

Open the **Scripts** panel in the left sidebar:

1. Click the Scripts icon in the sidebar panel tabs (bookmark icon).
2. A list of all saved scripts for the current project and connection is shown, sorted by last-updated time.

Each item shows:

- Script name (highlighted if a filter matches)
- Last-updated date
- A preview of the first meaningful line (or matched lines when filtering)

## Filtering Scripts

Use the **Filter scripts...** input at the top of the Scripts panel:

- Type to match by **script name** or **script content**.
- When filtering by content, matching lines appear below the script name, each with its line number.
- Click a **matched line** to open the script in the editor and jump directly to that line.

Press **Escape** to clear the filter.

## Opening a Script

Click a script item to open it in a new query tab. If the script is already open in a tab, Zentro focuses that existing tab instead of opening a duplicate.

## Opening via Context Search

Press **Ctrl+E** to open Context Search, then type **`#`** followed by your search term to search script content from anywhere in the app. Clicking a matched line navigates to that exact line in the editor.

## Deleting a Script

Hover over a script item — a **trash** icon appears on the right. Click it and confirm in the dialog to permanently delete the script.

## Auto-Commit Behavior

When Git tracking is enabled for the project, Zentro automatically creates a Git commit each time you save a script. See [Enabling Git Tracking](Enabling-Git-Tracking.md).
