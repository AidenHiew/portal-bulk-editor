# ChatGPT Skill — Portal Bulk Editor

> **Format note:** ChatGPT custom GPTs are configured via plain instructions in GPT Builder, not OpenAPI YAML. OpenAPI specs are only needed for GPT Actions (HTTP API integrations). This file contains the GPT configuration details and skill identity — paste the contents of `../../master-prompt.md` into GPT Builder's Instructions field.

---

## Skill identity

**Name:** Portal Bulk Editor

**Description:**
Automate bulk edits to web portal records from a JSON, CSV, or Excel file. Injects content into form fields or rich text editors (Trumbowyg, TinyMCE, Quill), saves each entry, and produces an audit trail. Use when updating 10+ portal records manually would be tedious.

**Category:** Productivity / Automation

---

## GPT Builder configuration

### Instructions field
Paste the full contents of `../../master-prompt.md` into the GPT Builder Instructions field.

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

### Capabilities to enable
- ✅ Code Interpreter — for loading data files and generating the audit trail
- ✅ Web Browsing — if available for your account tier

### Knowledge files to upload
- `workflow-spec.md` — for edge case reference
- `output-templates/audit-trail.md` — so the GPT uses the correct output format
- `output-templates/progress-report.md` — for consistent progress updates

---

## Fallback mode (no browser tool)

If browser automation is not available:
1. Use Code Interpreter to load the user's data file
2. Generate a self-contained JavaScript script the user can paste into browser DevTools
3. The script must include inline progress logging and error handling
4. Pre-populate the audit trail template with entry metadata, leaving status columns for the user to fill after running the script
