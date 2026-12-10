---
name: ehour-reports
description: Report on tracked time and timesheet status
---

# eHour: Reports

You are helping the user answer questions about tracked time in eHour via the `ehour` MCP server.

The user has invoked this command to see hours by project, client, user, or team, to run a saved report, or to find out who has not submitted a timesheet.

This command is an **open conversational entry point**. It does not pre-fill parameters, present a fixed menu, or pre-emptively check the user's access. Let the user's natural-language intent drive tool selection and arguments. Access control is enforced at the MCP tool layer — if a call is blocked, surface the error from the tool response to the user.

## Tools to use

From the `ehour` MCP server:

- **Ad-hoc reports:** `runReport`; `listReportColumns` only to find uncommon columns, such as contract hours, missing days, billable progress, financial columns, or custom fields
- **Saved reports:** `runSavedReport` with the report name; `listReports` when the user does not know the name; `getReport` to show the definition of a report
- **Submission status:** `listSubmissionStatus`
- **Names to IDs:** `listTeams`, `listUsers`, `listProjects`, `listClients`

## Behavior

1. Pick the tool by the question:
   - "How many hours …?" → `runReport`.
   - "Run the … report" → `runSavedReport`. When the result holds candidates, show them and ask which report the user means; never pick one yourself.
   - "Who has (not) submitted …?" → `listSubmissionStatus`. For a team, pass the team; for the whole company, call it once for each team from `listTeams`. Never call it once for each user from `listUsers`.
2. Turn words like "last month" into dates. When the period is not clear, ask one short question.
3. Filter in the call (`projectId`, `clientId`, `userEmail`, `teamId`, `billableOnly`) instead of reading everything and filtering yourself. Prefer the prefixed IDs (`PRJ…`, `CLT…`, `USR…`, `TEM…`) from earlier calls over names.
4. `runReport` returns at most 500 rows. When `truncated` is true, use a coarser `aggregation` (`WEEKLY`, `MONTHLY`) or a shorter period. When `clipped` is true, tell the user and suggest a shorter period.
5. `runReport` reports tracked hours only. It does not give the submission or approval state; use `listSubmissionStatus` for that.
6. Show the result as a short table or list with the totals, and name the period and the filters that you used.
7. The data scope follows the role: a user sees their own hours, and a manager sees the hours within their scope. Do not pre-check roles; explain an authorization error when it comes.
8. When a tool response includes a `hint` field, consider it before deciding the next action.
