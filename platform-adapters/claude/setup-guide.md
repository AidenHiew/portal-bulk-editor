# Setup Guide — Claude

## Prerequisites

- Claude.ai Pro, Team, or Enterprise account (for Projects access)
- Claude browser extension installed in Chrome (for browser automation)
- Your portal data file (JSON, CSV, or Excel)

---

## Step 1 — Create a Claude Project

1. Go to [claude.ai](https://claude.ai) → **Projects** → **New Project**
2. Name: `Portal Bulk Editor`
3. Description: `Automates bulk updates to web portal records from a structured data file`

---

## Step 2 — Add project instructions

1. In the project, click **Edit project instructions**
2. Paste the full contents of `project-instructions.md` (this adapter folder)
3. Save

---

## Step 3 — Upload knowledge files

Follow the guidance in `project-knowledge-guide.md` to upload:
- `master-prompt.md`
- `workflow-spec.md`
- `output-templates/audit-trail.md` (rename to `audit-trail.md`)
- `output-templates/progress-report.md` (rename to `progress-report.md`)

---

## Step 4 — Set up the workspace folder

In a conversation, tell Claude:
> "My workspace folder for this project is: C:\Users\[username]\[path-to-your-folder]"

Claude will save all output files (audit trail, data exports) to this folder.

---

## Step 5 — Connect Chrome

1. Install the Claude browser extension from the Chrome Web Store
2. Open Chrome to the portal you want to update and log in
3. In your Claude conversation, Claude will use `tabs_context_mcp` to detect connected tabs

---

## Step 6 — Trigger the workflow

Start a conversation with:
> "Bulk update my portal entries. My data file is at [path]. The edit URL pattern is [URL pattern]. The field selector is [selector]. The editor type is [type]. The save button is [selector]."

Or simply:
> "I need to update 56 entries in my CPD portal from a JSON file."

Claude will ask for any missing inputs before starting.

---

## Step 7 — File uploads (if required)

If your entries need file attachments, run this in a Command Prompt or Terminal on your machine **before** starting the run:

```bash
cd "C:\path\to\your\evidence\files"
python -m http.server 8765
```

If the portal is HTTPS, also allow insecure content for that domain:
- Click the lock icon in Chrome's address bar
- **Site settings** → **Insecure content** → **Allow**

---

## Troubleshooting

| Issue | Fix |
|---|---|
| Claude can't find the browser tab | Ensure the Claude extension is installed and the portal tab is open |
| "Cannot access chrome-extension://" error | Claude will create a new tab automatically and resume |
| Renderer freeze on an entry | Claude flags it for manual follow-up and opens a fresh tab |
| File upload "Failed to fetch" | Allow insecure content for the portal domain in Chrome (see Step 7) |
| Wrong content injected | Verify the field selector before rerunning; use Chrome DevTools to inspect |
| Session expired mid-run | Log back in and tell Claude the last successful `idx` to resume |
