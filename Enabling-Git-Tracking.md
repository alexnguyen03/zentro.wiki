# Enabling Git Tracking

Zentro can track changes to your saved scripts using a per-project Git repository, giving you a full audit trail and the ability to inspect previous versions.

## Prerequisites

- Git must be installed on your machine and available on the system PATH.
- The project must have a **storage path** configured (set during project creation or editing).

## Configuring the Git Repo Path

1. Open the Project Hub (**Ctrl+P**).
2. Edit the project (click the gear icon on the project card).
3. Verify or set the **Storage Path** - this is also used as the Git repository root.
4. Save the project.

The Git repo path is shown in the Source Control panel header when the project is open.

## Initializing the Repository

If the storage path folder is not yet a Git repository:

1. Open the **Source Control** panel in the left sidebar (Git branch icon).
2. A prompt appears: "The folder at this path is not yet a git repository."
3. Click **Initialize** to run `git init` in that folder.

Once initialized, the Source Control panel switches to the Changes and History views.

## Auto-Commit on Script Save

When Git tracking is active, Zentro automatically creates a Git commit each time you save a script. The commit message is generated from the script name and the save timestamp.

For manual commits and restore workflows, see:

- [Manual Commits](Manual-Commits.md)
- [Restoring Previous Versions](Restoring-Previous-Versions.md)

## What Is Tracked

Only files inside the project's storage path are tracked. This includes:

- Saved SQL scripts (stored as `.sql` files named by script ID)
- Any other files you place in the storage folder

Connection credentials and application configuration files are stored separately and are never written to the script directory.

## Editing .gitignore

Click the **.gitignore** button (file-code icon) in the Source Control panel toolbar to open the `.gitignore` file in a query tab. Edit as needed and save the tab to write the changes to disk. This lets you exclude specific files from Git tracking.
