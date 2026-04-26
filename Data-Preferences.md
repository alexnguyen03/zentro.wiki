# Data Preferences

Data Preferences control default query limits, connection behavior, timeout policies, and write-safety rules.

Open Settings with **Ctrl+,** and go to **Data & Query**.

## Fetch Row Limit

Default max rows returned for result grids:

- 100
- 500
- 1,000 (default)
- 5,000
- 10,000

You can still override row limits per result tab from the grid toolbar.

## Connection Timeout

Connection attempt timeout in seconds. Default is 10 seconds.

## Execution Timeout

Maximum allowed query runtime in seconds before cancellation. Default is 60 seconds.

## Write Safety Level

Per active environment safety policy:

- `Strict`: blocks `UPDATE/DELETE` without `WHERE`; confirms other writes
- `Balanced`: confirms all writes
- `Relaxed`: allows non-destructive writes without prompt; still confirms destructive writes

## Strong Confirm Threshold

Defines from which environment level (`Local` to `Production`) destructive operations require an additional confirmation dialog.

## Related

- [Environment Management](Environment-Management.md)
- [Notifications](Notifications.md)
