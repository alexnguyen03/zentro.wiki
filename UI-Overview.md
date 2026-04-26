# UI Overview

## Layout Diagram

```
+------------------------------------------------------------------+
|  TOOLBAR (top bar, 32 px)                                        |
|  [Logo][Lock][Reload][Branch]  [Project|Host/DB|Env]  [Settings][Panels][Win] |
+------------------+-------------------------------+---------------+
|                  |                               |               |
|  LEFT SIDEBAR    |   MAIN EDITOR AREA            | RIGHT SIDEBAR |
|  (schema tree,   |   (tab groups, Monaco editor) | (secondary    |
|   object browser)|                               |  panels)      |
|                  |   +-----------+-----------+   |               |
|                  |   | TAB GROUP | TAB GROUP |   |               |
|                  |   |  [Tab][+] |  [Tab][+] |   |               |
|                  |   |-----------|-----------|   |               |
|                  |   |  EDITOR   |  EDITOR   |   |               |
|                  |   |           |           |   |               |
|                  |   +-----------+-----------+   |               |
|                  |   | RESULT PANEL (bottom) |   |               |
|                  |   | [Toolbar] [Grid/Msg]  |   |               |
+------------------+-------------------------------+---------------+
|  STATUS BAR (5 px strip): TX status | Q state | latency | conn  |
+------------------------------------------------------------------+
```

## Toolbar

The toolbar runs across the top of the window and is always visible.

| Region | Contents |
|--------|----------|
| Left | App menu (logo), View Mode toggle, Reconnect button, Git branch picker |
| Center | Active project name, server/database labels, environment badge |
| Right | Settings, Toggle Sidebar, Toggle Result Panel, Toggle Right Sidebar, window controls |

- Double-click an empty area of the toolbar to maximize/restore the window.
- The center area changes background color based on the active environment (green = Local, blue = Dev, yellow = Staging, red = Production).
- Hovering over the environment badge opens a quick-switch popover listing all environments that have a bound connection.

## Left Sidebar

The Left Sidebar contains the **schema explorer**: a tree of databases, schemas, tables, views, functions, and procedures. Expanding a table shows its columns.

- Toggle with **Ctrl+B**.
- Click a table name to open its **Table Info** tab (columns, indexes, foreign keys, constraints, DDL, data preview).
- Ctrl+click a table or column name in the tree to insert it at the cursor in the active editor.

## Main Editor Area

The center of the screen. It is divided into one or more **Tab Groups** displayed side by side. Each tab group has its own tab bar.

- Each query tab contains a Monaco editor and a Result Panel below it.
- Tabs can be dragged between groups.
- Right-click a tab for the context menu: Rename, Split Right, Close, Close Others, Close All.

## Result Panel

The Result Panel sits below the editor in each query tab.

| Section | Contents |
|---------|----------|
| Toolbar | Row count, duration, export button, result filter bar, load-more button |
| Grid | Scrollable data table with sortable columns |
| Message area | Affected-row count for non-SELECT statements, error details on failure |

- Toggle with **Ctrl+J** (only active when a query tab is focused).
- Row count is capped per environment: 100,000 rows for Local/Dev/Testing, 50,000 rows for Staging/Production.

## Right Sidebar

The Right Sidebar hosts secondary panels such as the row-detail viewer. Toggle with **Ctrl+Alt+B**.

## Status Bar

A 20 px strip at the very bottom of the window. Always visible. Shows:

| Field | Meaning |
|-------|---------|
| `TX: none/active/error` | Current transaction state |
| `Q: queued/running/streaming/done/cancelled/failed` | Query execution state |
| `FROW: Xms` | First-row latency from query start |
| `ERR: <code>` | Failure category of the last failed query |
| Connection color | Green = connected, Yellow = disconnected, Red = error, Blue = connecting |
