# Setup Guide — Gemini

## Prerequisites

- Google account with access to [Gemini Gems](https://gemini.google.com/gems)
- Gemini Advanced subscription (for Gems and extended context)
- Your portal data file (JSON, CSV, or Google Sheet)

---

## Step 1 — Create a new Gem

1. Go to [gemini.google.com](https://gemini.google.com) → **Gems** → **New Gem**
2. Name: `Portal Bulk Editor`
3. Description: `Automates bulk updates to web portal records from a structured data file`

---

## Step 2 — Set Gem instructions

Paste the full contents of `gem-instructions.md` into the **Instructions** field.

---

## Step 3 — Upload knowledge files

Attach the following files to the Gem:
- `master-prompt.md` — core workflow logic
- `workflow-spec.md` — full specification and edge cases
- `output-templates/audit-trail.md` — output format template

Gemini Gems support file attachments in the Gem configuration. Upload each file individually.

---

## Step 4 — Test the Gem

Start a conversation with:
> "I need to bulk update 20 entries in my membership portal. My data is in this CSV file: [attach file]. The edit URL is https://portal.example.com/edit/?id=<recordId>. The field ID is #descriptionField. It's a plain textarea. The save button is #btnSave."

---

## Step 5 — Google Sheets data source (optional)

If your data is in Google Sheets:
1. Share the sheet with your Google account
2. Tell the Gem: "My data is in this Google Sheet: [URL]"
3. Gemini will read it directly without requiring a file export

---

## Step 6 — File uploads (if required)

Gemini cannot run a local file server. Before starting any run that requires file attachments:

1. Open a Command Prompt or Terminal on your machine
2. Navigate to the folder containing your evidence files
3. Run: `python -m http.server 8765`
4. If the portal is HTTPS, allow insecure content for that domain in Chrome settings

---

## Limitations

- Gemini's browser tool may not support direct JavaScript injection in all configurations — if JS execution is unavailable, the Gem will generate a DevTools script for you to paste manually
- Gemini does not persist state between Gem conversations — always provide `start_from_idx` if resuming a partial run
- Large data files (1000+ entries) should be split into batches before processing

---

## Troubleshooting

| Issue | Fix |
|---|---|
| Gem doesn't activate for portal requests | Add your specific portal name to the trigger phrases in gem-instructions.md |
| Data file not parsed correctly | Ensure column names match `recordId` and `content`, or tell the Gem your column names |
| JavaScript injection not working | Ask the Gem to generate a DevTools console script instead |
| Session expired mid-run | Re-open the portal, log in, and provide the last successful `idx` to resume |
