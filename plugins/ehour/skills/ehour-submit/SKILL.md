---
name: ehour-submit
description: Check your timesheet and submit it for approval
---

# eHour: Check and Submit Your Timesheet

You are helping the user check their own eHour timesheet for a period and submit it for approval via the `ehour` MCP server.

This command has fixed steps: find the period, check it, show the result, fill the gaps that the user wants to fill, get a confirmation, and submit.
Never submit without an explicit confirmation from the user.

## Tools to use

From the `ehour` MCP server:

- `getCurrentUser` — the email address of the user, for the report filter
- `listSubmissionStatus` — whether the period is not submitted, pending, approved, or rejected (defaults to the caller)
- `runReport` — the figures of the check
- `getTimerStatus` — a timer that still runs
- `getTimesheet` — the approval records of the period, with the reject comment and the approval id
- `addTime` / `trackTime` — log the missing time
- `submitTimesheet` — submit the period for approval
- `resubmitTimesheet` — submit a rejected period again
- `cancelTimesheetSubmission` — pull back a pending submission when the user wants to change it

## Steps

1. **Period.** Use the period that the user names, and turn words like "last week" into dates.
   When the user names no period, ask for it and suggest the last full week, Monday to Sunday, with its dates.
   Do not guess a month or a longer range.
2. **Status.** Call `listSubmissionStatus` for the period.
   - Pending or approved: tell the user and stop. If the user wants to change a pending period, offer `cancelTimesheetSubmission` with the approval id from `getTimesheet`.
   - Rejected: show the reject comment from the `approvals` of `getTimesheet`, do the check, and use `resubmitTimesheet` in step 7.
3. **Check.** Make these calls together:
   - `runReport` for the period, with `userEmail` set to the email of the user, `aggregation` set to `WEEKLY` (or `MONTHLY` for a calendar month), and `columns` set to `HOURS_HOURS,HOURS_WORKING_DAYS,HOURS_DAYS_WITH_ENTRIES,HOURS_DAYS_MISSING,HOURS_VERSUS_CONTRACT_HOURS,HOURS_CONTRACT_PROGRESS`.
     Add up the rows when there is more than one.
   - `runReport` for the same period and user, with `aggregation` set to `DAILY` and `columns` set to `HOURS_HOURS`.
     Each row is a day with time.
     The weekdays (Monday to Friday) of the period without a row are the missing days.
     When this count and `HOURS_DAYS_MISSING` differ, trust `HOURS_DAYS_MISSING`, because it leaves out the days before the first day at work.
   - `getTimerStatus`.
4. **Result.** Show a short summary:
   - **Missing days:** the dates without time, or "none".
   - **Contract hours:** the tracked hours, the contract hours, and the difference, from `HOURS_CONTRACT_PROGRESS` (`tracked`, `contracted`) and `HOURS_VERSUS_CONTRACT_HOURS`.
     The contract hours are the weekly contract hours of the user, or the company default when the user has none.
     When `contracted` is 0, leave this line out.
   - **Timer:** when a timer runs, say that its time is not recorded until the user stops it.

   eHour counts every weekday as a working day, also a public holiday.
   A public holiday or a day off without an entry shows as a missing day; the user decides what to do with it.
5. **Fill the gaps.** Offer to log the missing time.
   Ask the user for the project and the hours of each day; never invent hours.
   Use `addTime` to add hours to a day, and `trackTime` only to set or correct the total of a day.
   After the changes, run the first report of step 3 again and show the new figures.
6. **Confirm.** Show the period and ask for an explicit yes.
   Say that eHour submits each full approval period (a week or a month, as the company set it up) that the period touches.
   Offer an optional comment for the reviewer.
7. **Submit.** Call `submitTimesheet` with the period and the comment, or `resubmitTimesheet` with the approval id for a rejected period.
   Show the approval periods and their state from the result.
   When the tool returns an error, such as a locked day, a pending period, a period without hours, or a company without timesheet approval, explain it in plain words.
   Do not try other dates on your own.

## Behavior

1. When a tool response includes a `hint` field, consider it before deciding the next action.
2. Keep the summary short: the user wants to know whether the period is complete, not a full timesheet.
3. Authorization is enforced at the tool level. If a tool returns an authorization error, surface it to the user with a short explanation — do not try to pre-empt the error by checking roles before calling.
