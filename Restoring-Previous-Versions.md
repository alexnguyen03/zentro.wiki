# Restoring Previous Versions

Zentro lets you inspect historical script content from Git history and restore it manually into your current script.

## Open History

1. Open the **Source Control** panel.
2. Switch to the **History** tab.
3. Expand a commit to view changed files.

## Review Historical Content

- Click a file to open its diff tab.
- Double-click a file to open the post-commit file content in a normal query tab.

## Restore a Script

1. Open the historical content from the target commit.
2. Copy the SQL from that historical tab.
3. Open the current saved script.
4. Replace content and save.

This creates a new commit (if Git tracking is enabled), so the restoration itself is also traceable.

## Current Scope

- The UI does not run direct `git checkout <commit> -- <file>` operations.
- Restore is intentionally explicit and editor-driven to reduce accidental overwrites.

## Related

- [Viewing History and Diffs](Viewing-History-and-Diffs.md)
- [Manual Commits](Manual-Commits.md)
