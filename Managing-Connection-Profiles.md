# Managing Connection Profiles

Connection profiles store the credentials and settings needed to reach a database. Profiles are global — they are not tied to a specific project and can be bound to multiple project environments.

## Accessing Profile Management

Open **Settings** (gear icon in the toolbar) → **Profiles** section.

You can also create and edit profiles inline from the Project wizard (Step 2, connection panel).

## Creating a Profile

Click **+ New profile** and fill in the form:

| Field | Required | Notes |
|-------|----------|-------|
| Name | Yes | Unique label, max 50 characters. Used as the display name everywhere in Zentro. |
| Driver | Yes | Select: **PostgreSQL**, **MySQL**, **SQL Server**, **SQLite** |
| Host | Yes | Hostname or IP. Default: `localhost` |
| Port | Yes | Default by driver: 5432 (PostgreSQL), 3306 (MySQL), 1433 (SQL Server). SQLite: not applicable. |
| Database | Yes | Initial database to connect to. For SQLite, this is the file path. |
| Username | Yes (most drivers) | Not required for SQLite. |
| Password | No | Optional. If blank, you will be prompted on connect if the server requires it. |
| Save password | — | Saves the password to the OS keyring. Passwords are never stored in plaintext on disk. |
| SSL mode | PostgreSQL only | `disable` or `require` |
| Trust server cert | SQL Server only | Skip TLS certificate verification. Useful for local dev servers. |
| Connect timeout | — | Seconds before giving up. Default: 30 s. |
| Show all schemas | — | When checked, the schema tree shows schemas that the user may not own. |

### Saving

Click **Save**. Zentro validates the form before saving. If **Test connection** was not run, validation is still performed on save, but a live connection test is not required.

### Testing Before Save

Click **Test Connection** to verify the credentials immediately. A temporary connection is opened, a ping is sent, and the result (success or error message) is shown inline. The profile is not saved by this action.

## Editing a Profile

In the Profiles list, click the profile name or its edit icon. The same form opens pre-filled with existing values. Make changes and click **Save**.

Changing a profile name does not break existing project-environment bindings; the binding is stored by profile name, so rename with care.

## Deleting a Profile

Click the delete icon next to the profile. If the profile is currently bound to a project environment, you will see a warning. The profile will be removed, but the project's environment binding will point to a now-missing profile until you rebind it.

## Password Storage

- Passwords are stored in the OS keyring (Windows Credential Manager, macOS Keychain, Linux Secret Service / kwallet).
- Passwords are never written to any JSON file on disk.
- If the keyring is unavailable, Zentro will ask for the password each time it connects.
