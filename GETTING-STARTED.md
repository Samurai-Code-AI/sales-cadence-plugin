# Getting Started with Sales Cadence

A guided setup for the two-routine sales workflow: an interactive **evening recap** and an autonomous **morning outreach**. Once installed, you spend 5-10 minutes in conversation with your AI sales assistant in the evening, and wake up to a draft queue + pipeline summary in the morning.

This guide walks you through the full setup. Plan **30-45 minutes** for a clean run, including the time to create the API tokens.

---

## What you're getting

After setup, this runs every day:

**Evening (interactive, ~5-10 min):**
You and the assistant walk through every lead with activity that day. You give verbal updates ("they're going cold", "I should call them Friday", "she liked the pricing"). The assistant files everything into HubSpot and sets reminders for any concrete tasks.

**Morning (autonomous, runs while you sleep):**
The assistant reads your CRM (now enriched with last night's context), drafts Challenger-style follow-ups in your voice, suggests calls/texts where appropriate, and emails you a complete pipeline summary with intent signals and what needs your personal attention.

The assistant **never sends emails to prospects** — it only saves drafts to your Gmail Drafts folder. The only email it sends is the daily summary, which goes to you.

---

## Before you start — checklist

You'll need:

- [ ] **Claude Code** installed and working
- [ ] A **HubSpot account** where you have admin permission (needed to create a Private App)
- [ ] **Gmail** (personal or Workspace) with 2-Step Verification enabled
- [ ] The **`gws` CLI** (Google Workspace command-line tool) installed and authenticated for Gmail, Calendar, and Drive
- [ ] **macOS** if you want to use Apple Reminders for action items (optional — Google Tasks works on any OS)

If you don't have `gws` set up yet, install it first. The cadence reads Gmail, Calendar, and Drive through it — without it, nothing works.

---

## Step 1 — Install the plugin

Open Claude Code and run these two commands:

```
/plugin marketplace add <PASTE-REPO-URL-HERE>
/plugin install sales-cadence@samurai-code
```

Claude Code will pull the plugin and make the installer skill available.

---

## Step 2 — Have these ready

Before you start the installer, get these in front of you so you're not scrambling mid-interview:

### A. HubSpot Private App access token

1. Sign in to HubSpot as an admin
2. Settings → Integrations → **Private Apps** → **Create a private app**
3. Name it `Sales Cadence`
4. Under **Scopes**, enable these (CRM section):
   - `crm.objects.contacts.read`, `crm.objects.contacts.write`
   - `crm.objects.companies.read`, `crm.objects.companies.write`
   - `crm.objects.deals.read`, `crm.objects.deals.write`
   - `crm.schemas.deals.read`
   - `crm.objects.notes.read`, `crm.objects.notes.write`
   - Engagements: read + write
5. Click **Create app**, then **Show token** and copy it
6. Save the token to disk — paste this into your terminal (replace the placeholder):

```bash
mkdir -p ~/.claude/sales-pipeline
cat > ~/.claude/sales-pipeline/hubspot.json <<'EOF'
{"access_token": "PASTE-YOUR-TOKEN-HERE"}
EOF
chmod 600 ~/.claude/sales-pipeline/hubspot.json
```

### B. Gmail App Password

Gmail SMTP needs an **App Password**, not your regular password. (This works whether you have a personal Gmail or a Google Workspace account.)

1. Go to https://myaccount.google.com/apppasswords
2. If 2-Step Verification is off, enable it first at https://myaccount.google.com/security
3. App name: `Sales Cadence` → **Create**
4. Copy the 16-character password Google shows you
5. Save it to disk:

```bash
cat > ~/.claude/sales-pipeline/smtp.json <<'EOF'
{"email": "your-email@example.com", "gmail_app_password": "abcd efgh ijkl mnop"}
EOF
chmod 600 ~/.claude/sales-pipeline/smtp.json
```

Replace the email and password with your actual values. Keep the spaces in the password.

### C. Three of your own sales emails

Find three real sales emails you've sent that sound like *you* at your most authentic — cold outreach, follow-ups, replies to warm intros, anything. The installer learns your voice from these. Don't sanitize them.

Have them ready to paste.

---

## Step 3 — Run the installer

In Claude Code, just say:

> install sales cadence

The installer asks ~25 questions across 11 sections. Answer naturally — it's a conversation, not a form. Here's what to expect:

| Section | What it asks |
|---|---|
| A. Identity | Your name, email, phone |
| B. Company | Company name, domain, one-line description |
| C. Schedule | Timezone, when morning + evening should run |
| D. CRM | Confirms your HubSpot token is in place |
| E. SMTP | Confirms your Gmail app password is in place |
| F. Reminders | Apple Reminders / Google Tasks / skip — pick one |
| G. Meeting notes | Granola / Drive only / skip — pick one |
| H. Brand voice | ~10 questions about your brand: positioning, taglines, cardinal rules, banned words, examples |
| I. Personal voice | Paste 3 of your own sales emails — voice gets extracted |
| J. Internal team filter | Email addresses to filter out of sales discovery |
| K. Confirm + build | Reviews everything and creates the artifacts |

The brand voice section is the longest (~10 minutes if you take it seriously) — it's worth it. The output is a permanent skill that enforces your brand on every email the assistant drafts.

When it finishes, the installer offers to run the evening recap once in **dry-run mode** so you can see it work without anything writing to HubSpot or sending email. Take it up on that.

---

## Step 4 — What gets created

After install, your `~/.claude/` looks like this:

```
~/.claude/
├── skills/
│   ├── hubspot-crm/SKILL.md            # CRM read/write via HubSpot API
│   ├── <your-company>-brand/SKILL.md   # your brand voice rules
│   └── talk-like-<your-name>/SKILL.md  # your personal sales voice
├── scheduled-tasks/                     # the two routines
│   ├── sales-evening-recap/
│   └── sales-morning-outreach/
└── sales-pipeline/
    ├── state.json                       # pipeline state (your leads, history)
    ├── smtp.json                        # Gmail app password (you wrote earlier)
    └── hubspot.json                     # HubSpot token (you wrote earlier)
```

Your personalized skills are real Claude Code skills — you can invoke any of them by mentioning them. The brand-voice and personal-voice skills auto-trigger when you write customer-facing content, not just inside the cadence.

---

## What happens next (the daily rhythm)

**Evening — at the time you picked:**
The evening recap fires. You get a notification or a session prompt depending on how Claude Code is configured. Spend 5-10 minutes going through your leads. The assistant captures everything into HubSpot.

**Morning — at the time you picked:**
The morning outreach fires autonomously. By the time you check email, you have:
- Drafts queued in your Gmail Drafts folder (review and send manually)
- A summary email with pipeline status, intent signals, and "needs your personal attention" leads

**Anytime:**
- Talk to the assistant about any lead and it'll use your skills to write/research/draft
- The brand and voice skills auto-trigger whenever you write prospect-facing content

---

## Customizing after install

Each generated artifact is a regular file or scheduled task — edit it directly.

| Want to... | Edit... |
|---|---|
| Tweak brand rules | `~/.claude/skills/<your-company>-brand/SKILL.md` |
| Tighten or loosen voice | `~/.claude/skills/talk-like-<your-name>/SKILL.md` |
| Change run times | The scheduled tasks (in Claude Code: list scheduled tasks, then update) |
| Switch reminder tool | Re-run the installer — it's idempotent and won't overwrite your pipeline state |
| Add a CRM operation | `~/.claude/skills/hubspot-crm/SKILL.md` |

If you want a fundamentally different workflow shape — single daily run, weekly review instead of daily, inbox-triggered, etc. — see [`references/alternative-workflow.md`](skills/sales-cadence-installer/references/alternative-workflow.md) inside the plugin folder for the variant patterns and how to adapt.

---

## Troubleshooting

### "The installer says my HubSpot token is missing but I created it"
The file path matters: it must be exactly `~/.claude/sales-pipeline/hubspot.json` and the JSON must have the field `access_token`. Run this to verify:
```bash
python3 -c "import json,os; print(json.load(open(os.path.expanduser('~/.claude/sales-pipeline/hubspot.json'))).get('access_token','MISSING')[:8] + '...')"
```
You should see the first 8 characters of your token. If you see `MISSING` or a path error, redo the file.

### "SMTP login fails"
Gmail's 2-Step Verification must be ON before you can create an App Password. If it was off when you created the password, the password won't work. Turn 2-Step on, then create a fresh App Password.

### "The morning summary email never arrives"
1. Check your spam folder — first-time SMTP from a new app sometimes lands there
2. Verify the SMTP file:
   ```bash
   python3 -c "import json,os; d=json.load(open(os.path.expanduser('~/.claude/sales-pipeline/smtp.json'))); print('email:', d['email']); print('password length:', len(d['gmail_app_password']))"
   ```
   Password length should be 16 or 19 (with spaces). If it's something else, regenerate.

### "Drafts have AI-sounding language despite the voice skill"
The voice skill works best with strong negative examples. Edit `~/.claude/skills/talk-like-<your-name>/SKILL.md` and add to the "Vocabulary {{name}} does NOT use" section any specific words you've seen sneak in. Re-run a single morning task to test.

### "The evening recap never triggers"
Check that the scheduled task exists. In Claude Code:
> list my scheduled tasks

You should see `sales-evening-recap` and `sales-morning-outreach`. If they're not there, the scheduled-tasks MCP wasn't available during install — re-run the installer.

### "I want to start fresh"
Delete `~/.claude/sales-pipeline/state.json` and re-run the installer. (Keep `smtp.json` and `hubspot.json` — those don't change.) The cadence will rediscover leads from your sent folder over the next few days.

---

## Privacy & security notes

- All credentials stay on your local disk. Nothing is sent anywhere except the services you've authorized (HubSpot, Gmail, Drive, Calendar).
- The two `~/.claude/sales-pipeline/*.json` files have `chmod 600` — readable only by you.
- The cadence **never sends email to prospects**. Drafts only.
- The summary email goes to you and only you.
- If you ever want to revoke access: revoke the HubSpot Private App in HubSpot settings, and revoke the Gmail App Password at https://myaccount.google.com/apppasswords.

---

## Questions

For anything not covered here, the plugin's [README.md](README.md) has the technical reference. The reference docs inside the plugin (under `skills/sales-cadence-installer/references/`) cover specific topics in detail:

- `hubspot-setup.md` — full HubSpot Private App walkthrough
- `smtp-setup.md` — full Gmail App Password walkthrough
- `fallback-google.md` — Google Tasks reference
- `meeting-notes-blocks.md` — meeting-notes integration options
- `alternative-workflow.md` — workflow variants if the default doesn't fit

If something's still unclear after reading those, reach out to whoever shared this plugin with you.
