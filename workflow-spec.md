# Workflow Specification — Portal Bulk Editor

**Version:** 1.0.0  
**Status:** Stable  
**Last updated:** 2026-05-12

---

## 1. Purpose

Automate bulk updates to web portal records by driving a browser agent entry-by-entry. The workflow eliminates manual data entry across large sets of portal records — membership portals, compliance diaries, CRM systems, LMS platforms, or any site where records must be individually edited.

The workflow is complete when every entry in the data source has been processed (updated, skipped, or flagged for manual follow-up) and an audit trail document has been produced.

---

## 2. Trigger conditions

This workflow is appropriate when all of the following are true:

- There are **10 or more portal records** to update (fewer than 10 is faster to do manually)
- Each record has a **unique edit URL** (or a predictable URL pattern using a record ID)
- The content to inject is available in a **structured data file** (JSON, CSV, or Excel)
- A browser with access to the portal is available and the user is already logged in

---

## 3. Input schema

| Field | Type | Required | Description |
|---|---|---|---|
| `data_file` | file path | Yes | JSON, CSV, or Excel file containing entries to process |
| `record_id_field` | string | Yes | Column/key name holding the unique portal record ID |
| `content_field` | string | Yes | Column/key name holding the content to inject per entry |
| `edit_url_pattern` | string | Yes | URL template with `<recordId>` placeholder, e.g. `https://portal.example.com/edit/?id=<recordId>` |
| `field_selector` | string | Yes | CSS selector or ID of the target input field or editor container |
| `editor_type` | enum | Yes | One of: `plain`, `trumbowyg`, `tinymce`, `quill`, `ckeditor` |
| `save_selector` | string | Yes | CSS selector of the save/submit button |
| `upload_file_field` | string | No | Column/key name holding file paths for attachment uploads (if required) |
| `skip_ids` | array | No | List of record IDs to skip entirely |
| `start_from_idx` | integer | No | Zero-based index to resume a partial run from |

### Minimum viable data file structure (JSON)

```json
[
  {
    "recordId": "abc-001",
    "content": "Text or HTML to inject into the field"
  }
]
```

### Extended data file structure (JSON)

```json
[
  {
    "idx": 0,
    "recordId": "abc-001",
    "summary": "Human-readable label for this entry",
    "content": "Text or HTML to inject into the field",
    "upload_file": "/path/to/evidence.pdf"
  }
]
```

---

## 4. Step-by-step logic

### Step 1 — Pre-flight checks

1. Load and validate the data file. Confirm required fields are present for every entry.
2. Confirm the edit URL pattern is syntactically valid (contains `<recordId>`).
3. Confirm the browser is connected and the user is logged into the portal. Navigate to one entry manually and confirm the field and save button selectors resolve correctly.
4. If file uploads are required, confirm the local file server is running and accessible from the browser (see Section 7 — File uploads).
5. Report the total entry count, any entries with missing data, and the planned start index.

### Step 2 — Process each entry

For each entry in the data file (in order):

1. **Navigate** to `edit_url_pattern` with `<recordId>` substituted
2. **Wait** for the target field to appear in the DOM (poll every 500ms, timeout after 30s)
3. **Inject content** using the appropriate method for the editor type (see Section 5)
4. **Wait** 500ms for the editor to register the change
5. **Click save** using the save selector
6. **Confirm** the page response indicates success (no error banner, URL change, or success toast)
7. **Record** the outcome: `success`, `field_not_found`, `save_failed`, `timeout`, or `skipped`
8. Move to the next entry

### Step 3 — Progress reporting

- After every 5 entries successfully processed: emit a progress summary (entries X–Y done, any issues)
- Immediately on any error: report the entry number, record ID, and error type — do not wait for the next batch boundary
- On renderer freeze (45s JS timeout): flag the entry for manual follow-up and open a fresh browser tab

### Step 4 — Produce audit trail

After all entries are processed, generate the audit trail document using the template at `output-templates/audit-trail.md`. The document must include:

- Per-entry status: ✅ Updated / ⚠️ Manual needed / ⏭️ Skipped
- Evidence file path or note (if applicable)
- Final summary counts: total processed, total succeeded, total failed, total skipped

---

## 5. Content injection methods by editor type

### `plain` — standard input or textarea

```js
document.querySelector('<FIELD_SELECTOR>').value = `<CONTENT>`;
document.querySelector('<FIELD_SELECTOR>').dispatchEvent(new Event('input', { bubbles: true }));
```

### `trumbowyg`

