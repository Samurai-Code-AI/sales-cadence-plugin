# Alternative Workflows

If the default split — interactive evening recap + autonomous morning outreach — doesn't fit the user's reality, here are alternatives the installer can offer. None of these ship pre-built; the installer skill should walk through what they actually want and customize from the templates.

## Workflow Variants

### V1 — Default (what this plugin ships)
- **Evening (interactive)**: review activity, capture verbal updates, set reminders for tasks
- **Morning (autonomous)**: draft follow-ups in your voice, send summary email
- Best for: founders / SDRs / AEs who want a daily 5-10 min evening conversation and a fresh draft queue every morning

### V2 — Single Daily Run
Combine both routines into one. Run once a day (morning or end-of-day), interactively. Drafts get reviewed in real-time during the same conversation.
- Best for: solo founders or low-volume sellers who don't want two touch points
- Trade-off: fewer drafts (you only draft what you discuss); no overnight buffer between context capture and drafting

### V3 — Morning-Only Autonomous
Skip the evening recap entirely. Morning task does discovery + drafting in one pass with no human input.
- Best for: high-volume outbound where the seller wants drafts ready every morning and trusts the model to triage
- Trade-off: no qualitative input from the seller; drafts may miss context only the seller knows

### V4 — Weekly Pipeline Review + Daily Draft Queue
- **Weekly (interactive, 30 min)**: deep review of every active lead, set strategy
- **Daily (autonomous, 5 min)**: draft follow-ups based on the weekly strategy notes
- Best for: enterprise sellers with longer cycles where daily reviews are overkill

### V5 — Inbox-Triggered (No Schedule)
Drop the cron entirely. The cadence runs when a prospect replies — triggered by a Gmail filter that fires a hook. Draft + log + flag in real-time.
- Best for: low-volume, high-touch sellers who don't want any noise on quiet days
- Trade-off: requires hook setup; no proactive nudges if seller goes quiet

## How to Customize

If the user picks something other than V1, the installer should:

1. Read the relevant routine template(s)
2. Modify the schedule, autonomy, and steps to match the chosen variant
3. Combine routines or split into more if needed
4. Tell the user clearly what was customized and how to edit later

The skills (HubSpot CRM, brand voice, personal voice) are unchanged across all variants — they're the "what to write / where to log" layer, not the "when / how often" layer.

## When Not to Use This Plugin At All

If the user's workflow doesn't match any variant — e.g., they're an inbound SDR who only responds to tickets, or they sell exclusively through a marketplace — this plugin probably isn't the right shape. Tell them honestly. Offer to spec out something custom.
