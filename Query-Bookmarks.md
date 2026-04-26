# Query Bookmarks

Bookmarks let you mark specific lines in the SQL editor so you can jump back to them quickly, similar to bookmarks in VS Code or IntelliJ.

## Adding a Bookmark

Place the cursor on the line you want to bookmark, then use the editor toolbar **Bookmark** toggle button, or the keyboard shortcut shown next to it in the toolbar. If the line already has a bookmark, the same action removes it.

You can also add a label to a bookmark. After creating a bookmark, click its gutter icon to open a small inline editor where you can type an optional descriptive label.

## Navigating Between Bookmarks

| Action | Shortcut |
|--------|---------|
| Jump to next bookmark | Next-bookmark button in the editor toolbar |
| Jump to previous bookmark | Previous-bookmark button in the editor toolbar |

Bookmark navigation wraps around: pressing Next on the last bookmark takes you to the first one.

## Visual Indicator

Bookmarked lines display a small dot in the editor **gutter** (the area to the left of line numbers). The dot is visible at all zoom levels without expanding the gutter.

## Persistence

Bookmarks are saved automatically and persist across:

- App restarts
- Tab switches within the same session
- Reopening the project

Bookmarks are stored **per connection per tab**. If you use the same tab with a different connection profile, the bookmarks for the previous connection are preserved but not shown until that connection is active again.

Bookmark data is stored in `~/.config/zentro/bookmarks.json` (Linux/macOS) or `%APPDATA%\zentro\bookmarks.json` (Windows). You can delete this file to clear all bookmarks.

## Removing a Bookmark

Toggle the bookmark shortcut/button again on the same line. Alternatively, use the right-click context menu on the gutter dot.
