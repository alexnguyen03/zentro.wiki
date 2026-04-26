# Environment Management

Environments let you map the same project to multiple databases — for example, a local dev database, a shared staging database, and a production database — without managing separate project files.

## The Five Environment Types

| Environment | Key | Badge color | Default behavior |
|-------------|-----|------------|-----------------|
| Local | `loc` | Green | No protection |
| Development | `dev` | Blue | No protection |
| Testing | `tes` | Purple | No protection |
| Staging | `sta` | Yellow | Write safety enforced (no UPDATE/DELETE without WHERE) |
| Production | `pro` | Red | Protected + write safety enforced |

All five environments are available for every project. You only need to bind the ones you actually use.

## Binding a Connection to an Environment

Each environment can be bound to one connection profile and one target database.

To bind:

1. Open the Project Hub and click **Edit** on the project (or click the environment badge in the toolbar → **Configure bindings**).
2. In Step 2 of the wizard, select the environment in the left list.
3. In the right panel, pick a connection profile from the tree, then select the target database.
4. A green dot appears when the binding is complete.
5. Click **Save & Apply**.

To unbind an environment, click **Unbind** in the right panel header (available in create mode only; in edit mode, rebind to a different profile instead).

## Switching the Active Environment

### From the toolbar (quick switch)

Hover over the **environment badge** in the toolbar center. A popover appears listing all environments that have a bound connection. Click one to switch immediately.

The popover also shows the host and database for each environment so you can confirm before switching.

### Keyboard shortcuts

Environment switching can be bound to keyboard shortcuts. Go to **Settings → Shortcuts** and search for `environment` to see or change the default bindings.

### From the Project Hub

Open the Project Hub, find the project, and select the environment from the environment selector inside the project card.

## Protection Flags

### Read-Only

Setting an environment as **Read-Only** is done by enabling the `is_read_only` flag in the environment settings (accessible from the Project wizard Step 2 or programmatically via the project manifest). When read-only is active:

- All write statements are blocked at the backend, equivalent to **View Mode** being always on for that environment.

### Protected (Write Safety)

Staging and Production environments automatically enforce write-safety rules. This cannot be turned off for Production — it is hardcoded. For Staging, the `is_protected` flag controls it.

Write-safety rules for protected environments:

| Statement | Blocked condition |
|-----------|------------------|
| `UPDATE` | No `WHERE` clause |
| `DELETE` | No `WHERE` clause |

All other statements (including `DROP`, `TRUNCATE`) are allowed but will prompt confirmation in future versions.

## Row Cap by Environment

Result sets are capped to avoid overloading the client:

| Environment type | Row cap per query |
|-----------------|-------------------|
| Local, Development, Testing | 100,000 rows |
| Staging, Production | 50,000 rows |

The cap is applied server-side via a `LIMIT` injection — the database never sends more rows than the cap.
