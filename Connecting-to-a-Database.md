# Connecting to a Database

## Supported Drivers

| Driver | Default port | SSL support |
|--------|-------------|-------------|
| PostgreSQL | 5432 | `disable` / `require` |
| MySQL | 3306 | — |
| SQL Server | 1433 | `trust_server_cert` option |
| SQLite | — (file path) | — |

## Creating a Connection Profile

Connection profiles can be created from two places:

- **Project wizard** (Step 2) — recommended for new projects.
- **Settings → Profiles** — to manage standalone profiles outside any project wizard.

### Fields

| Field | Notes |
|-------|-------|
| Name | Required. Must be unique. Max 50 characters. |
| Driver | Select from the provider grid: PostgreSQL, MySQL, SQL Server, SQLite. |
| Host | Defaults to `localhost`. |
| Port | Defaults to the driver's standard port. |
| Database | Required. The initial database to connect to. |
| Username | Required. |
| Password | Optional. Stored in the OS keyring when **Save password** is enabled. |
| SSL mode | PostgreSQL only: `disable` or `require`. |
| Trust server cert | SQL Server only. Check to skip certificate verification (useful for local dev). |
| Connect timeout | Seconds before a connection attempt is abandoned. Default: 30 s. |

### Testing Before Saving

Click **Test Connection** to verify the credentials. Zentro opens a temporary connection using the values currently in the form, pings the server, and reports success or a friendly error message. The profile is not saved until you click **Save**.

## Connecting

After a profile is saved and bound to a project environment:

1. Ensure the correct environment is active (visible in the toolbar center badge).
2. The connection is established automatically when you switch to that environment, or when you open the project.
3. The Status Bar at the bottom turns green and shows the profile name and driver when connected.

## Switching Databases at Runtime

While connected, you can change the active database without reconnecting:

1. Click the database name shown in the toolbar center area.
2. A dropdown lists all databases visible to the current user.
3. Select a different database. Zentro tears down the current connection and reconnects to the selected database. Any active transaction is rolled back first.

## Reconnecting

Click the **Reload** icon (circular arrow) in the toolbar left area to force a reconnect using the current profile. The button is disabled while a connection attempt is already in progress.

## Disconnecting

Open the app menu (Zentro logo) → **Disconnect**, or close the project. Active transactions are automatically rolled back on disconnect.

## View Mode (Read-Only)

Click the **Lock** icon in the toolbar to toggle **View Mode**. While View Mode is active:

- All write statements (`INSERT`, `UPDATE`, `DELETE`, `DROP`, etc.) are blocked at the backend.
- The Status Bar shows a yellow-to-red gradient as a visual indicator.
- An animated pulse dot appears on the toolbar lock icon.

View Mode cannot be enabled while a transaction is active.
