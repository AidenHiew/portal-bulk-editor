# Project Knowledge Guide — Claude

This guide tells you what to upload to Claude Project Knowledge for the portal-bulk-editor workflow, and how to structure it.

---

## Files to upload

Upload all of the following to the Claude Project's Knowledge section:

| File | Purpose | Priority |
|---|---|---|
| `master-prompt.md` | Core workflow logic, injection patterns, error handling | **Required** |
| `workflow-spec.md` | Full specification including input/output schema and edge cases | **Required** |
| `output-templates/audit-trail.md` | Template for the audit trail Claude produces at run end | **Required** |
| `output-templates/progress-report.md` | Template for mid-run progress updates | Recommended |
| `review-checklist.md` | QA checklist — Claude can walk the user through this at run end | Optional |

---

## File size guidance

Claude Projects supports up to 200MB of knowledge files and approximately 500 pages of text. The files in this repository are well within those limits.

- `master-prompt.md` — ~3KB
- `workflow-spec.md` — ~6KB
- `output-templates/` — ~3KB combined

Total: well under 1MB. You can upload all files without concern for size limits.

---

## Recommended knowledge structure

Upload files individually (not zipped). Claude references knowledge files by name, so keeping filenames clear and descriptive matters.

```
Project Knowledge/
├── master-prompt.md
├── workflow-spec.md
├── audit-trail.md          ← rename from output-templates/audit-trail.md
└── progress-report.md      ← rename from output-templates/progress-report.md
```

Renaming the output templates (dropping the folder prefix) makes it easier for Claude to reference them without path confusion.

---

## What Claude uses each file for

**`master-prompt.md`** — Claude reads this to know the step-by-step injection loop, tab management rules, error handling table, and progress reporting cadence. This is the most important file.

**`workflow-spec.md`** — Claude references this for the full input schema, edge cases (session expiry, duplicate IDs, partial runs), and output schema. Claude consults this when it encounters a situation not covered by the project instructions.

**`audit-trail.md`** — Claude uses this template when generating the final audit trail document. Having it in knowledge ensures the output format is consistent across runs.

**`progress-report.md`** — Claude uses this to structure mid-run batch updates. Optional but keeps output consistent.

---

## Updating knowledge files

When you update `master-prompt.md` or `workflow-spec.md` after a version bump:

1. Delete the old file from Project Knowledge
2. Upload the new version
3. Note the version change in a short message to the project: "Updated master-prompt.md to v1.1.0 — see CHANGELOG.md for details"

Claude does not automatically pick up changes to knowledge files mid-conversation — start a new conversation after uploading updated files.
