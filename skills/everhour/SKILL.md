---
name: everhour
description: Log time to Everhour for GitHub issues. Use when the user asks to track, log, or add time to an issue or task.
---

# Everhour Time Tracking

Log time against GitHub issues through the executor MCP `everhour` integration. Don't use a local script, curl, or an API key.

Before using `execute`, read executor's `skills({ name: "execute" })` documentation. The tools live under `tools.everhour.user.personalEverhour.*`. Inspect a schema with `tools.describe.tool({ path })` if it's unclear. Write tools pause for approval. When the user asked for the write, resume with `accept`.

Ashley's Everhour user ID: `983933`

## Task ID

Everhour identifies GitHub issues as `gh:<github_issue_id>`, which uses the numeric GitHub issue ID, not the issue number. Look it up in Everhour directly:

```ts
const r = await tools.everhour.user.personalEverhour.everhour_search_tasks({ query: "<issue-number>" });
// r.data.content[0].text is a JSON array; pick the task whose url is
// https://github.com/<owner>/<repo>/issues/<issue-number>, and use its id
```

Executor's GitHub `issue_read` doesn't return the numeric issue ID, so don't use it for this.

## Tools

Time is in **seconds**. 1 hour = 3600, 30 min = 1800, 15 min = 900. The minimum is 60.

| Intent | Tool |
|---|---|
| Add time | `everhour_log_time({ task_id, time, date?, comment? })` |
| Change an existing entry | `everhour_update_time_entry({ time_entry_id, time?, date?, comment? })` |
| Delete an entry | `everhour_delete_time_entry({ time_entry_id })` |
| Look up a task | `everhour_get_task({ task_id })` |
| Timers | `everhour_start_timer({ task_id })`, `everhour_stop_timer({})`, `everhour_get_current_timer({})` |
| Review logged time | `everhour_get_my_timesheet({ week })`, `everhour_get_user_time({ from, to })` |

## Workflow

1. Get the GitHub issue number from context (e.g., issue #591).
2. Find the Everhour task ID with `everhour_search_tasks` as described above.
3. Use the date the user gives. If they don't give one, use today in Central Time (`TZ=America/Chicago date +%F`) without asking for confirmation.
4. If an entry for that task and date already exists (e.g. from a timer), update it with `everhour_update_time_entry` rather than adding a second one. Otherwise use `everhour_log_time`.
5. Confirm what was logged.

## Notes

- Don't start a timer for work that's already finished; log the time instead.
- Always round time up to the nearest 15 minutes unless Ashley says otherwise.
- When switching timers, stop the running one, round its time entry with `everhour_update_time_entry`, then start the new one.
- Time is always logged under Ashley's account (user 983933).
