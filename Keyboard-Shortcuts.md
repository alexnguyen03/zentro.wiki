# Keyboard Shortcuts

Zentro ships with a comprehensive set of default keyboard shortcuts and lets you customize every binding.

## Default Shortcuts

### Editor

| Shortcut | Command |
|----------|---------|
| Ctrl+T | New Query Tab |
| Ctrl+W | Close Current Tab |
| Ctrl+S | Save Current Tab (query tab, non-read-only) |
| Ctrl+Enter | Run Query (when SQL editor is focused) |
| Ctrl+Shift+E | Explain Query |
| Ctrl+Alt+E | Explain Analyze |
| Ctrl+Shift+F | Format Query |
| Ctrl+E | Open Context Search |
| Ctrl+F3 | Toggle Bookmark |
| F3 | Next Bookmark |
| Ctrl+Shift+D | Compare Queries |

### Layout

| Shortcut | Command |
|----------|---------|
| Ctrl+B | Toggle Left Sidebar |
| Ctrl+Alt+B | Toggle Right Sidebar |
| Ctrl+J | Toggle Result Panel (query tab) |

### View

| Shortcut | Command |
|----------|---------|
| Ctrl+, | Open Settings |
| Ctrl+K Ctrl+B | Open Keyboard Shortcuts |
| Ctrl+Shift+P | Toggle Command Palette |
| Alt+Shift+V | Toggle View Mode (read-only) |
| Ctrl+= | Zoom In |
| Ctrl+- | Zoom Out |
| Ctrl+0 | Reset Zoom |

### Connection and Environment

| Shortcut | Command |
|----------|---------|
| Ctrl+P | Open Project Hub |
| Alt+Shift+L | Switch Environment: Local |
| Alt+Shift+D | Switch Environment: Development |
| Alt+Shift+T | Switch Environment: Testing |
| Alt+Shift+G | Switch Environment: Staging |
| Alt+Shift+P | Switch Environment: Production |

### Transactions

| Shortcut | Command |
|----------|---------|
| Ctrl+Shift+7 | Begin Transaction |
| Ctrl+Shift+8 | Commit Transaction |
| Ctrl+Shift+9 | Rollback Transaction |

### Application

| Shortcut | Command |
|----------|---------|
| Ctrl+Shift+R | Reload Application |

## Opening the Shortcuts Manager

Press **Ctrl+K Ctrl+B** or go to **Settings → Keyboard Shortcuts** to open the full shortcuts table.

The table columns are:

| Column | Description |
|--------|-------------|
| Command | Human-readable action name and internal command ID |
| Keybinding | The bound key combination |
| When | A context expression — the shortcut is only active when this condition is true |
| Source | `System` (built-in) or `User` (customized) |

Search the table using the **Filter** input at the top. Press **Ctrl+F** to focus it.

## Customizing a Shortcut

1. Right-click any row in the shortcuts table.
2. Choose **Change Keybinding...** to replace the existing binding.
3. The key-capture dialog opens — press your desired key combination. The combination is shown as you type.
4. Press **Enter** to confirm, or **Escape** to cancel.

Alternatively, choose **Add Keybinding...** to bind a second key combination to the same command without removing the existing one.

### Text Input Mode

If the key capture dialog does not recognize your combination, click **Use text input** in the dialog and type the binding manually (e.g., `Ctrl+K Ctrl+B` for a two-key chord).

## Resetting Shortcuts

- Right-click a row and choose **Reset Keybinding** to restore a single shortcut to its system default.
- Click the **Reset All** button (rotate icon, top-right of the shortcuts view) to restore all shortcuts to defaults.

## Removing a User Keybinding

Right-click a row with Source = `User` and choose **Remove Keybinding** to delete the custom binding. The system default is restored if one exists.

## When Expressions

The **When** column controls the context in which a shortcut is active:

| Expression | Active when |
|-----------|-------------|
| `sqlEditorFocus` | The SQL editor widget has keyboard focus |
| `queryTabActive` | A query tab is the currently active tab |
| `connectionActive` | A database connection is established |
| `viewMode` | View mode (read-only) is enabled |
| `captureFocus` | A modal or input-capture widget has focus |
| `!suggestWidgetVisible` | The autocomplete suggestion list is not open |

Expressions can be combined with `&&` (AND) and `!` (NOT). A shortcut with no When expression is always active.
