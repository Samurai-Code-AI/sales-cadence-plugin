# Google Tasks Fallback for Reminders

When Apple Reminders (`remindctl`) isn't available — Linux/Windows machines, or Mac users who don't want Reminders — the cadence falls back to **Google Tasks** via the `gws` CLI.

## Prerequisites

- `gws` installed and authenticated for your Google account.
- Google Tasks scope enabled in your `gws` install. Check with:

```bash
gws tasks tasklists list
```

If you see a list of tasklists (or an empty array), you're good. If you get a scope error, re-run `gws auth` with the `tasks` scope included.

## Common Operations

**List all tasklists** (find the "Sales" one):
```bash
gws tasks tasklists list
```

**Create the "Sales" tasklist** (one-time):
```bash
gws tasks tasklists insert --params '{"requestBody": {"title": "Sales"}}'
```

The response includes the tasklist `id` — save it. The cadence stores this in `state.json` under `crm_meta.sales_tasklist_id`.

**List today's and overdue tasks:**
```bash
gws tasks tasks list --params '{"tasklist": "TASKLIST_ID", "showCompleted": false, "dueMax": "2026-05-07T23:59:59Z"}'
```

**Create a task:**
```bash
gws tasks tasks insert --params '{"tasklist": "TASKLIST_ID", "requestBody": {"title": "Send proposal to Acme - Jane Doe", "due": "2026-05-09T17:00:00Z", "notes": "Follow-up on the pricing question from yesterday"}}'
```

**Mark a task complete:**
```bash
gws tasks tasks patch --params '{"tasklist": "TASKLIST_ID", "task": "TASK_ID", "requestBody": {"status": "completed"}}'
```

**Update a task's due date:**
```bash
gws tasks tasks patch --params '{"tasklist": "TASKLIST_ID", "task": "TASK_ID", "requestBody": {"due": "2026-05-12T17:00:00Z"}}'
```

## Caveats

- Google Tasks doesn't support priority natively. The cadence puts priority indicators in the title (e.g. `[HIGH] Send proposal to Acme`).
- Time-of-day on a `due` field is ignored by Google Tasks UI (it shows date only). The cadence still respects time internally for sorting.
- Tasks list views in Gmail and Calendar surface this list — the user can complete tasks from any of those interfaces.

## Switching Between Reminder Tools

If you set up the cadence with `remindctl` and want to switch to Google Tasks (or vice versa), edit the rendered `sales-evening-recap` and `sales-morning-outreach` scheduled tasks. The reminder blocks are isolated — search for `## Step 6: Check Reminders` (evening) or `## Step 1: Check Reminders` (morning) and replace those blocks. Update the bash command rule at the top of each routine too.

Or just re-run the installer skill — it'll regenerate everything.
