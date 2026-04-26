# Creating Your First Project

Zentro organizes work into **projects**. Each project holds environment definitions and the connection profiles bound to them. You must create at least one project before you can connect to a database.

## Step 1: Open the Project Hub

When Zentro starts, the **Project Hub** appears automatically. If it is not visible, click your project name in the toolbar (or click the Zentro logo area) to reopen it.

## Step 2: Start the Create Wizard

Click **Create project** (or the **+** button) in the Project Hub. The wizard has two steps.

## Step 3: Step 1 — General Information

| Field | Required | Notes |
|-------|----------|-------|
| Project name | Yes | Used to generate the storage folder slug |
| Description | No | Free text context visible in the Project Hub |
| Icon | No | Choose from the built-in icon picker |
| Storage location | No | Defaults to `~/.config/zentro/projects/<slug>`. Click the folder icon to pick a custom path. |

Enter at least a **name**, then click **Next**.

## Step 4: Step 2 — Bind Environments

The left panel lists the five available environments:

| Environment | Badge color | Default protection |
|-------------|------------|-------------------|
| Local | Green | None |
| Development | Blue | None |
| Testing | Purple | None |
| Staging | Yellow | None |
| Production | Red | Protected (write safety enforced) |

For each environment you want to use:

1. Select the environment in the left list.
2. In the right panel, pick an existing connection profile from the tree **or** click **+ New** to create one inline (see [Connecting to a Database](Connecting-to-a-Database.md)).
3. Select the target database from the picker that appears.
4. A green dot appears next to the environment when it is bound.

You must bind **at least one** environment to proceed.

## Step 5: Create and Enter

Click **Create & Enter**. Zentro:

1. Saves the project manifest to the storage path.
2. Connects to the active environment's database.
3. Opens the main editor view.

## Editing a Project Later

Click the environment badge in the toolbar → **Configure bindings**, or open the Project Hub and click the edit icon on the project card. The same two-step wizard reopens with your existing values pre-filled.

## Deleting a Project

In the Project Hub, hover the project card and click the three-dot menu → **Delete**. This removes the project from the registry. It does **not** delete the storage folder on disk.
