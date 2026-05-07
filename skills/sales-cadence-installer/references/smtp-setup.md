# Gmail App Password Setup

The morning outreach sends a daily summary email to you via Gmail SMTP. Gmail requires an **App Password** for SMTP — not your normal Google password. This works whether you have a personal Gmail or a Google Workspace account.

## Prerequisites

- 2-Step Verification must be enabled on your Google account. App Passwords are only available when 2-Step is on.
  - Check: https://myaccount.google.com/security
  - If "2-Step Verification" is OFF, turn it on first.

## Create an App Password

1. Go to https://myaccount.google.com/apppasswords
2. (If you can't access that page, your Workspace admin may have disabled App Passwords. Ask them to enable it for your account.)
3. Under **App name**, type `Sales Cadence`.
4. Click **Create**.
5. Google shows a 16-character password like `abcd efgh ijkl mnop`. Copy it now — you won't be able to see it again.

## Save the Password

```bash
mkdir -p ~/.claude/sales-pipeline
cat > ~/.claude/sales-pipeline/smtp.json <<'EOF'
{
  "email": "your-email@example.com",
  "gmail_app_password": "abcd efgh ijkl mnop"
}
EOF
chmod 600 ~/.claude/sales-pipeline/smtp.json
```

Replace `your-email@example.com` and `abcd efgh ijkl mnop` with your actual values. Keep the spaces in the app password — Google generates them with spaces and Gmail accepts both formats.

## Verify

```bash
python3 <<'PY'
import json, os, smtplib, ssl
cfg = json.load(open(os.path.expanduser('~/.claude/sales-pipeline/smtp.json')))
ctx = ssl.create_default_context()
with smtplib.SMTP_SSL('smtp.gmail.com', 465, context=ctx) as s:
    s.login(cfg['email'], cfg['gmail_app_password'])
    print('SMTP login OK')
PY
```

If it prints `SMTP login OK`, you're set. If you get `(535, b'... Username and Password not accepted')`, the password is wrong or 2-Step isn't on.

## Rotate the Password

App passwords don't expire, but you can revoke and recreate at any time:
1. https://myaccount.google.com/apppasswords
2. Click the trash icon next to the old `Sales Cadence` entry
3. Create a new one and update `smtp.json`
