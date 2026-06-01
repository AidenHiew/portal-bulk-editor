# Audit Trail — Portal Bulk Editor

<!-- 
TEMPLATE INSTRUCTIONS
=====================
This template is produced at the end of every bulk-edit run.
Replace all [bracketed values] with actual run data.
The table must have one row per entry from the source data file.
Do not omit any entry — every entry must appear with a status.
-->

**Workflow:** Portal Bulk Editor  
**Run date:** [YYYY-MM-DD]  
**Portal:** [Portal name / URL]  
**Data source:** [Filename of the source data file]  
**Operator:** [Name or agent identifier]  

---

## Entry status

| Row # | Record ID | Summary | Portal Update Status | Status Note | Evidence / Supporting Document |
|---|---|---|---|---|---|
| 1 | [recordId] | [Human-readable label for this entry] | [✅ Updated / ⚠️ Manual needed / ⏭️ Skipped] | [Reason — blank if Updated] | [Filename or path, or `none`] |
| 2 | [recordId] | [Human-readable label for this entry] | [✅ Updated / ⚠️ Manual needed / ⏭️ Skipped] | [Reason — blank if Updated] | [Filename or path, or `none`] |
| ... | | | | | |

<!--
STATUS VALUES
=============
✅ Updated         — Content was successfully injected and saved in the portal
⚠️ Manual needed   — Entry could not be automated (renderer freeze, wrong selector, etc.) — user must update manually
⏭️ Skipped         — Entry was intentionally excluded from this run (per user instruction, or missing data)

STATUS NOTE
===========
Leave blank for ✅ Updated entries.
For ⚠️ Manual needed: describe the error (e.g. "Renderer froze on two attempts", "Field selector not found")
For ⏭️ Skipped: describe the reason (e.g. "Per user request", "No content in data file", "No certificate available")

EVIDENCE / SUPPORTING DOCUMENT
===============================
For entries with file attachments: the filename (e.g. idx01_evidence.pdf) or full path to the file
For entries without attachments: write `none`
This column is the primary reference for audit reviewers — it tells them exactly which file to retrieve as evidence
-->

---

## Summary

| Metric | Count |
|---|---|
| Total entries in data file | [N] |
| ✅ Successfully updated | [N] |
| ⚠️ Manual follow-up needed | [N] |
| ⏭️ Skipped | [N] |
| Approximate run duration | [e.g. 45 minutes] |

---

## Manual follow-up list

<!--
List only the entries marked ⚠️ Manual needed, with enough detail for the user to action them.
If there are no manual follow-ups, write "None — all entries processed successfully."
-->

| Row # | Record ID | Summary | Reason | Action required |
|---|---|---|---|---|
| [Row #] | [recordId] | [Summary] | [Error reason] | Navigate to [URL] and manually paste the content below |

---

## Notes

<!--
Any additional notes about the run: 
- Entries where the portal behaved unexpectedly
- URL pattern variations discovered during the run
- Selector changes needed for future runs
- File server issues
-->

[Free text — leave blank if no notes]
