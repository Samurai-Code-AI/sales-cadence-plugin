# Meeting-Notes Source Blocks

These are the pre-rendered options for `{{MEETING_NOTES_BLOCK}}` in `evening-recap.md.tmpl`. Pick one based on the user's choice in Section G of the interview.

---

## Option A — Granola

```markdown
Granola is the primary source for meeting notes — always check it before asking {{USER_FIRST_NAME}} to recap a meeting manually.

**Query for today's meetings via the Granola MCP:**
```
list_meetings(time_range: "today")
```

If that returns nothing, also try:
```
list_meetings(time_range: "this_week")
```
and filter to meetings with a date matching today.

**For each meeting returned:**
1. Check if the meeting title or attendees match any tracked lead in state.json (by company name, person name, or email domain)
2. If a match is found, call:
```
get_meetings(meeting_ids: ["MEETING_ID"])
```
This returns the full transcript and AI summary. Extract:
- Key discussion points and outcomes
- Next steps mentioned in the meeting
- Any commitments made (by {{USER_FIRST_NAME}} or the prospect)
- New stakeholders introduced
- Competitor mentions, budget signals, timeline signals
- Overall meeting sentiment / intent level update

**Store Granola notes per lead:**
- Pre-populate the recap block for that lead with the Granola summary so you can present it to {{USER_FIRST_NAME}} during Step 7
- File as a CRM note via the {{CRM_NAME}} skill (note body: "Granola meeting notes [DATE]: [summary]")
- Log as a CRM `meeting` activity via the {{CRM_NAME}} skill

**When presenting a Granola-sourced meeting in Step 7**, use this block instead of asking {{USER_FIRST_NAME}} what happened:

```
---
[COMPANY] ([PROSPECT NAME])
Stage: [stage] | Intent: [level]
You had a [meeting type] today. Granola notes:

"[2-3 sentence summary from Granola]"

Next steps mentioned: [list]

Does this look right? Anything to add?
```

**If no Granola meeting found for a calendar meeting:** Fall back to asking {{USER_FIRST_NAME}} directly.

**Error handling:** If Granola MCP is unavailable or returns no results, skip silently and note "No Granola data" in the recap for any meetings that needed it.
```

---

## Option B — Google Drive Only

```markdown
For each calendar meeting today that involves a tracked lead, search Drive for related notes:

```bash
gws drive files list --params '{"q": "(name contains '\''COMPANY_NAME'\'' or name contains '\''PROSPECT_NAME'\'') and modifiedTime > '\''TODAY_START_ISO'\''", "pageSize": 5, "fields": "files(id,name,mimeType,modifiedTime)", "orderBy": "modifiedTime desc"}'
```

For each match, export the content:

```bash
gws drive files export --params '{"fileId": "FILE_ID", "mimeType": "text/plain"}'
```

Extract:
- Key discussion points
- Next steps
- Commitments made
- New stakeholders introduced
- Competitor / budget / timeline signals

File a CRM note with the summary via the {{CRM_NAME}} skill, and log a `meeting` activity.

**If no doc found**, fall back to asking {{USER_FIRST_NAME}} directly during Step 7.
```

---

## Option C — Skip Meeting Notes

```markdown
Meeting-notes auto-fetch is disabled for this user. For each calendar meeting today that involves a tracked lead, ask {{USER_FIRST_NAME}} directly during Step 7c: "How did the meeting with [NAME] go? Any next steps?"

File their verbal answer as a CRM note via the {{CRM_NAME}} skill, and log a `meeting` activity using the answer as the activity body.
```
