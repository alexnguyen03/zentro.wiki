# Managing Projects

A **Project** in Zentro is a named workspace that groups one or more database connections (each mapped to an environment: Local, Development, Testing, Staging, Production) with a set of saved scripts, templates, and optional Git tracking.

## Project Hub

The **Project Hub** is the startup screen and the central place to manage projects.

- Open it at any time with **Ctrl+P** (or the app menu).
- It lists recent projects with their icons, names, and last-used timestamps.

## Creating a Project

1. Open the Project Hub.
2. Click **New Project** (or the + button).
3. The Create Project wizard opens.

### Wizard — Step 1: Project Details

| Field | Description |
|-------|-------------|
| Name | Display name for the project |
| Description | Optional short description |
| Icon | Click the icon picker to choose a symbol |
| Storage Path | The folder where scripts and Git history are stored (auto-suggested; click the folder icon to pick a different location) |

The storage path slug is derived automatically from the project name. If another project already uses the same path, a warning appears.

### Wizard — Step 2: Environment Bindings

Bind at least one environment to a database connection:

1. Select an environment tab (Local, Development, Testing, Staging, Production).
2. Choose an existing connection profile from the list, or click **New Connection** to create one.
3. Expand the connection tree and click a database to bind it to this environment.
4. Repeat for additional environments as needed.

Click **Create & Enter** to create the project and open it immediately.

## Opening an Existing Project

- Click a project card in the Project Hub to open it.
- Recent projects are listed in order of last use.
- Use the search bar in the Project Hub to filter by project name.

## Switching Between Projects

1. Open the Project Hub (**Ctrl+P**).
2. Click the desired project card.

Switching projects disconnects the current session and re-establishes the connection for the new project.

## Editing a Project

1. Open the Project Hub.
2. Click the settings (gear) icon on a project card, or right-click the project.
3. The Edit wizard opens — same fields as Create, plus the ability to change environment-connection bindings.

## Deleting a Project

1. Open the Project Hub.
2. Click the **Delete** option on the project card's menu.
3. Confirm in the dialog.

> Deleting a project removes the project record and its saved scripts from Zentro's data store. It does **not** delete the database, the connection profiles, or the files on disk in the storage folder.
