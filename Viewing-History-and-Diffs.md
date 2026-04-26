# Viewing History and Diffs

The Git Timeline view shows a chronological log of all commits in the project's repository, with the ability to inspect what changed in each commit at the file level.

## Opening the History View

1. Open the **Source Control** panel in the left sidebar (Git branch icon).
2. Click the **History** tab (clock icon) in the panel header.

The panel loads up to 100 recent commits.

## Reading the Commit List

Each commit row shows:

| Element | Description |
|---------|-------------|
| Expand chevron | Click to show the files changed in this commit |
| Commit message | The message entered when the commit was created |
| Short hash | The first 7 characters of the Git commit hash |

Hover over a commit row to see the full author name and exact date/time in the tooltip.

## Inspecting a Commit

Click any commit row to expand it and list the files changed in that commit.

### File Status Badges

| Badge | Color | Meaning |
|-------|-------|---------|
| A | Green | File was added in this commit |
| M | Yellow | File was modified in this commit |
| D | Red | File was deleted in this commit |

### Viewing a File Diff

Click a file in the expanded commit to open a **diff tab** in the editor. The diff tab shows a side-by-side (before/after) comparison using the Monaco diff editor:

- **Left panel** — content before the commit
- **Right panel** — content after the commit
- Removed lines are highlighted in red; added lines in green

### Opening a File's Content

Double-click a file in the expanded commit to open the file's content (the post-commit version) in a new query tab. If the file is a saved script, the tab is linked to that script.

## Refreshing History

Click the **Refresh** button (rotating arrows icon) in the panel toolbar to reload the commit list from the repository.
