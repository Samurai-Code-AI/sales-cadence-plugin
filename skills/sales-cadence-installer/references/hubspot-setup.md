# HubSpot Private App Setup

The sales cadence reads and writes HubSpot via a **Private App access token**. Private apps replace the older API key system. Each token is scoped to one HubSpot account.

## Steps

1. Sign in to HubSpot as an account admin.
2. In the upper right, click the gear icon → **Settings**.
3. In the left sidebar, go to **Integrations → Private Apps**.
4. Click **Create a private app**.
5. On the **Basic Info** tab:
   - Name: `Sales Cadence`
   - Description: `Read/write contacts, companies, deals, notes, and engagements for the daily sales cadence.`
6. On the **Scopes** tab, enable these scopes (CRM section):
   - `crm.objects.contacts.read`
   - `crm.objects.contacts.write`
   - `crm.objects.companies.read`
   - `crm.objects.companies.write`
   - `crm.objects.deals.read`
   - `crm.objects.deals.write`
   - `crm.schemas.deals.read`
   - `crm.objects.notes.read` (if present in your portal — some portals list this under Engagements)
   - `crm.objects.notes.write`
   - Engagements: read + write (for emails, meetings, calls, tasks)
7. Click **Create app**, then **Continue creating** to confirm.
8. On the resulting screen, click **Show token** and copy the value.

## Save the Token

Open a terminal and write the token to disk. Replace `YOUR_TOKEN_HERE` with the value you just copied:

```bash
mkdir -p ~/.claude/sales-pipeline
cat > ~/.claude/sales-pipeline/hubspot.json <<'EOF'
{
  "access_token": "YOUR_TOKEN_HERE"
}
EOF
chmod 600 ~/.claude/sales-pipeline/hubspot.json
```

The `chmod 600` makes the file readable only by you.

## Verify

```bash
TOKEN=$(python3 -c "import json,os; print(json.load(open(os.path.expanduser('~/.claude/sales-pipeline/hubspot.json')))['access_token'])")
curl -s -H "Authorization: Bearer $TOKEN" "https://api.hubapi.com/integrations/v1/me"
```

You should see your portal info as JSON. If you get `401 Unauthorized`, the token is wrong or doesn't have the scopes set above.

## Token Rotation

Private app tokens don't expire by default, but you can rotate them at any time:
1. Settings → Integrations → Private Apps → click your app
2. **Auth** tab → **Rotate token**
3. Update `~/.claude/sales-pipeline/hubspot.json` with the new value

## What This Token Can Do (and Can't)

**Can:**
- Read and write contacts, companies, deals, notes, engagements
- Look up pipelines and deal stages

**Can't:**
- Send marketing emails or trigger workflows (those require Marketing Hub features and different scopes)
- Touch Service Hub tickets
- Read other portals' data
