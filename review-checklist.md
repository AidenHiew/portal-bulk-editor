# Review Checklist — Portal Bulk Editor

Use this checklist after every run to validate output quality before signing off.

---

## Pre-run checks

- [ ] Data file loaded and validated — no missing `recordId` or `content` fields
- [ ] Edit URL pattern confirmed with a manual test navigation to one entry
- [ ] Field selector confirmed — resolves to the correct field on the edit page
- [ ] Save button selector confirmed — resolves to the correct button
- [ ] Editor type identified (plain / Trumbowyg / TinyMCE / Quill / CKEditor)
- [ ] Browser tab confirmed — user is logged in and the portal is accessible
- [ ] File server running (if uploads required) — `http://localhost:8765` returns HTTP 200 for a test file
- [ ] Insecure content allowed in Chrome (if portal is HTTPS and uploads are required)
- [ ] Total entry count confirmed with user before starting

---

## During-run checks

- [ ] Progress update issued every 5 entries
- [ ] Errors flagged immediately when they occur
- [ ] No entry re-processed after a successful save
- [ ] New browser tab opened after tab-stale errors
- [ ] Renderer freeze entries flagged as `manual_needed` after two failed attempts
- [ ] Run paused and user alerted if portal login session expired

---

## Post-run checks

### Completeness
- [ ] Every entry in the data file has a status in the audit trail (Updated / Manual needed / Skipped)
- [ ] No entry is missing from the audit trail
- [ ] Total counts (succeeded + failed + skipped) = total entries in data file

### Accuracy
- [ ] Spot-check 3–5 updated entries in the portal — open each edit page and confirm the content matches the source data file
- [ ] Confirm no content was injected into the wrong field
- [ ] Confirm save was successful for spot-checked entries (no error banner, content persists on reload)

### Audit trail
- [ ] Audit trail document exists and is saved to the workspace
- [ ] All `manual_needed` entries have a clear reason in the Status Note column
- [ ] All `skipped` entries have a clear reason in the Status Note column
- [ ] Evidence file paths are present for entries that have attachments
- [ ] Summary row totals are correct

### Manual follow-ups
- [ ] List of `manual_needed` entries shared with user
- [ ] User has confirmed they are aware of which entries still need attention
- [ ] Any entries that failed due to wrong selectors have had selectors corrected for future runs

---

## Sign-off

| Item | Status |
|---|---|
| All entries processed or accounted for | ☐ |
| Spot-check passed | ☐ |
| Audit trail complete and accurate | ☐ |
| Manual follow-ups communicated to user | ☐ |
| Reviewer sign-off | ☐ |
