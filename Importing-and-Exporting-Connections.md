# Importing and Exporting Connections

Zentro supports exporting and importing connection packages, making it easy to share database connection configurations with teammates or back them up.

## What Is a Connection Package?

A connection package is a single file (`.json` or `.zentro-profile.json`) that contains:

- The connection profile fields (driver, host, port, database, username, SSL settings).
- Optionally the encrypted password, if you chose to include it.
- Profile metadata (name, timestamps).

Passwords in the package are **never stored in plaintext**. They are encrypted before export and decrypted on import.

## Exporting a Connection

### From the Project Wizard (per-environment)

1. Open the Project Hub and click **Edit** on a project.
2. In Step 2, select the environment whose connection you want to export.
3. Click the **Export** icon (download arrow) in the wizard footer.
4. A save dialog opens. Choose a location and filename. The file is saved as `.json`.

This exports only the connection bound to the selected environment.

### From Settings → Profiles

1. Open **Settings** → **Profiles** section.
2. Click **Export Profile**.
3. A save dialog opens. The exported file contains your current UI/theme/shortcut profile configuration (name, layout settings).

> Note: The Settings → Profiles export covers UI preferences and shortcut bindings, not database connection credentials. Use the Project wizard export for database connection packages.

## Importing a Connection

### From the Project Wizard

1. Open the Project Hub and edit a project (or create a new one).
2. In Step 2, with an environment selected, click **Import connection** in the connection panel.
3. Select the `.json` package file exported from Zentro.
4. If the package contains a password, it will be decrypted and populated into the form. Review the fields, then click **Save** to add the profile.

### From Settings → Profiles

1. Open **Settings** → **Profiles** section.
2. Click **Import Profile**.
3. Select a `.zentro-profile.json` file.
4. The UI/shortcut profile is applied immediately.

## Sharing with a Team

To share a connection with a teammate:

1. Export the connection from the Project wizard.
2. Share the `.json` file via any secure channel.
3. The teammate imports it through the Project wizard on their machine.

**Security note:** If the exported package contains an encrypted password, the encryption key is derived from the package itself. Anyone who receives the file can import it, including the password. Only share connection packages over trusted channels.

## Credential Handling on Import

- If the package contains a password and the recipient's machine has an OS keyring available, the password is stored in the keyring after import.
- If no keyring is available, the password field will be populated in the form but Zentro will ask for it again at the next connect.
- The imported profile appears in the global profile list and can be bound to any project environment.
