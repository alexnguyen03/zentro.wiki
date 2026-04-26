# Appearance and Themes

Zentro offers several options to customize how the application looks. All appearance settings are in **Settings → Appearance**.

Open Settings with **Ctrl+,** or from the app menu.

## Interface Theme

| Option | Description |
|--------|-------------|
| System Preference | Follows your operating system's dark/light mode setting (default) |
| Light Mode | Always uses the light theme regardless of OS setting |
| Dark Mode | Always uses the dark theme regardless of OS setting |

Change the theme using the **Interface Theme** dropdown. The theme applies immediately without restarting.

## Editor Text Size

The **Editor Text Size** field controls the font size inside the SQL editor (Monaco editor). Enter a number in pixels:

| Setting | Value |
|---------|-------|
| Minimum | 8 px |
| Maximum | 48 px |
| Default | 14 px |

Changes apply immediately to the active editor.

## Zoom

Use keyboard shortcuts to scale the entire application window:

| Shortcut | Action |
|----------|--------|
| Ctrl+= | Zoom in |
| Ctrl+- | Zoom out |
| Ctrl+0 | Reset zoom to 100% |

The zoom level is preserved between sessions.

## View Mode (Read-Only)

**View Mode** disables all write operations — inline cell editing, schema changes, table creation, truncation, and drops — regardless of safety settings.

Toggle view mode with **Alt+Shift+V**. When active, a badge appears in the toolbar indicating that the application is in read-only view mode.

View mode is useful when you want to browse a production database and ensure no accidental changes are made.
