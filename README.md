# eHour for Claude Code

A Claude Code plugin that adds eHour time tracking, project management, and team administration to your AI coding assistant. Authorize once, then drive eHour through natural language.

## What you get

Six slash commands that act as entry points into the eHour MCP server:

- **`/ehour-log`** — log time, review your timesheet, control the stopwatch timer
- **`/ehour-submit`** — check a week for missing days and your contract hours, then submit it for approval
- **`/ehour-review`** — review the timesheets that wait for your approval, then approve or reject them
- **`/ehour-reports`** — hours by project, client, user or team, saved reports and who has not submitted a timesheet
- **`/ehour-projects`** — create and manage clients, projects, tasks, and assignments in bulk
- **`/ehour-users`** — invite users, organize teams, manage memberships in bulk

The slash commands do not pre-fill parameters. `/ehour-submit` and `/ehour-review` are the two commands with fixed steps. `/ehour-submit` checks the period, asks you to confirm and then submits. `/ehour-review` lists the timesheets to review, asks what you want to do and asks you to confirm a decision on several timesheets. The other commands set context for Claude and let you drive the conversation in any phrasing. Role-based access is enforced at the eHour server, not at the command level — every user sees every command, but only operations your role permits will succeed.

## Install

```
/plugin marketplace add eHour/ehour-claude-plugin
/plugin install ehour@ehour-plugins
```

Verify that the six commands appear in your Claude Code slash-command autocomplete: type `/ehour` and look for them. Claude Code shows each one with the plugin name in front, for example `/ehour:ehour-log`. If they don't appear immediately, restart Claude Code.

## Authentication

The plugin adds the eHour MCP server as `plugin:ehour:ehour`. Run `/mcp`, select `plugin:ehour:ehour` and choose **Authenticate**. Your browser opens eHour's OAuth2 consent screen. Sign in, approve the requested scopes, and Claude Code stores an access token. Later sessions reuse the token until it expires.

If your token expires, authenticate again from `/mcp`. You do not need to re-install the plugin.

## Data and privacy

The plugin holds no code of its own. It registers the eHour MCP server at `https://ehourapp.com/mcp` and adds six skills.
Claude Code sends each eHour tool call, with the data that the call needs, to that server over HTTPS.
eHour reads and writes only the data of your own eHour account, within the scopes that you approve on the consent page.
eHour handles that data as its [privacy policy](https://ehour.com/legal/privacy-policy/) describes.

## Slash command reference

| Command | Description | Domain |
|---|---|---|
| `/ehour-log` | Log time and manage your timesheet | Timesheet, stopwatch timer, assignments |
| `/ehour-submit` | Check your timesheet and submit it for approval | Missing days, contract hours, timesheet approval |
| `/ehour-review` | Review the timesheets that wait for your approval | Timesheets to review, approve, reject |
| `/ehour-reports` | Report on tracked time and timesheet status | Reports, saved reports, submission status |
| `/ehour-projects` | Manage projects, clients, tasks, and assignments | Clients, projects, tasks, assignments |
| `/ehour-users` | Manage users, teams, and memberships | Users, teams, team memberships |

### `/ehour-log`

Entry point for time tracking. Start a conversation about logging time, checking today's entries, or controlling the stopwatch timer.

Example prompts:

- `/ehour-log what did I track today?`
- `/ehour-log log 3 hours on the API refactor`
- `/ehour-log start a timer for project X`
- `/ehour-log stop the timer and log it`

### `/ehour-submit`

Checks a period of your own timesheet before you submit it for approval. It lists the weekdays without time, compares your tracked hours with your contract hours and warns about a timer that still runs. It can log the missing time with you, and it submits only after you confirm.

Example prompts:

- `/ehour-submit last week`
- `/ehour-submit check November and submit it`

Your company must use timesheet approval in eHour. eHour counts every weekday as a working day, so a public holiday without an entry shows as a missing day.

### `/ehour-review`

Lists the timesheets that wait for your approval, with the time tracker, the period, the hours against the contract hours, and the comment. You approve all of them, choose some, or go through them one at a time. For two or more timesheets it asks you to confirm before it changes anything. When you reject, it asks for a reason, which is optional, and never writes one for you.

Example prompts:

- `/ehour-review`
- `/ehour-review show me the timesheets of last month`

Your company must use timesheet approval in eHour. You see only the timesheets that you can approve or reject on the Approval page.

### `/ehour-reports`

Entry point for reports on tracked time. Ask for hours by project, client, user or team, run a saved report by name, or find out who has not submitted a timesheet.

Example prompts:

- `/ehour-reports how many billable hours did we track for Acme last month, by project?`
- `/ehour-reports run the Missing Timesheets report`
- `/ehour-reports who has not submitted their timesheet for last week?`

You see the hours that your role allows: your own hours, or the hours of the users and projects that you manage.

### `/ehour-projects`

Entry point for project, client, task, and assignment management. Best for bulk work like setting up a new client, assigning several people to a project, or restructuring tasks.

Example prompts:

- `/ehour-projects create client Acme with projects Website Redesign and Mobile App`
- `/ehour-projects assign Alice, Bob, and Carol to the Website Redesign project`
- `/ehour-projects list my active projects`
- `/ehour-projects rename project "Mobile App" to "iOS and Android App"`

Requires roles that grant `ehour:projects:write` scope (Admin, Manager, Project Manager, or Client Manager).

### `/ehour-users`

Entry point for user and team management. Best for onboarding, team restructuring, and bulk user operations.

Example prompts:

- `/ehour-users invite alice@example.com as a consultant`
- `/ehour-users create team "Mobile" and add Alice, Bob, Carol`
- `/ehour-users list everyone on my team`
- `/ehour-users archive inactive contractors`

Creating, changing or archiving a user requires the Admin or Manager role. A Team Manager can change the teams that they manage and their members.

## Troubleshooting

**The slash commands do not appear after install.** Restart Claude Code (close and reopen). Verify with `/plugin` that `ehour@ehour-plugins` is listed and enabled.

**Tool calls fail with an authorization error.** Confirm your eHour role grants the required scope (see command reference above). Your eHour administrator can adjust your roles.

**OAuth browser window does not open.** Ensure your default browser is configured and no firewall is blocking `ehourapp.com`.

**Tools return "no active assignment found".** You need at least one active project assignment in eHour before you can log time. Ask your manager or use `/ehour-projects` if you have the right role.

## License

MIT — see `LICENSE`.
