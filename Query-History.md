# Query History

Query History records every SQL statement executed in Zentro so you can review, replay, or learn from past queries.

## Opening the History Panel

Click the **History** tab in the left sidebar (clock icon). The panel shows a reverse-chronological list of all executed queries.

## History Entry Details

Each entry displays:

| Item | Description |
|------|-------------|
| Status icon | Green check (success) or red alert (error) |
| Profile / database | The connection profile and database the query ran against |
| Duration | Execution time in milliseconds or seconds |
| Timestamp | Time of execution (hours:minutes) |
| Query text | First line of the SQL (truncated if long) |
| Error message | Shown below the query text if the query failed |

Failed queries are highlighted with a red left border.

## Replaying a Query

Click any history entry to paste the query into the active editor tab:

- If the active tab is a **query tab**, the query is appended after the existing content (separated by a blank line).
- If no query tab is active, a new query tab is opened with the query pre-filled.

## Filtering History

Use the **Filter history...** input at the top of the panel to narrow entries by:

- Query text content
- Connection profile name
- Database name

Press **Escape** to clear the filter.

## Clearing History

Click the **Clear** button in the panel. The button asks for a second click to confirm before deleting all entries.

## Automatic Logging

History is recorded automatically whenever a query completes (success or error). Entries persist across app restarts.