```js
$('#<FIELD_ID>').trumbowyg('html', '<p><CONTENT></p>');
```

### `tinymce`

```js
tinymce.get('<FIELD_ID>').setContent('<p><CONTENT></p>');
```

### `quill`

```js
Quill.find(document.querySelector('<FIELD_SELECTOR>')).clipboard.dangerouslyPasteHTML('<p><CONTENT></p>');  // setText() strips HTML — use dangerouslyPasteHTML for rich content
```

### `ckeditor`

```js
CKEDITOR.instances['<FIELD_ID>'].setData('<p><CONTENT></p>');  // CKEditor 4 only — CKEditor 5 uses a different API, no global CKEDITOR object
```

Always wrap injected content in `<p>` tags when using rich text editors. Always wait 500ms after injection before clicking save.

---

## 6. Browser tab management rules

- Always confirm the active tab ID before starting (`tabs_context_mcp`)
- Use `browser_batch` to combine navigate + inject in a single call — never separate them, as tab state can change between calls
- If a tab returns "Cannot access a chrome-extension:// URL of different extension": the tab is stale — create a new tab and resume
- If a tab returns a 45s JS timeout on two consecutive attempts for the same entry: flag for manual follow-up and open a fresh tab to continue
- If entries return "Page Not Found": confirm the URL prefix with the user — portals sometimes have path variations (e.g. `/diary/edit/` vs `/edit/`)

---

## 7. File uploads

If entries require file attachments, the user must run a local HTTP file server on their machine:

```bash
cd /path/to/files
python -m http.server 8765
```

The browser then fetches files via:

```js
const resp = await fetch('http://localhost:8765/<filename>');
const blob = await resp.blob();
const file = new File([blob], '<filename>', { type: 'application/pdf' });
const dt = new DataTransfer();
dt.items.add(file);
document.querySelector('#fileInput').files = dt.files;
document.querySelector('#fileInput').dispatchEvent(new Event('change', { bubbles: true }));
```

**Known limitation:** HTTPS portals block `http://localhost` fetches (mixed-content policy). If the portal is HTTPS, the user must allow insecure content for that domain in Chrome: lock icon → Site settings → Insecure content → Allow.

---

## 8. Output schema

### Audit trail (per entry)

| Field | Type | Description |
|---|---|---|
| `row_number` | integer | 1-based row number from source data file |
| `record_id` | string | Portal record ID |
| `summary` | string | Human-readable label |
| `portal_status` | enum | `updated`, `manual_needed`, `skipped` |
| `portal_status_note` | string | Reason for manual_needed or skipped |
| `evidence_file` | string | Filename or path of supporting document, or `none` |

### Final summary

| Field | Type | Description |
|---|---|---|
| `total_entries` | integer | Total entries in data file |
| `total_succeeded` | integer | Entries where content was saved successfully |
| `total_failed` | integer | Entries flagged for manual follow-up |
| `total_skipped` | integer | Entries intentionally skipped |
| `run_duration` | string | Approximate wall-clock time for the run |

---

## 9. Error handling

| Error | Likely cause | Recovery action |
|---|---|---|
| `field not found` after 30s | Wrong selector, or page didn't fully load | Verify selector; increase wait time; try once more |
| `Failed to fetch` on file upload | Mixed-content block (HTTPS portal + HTTP server) | User enables insecure content in Chrome site settings |
| 45s JS timeout / renderer freeze | Portal entry is broken or renderer overloaded | Flag for manual; open fresh tab; continue with next entry |
| `Page Not Found` on navigation | Wrong URL prefix | Confirm pattern with user; check for path variations |
| `Cannot access chrome-extension://` | Tab has gone stale | Create new tab; resume from last successful entry |
| Save button not found | Selector wrong, or page loaded incorrectly | Verify selector; re-navigate and retry once |

---

## 10. Edge cases

- **Partial runs:** If a session is interrupted, use `start_from_idx` to resume. The workflow must never re-process already-updated entries.
- **Duplicate record IDs:** Skip duplicates after the first occurrence; log a warning.
- **Empty content field:** Skip the entry and log it as `skipped — empty content`.
- **Entries with no evidence file:** Record `none` in the evidence column; do not treat as an error.
- **Rich text editor not initialised:** Some portals lazy-load editors. Wait up to 30s; if still not present, flag for manual follow-up.
- **Session expiry mid-run:** If the portal redirects to a login page, stop the run and alert the user. Resume after re-authentication using `start_from_idx`.
