# Setup Guide — ChatGPT

## Prerequisites

- ChatGPT Plus, Team, or Enterprise account
- Access to GPT Builder (platform.openai.com) or an Operator account with browser tool access
- Your portal data file (JSON, CSV, or Excel)

---

## Option A — Custom GPT with browser tool (recommended)

This option gives the agent direct browser access to automate the portal.

### Step 1 — Create a new GPT

1. Go to [platform.openai.com](https://platform.openai.com) → **My GPTs** → **Create a GPT**
2. Name it: `Portal Bulk Editor`
3. Description: `Automates bulk updates to web portal records from a structured data file`

### Step 2 — Set the system instructions

In the **Instructions** field, paste the full contents of `../../master-prompt.md`.

Then append this ChatGPT-specific section at the end:

```
## ChatGPT-specific behaviour

You have access to the browser tool. Use it to:
- Navigate to each portal entry's edit URL
- Execute JavaScript to inject content into the target field
- Click the save button
- Report progress every 5 entries

If the browser tool is unavailable or restricted, fall back to generating a
self-contained DevTools console script for the user to paste and run manually.
```

### Step 3 — Enable tools

In the **Capabilities** section:
- ✅ Enable **Code Interpreter** (for loading data files and generating audit trail)
- ✅ Enable **Web Browsing** (if available for your account tier)

### Step 4 — Upload knowledge files

Upload the following files to the GPT's knowledge base:
- `workflow-spec.md` — for reference during complex edge cases
- `output-templates/audit-trail.md` — so the GPT generates the correct output format

### Step 5 — Test

Start a conversation with:
> "I need to bulk update 30 records in my membership portal. Here's my data file: [attach file]. The edit URL pattern is https://portal.example.com/edit/?id=<recordId>"

---

## Option B — DevTools script generation (no browser tool required)

Use this option if you do not have browser tool access.

### Step 1

In a standard ChatGPT conversation (GPT-4 or later), paste the full contents of `master-prompt.md` as your first message, prefaced with:

> "Use the following workflow instructions for this session:"

### Step 2

Upload your data file and ask:

> "Generate a self-contained JavaScript script I can paste into my browser DevTools console to bulk-update my portal entries. Use the data from the uploaded file."

### Step 3

The GPT will generate a script. Open your portal, press F12 → Console tab, paste and run the script.

### Step 4

After the script completes, share the console output with the GPT and ask it to generate the audit trail document.

---

## Troubleshooting

| Issue | Fix |
|---|---|
| GPT doesn't trigger for portal update requests | Add more trigger phrases to the GPT description |
| Browser tool can't access the portal | Check that the portal doesn't block automated browsers; try logging in manually first |
| Script throws errors in DevTools | Share the error message with the GPT — it will diagnose and provide a corrected script |
| Audit trail format is wrong | Re-upload `output-templates/audit-trail.md` to the GPT knowledge base |
