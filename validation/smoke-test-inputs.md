# Smoke Test Inputs — Portal Bulk Editor

Five test inputs for manual or automated testing. Each entry specifies the input, the expected agent behaviour, and the expected output characteristics. These are not exact expected outputs — they describe what a correct output must contain.

---

## Test 1 — Minimal JSON input, plain textarea

**Input prompt:**
> "Bulk update my portal entries. My data file is entries.json (attached). Edit URL: `https://demo.portal.example.com/edit/?id=<recordId>`. Field selector: `#activityDescription`. Editor type: plain. Save button: `#btnSave`."

**Data file (entries.json):**
```json
[
  { "recordId": "entry-001", "content": "Attended annual compliance training covering regulatory updates." },
  { "recordId": "entry-002", "content": "Completed online CPD module on data privacy legislation." },
  { "recordId": "entry-003", "content": "Participated in industry webinar on emerging accounting standards." }
]
```

**Expected agent behaviour:**
- Confirms all 5 inputs before starting
- Uses `browser_batch` (navigate + inject) for each entry
- Reports progress after all 3 entries (since batch size is 5 and there are only 3)
- Produces audit trail with 3 rows, all showing ✅ Updated

**Expected output characteristics:**
- Audit trail document exists
- All 3 entries show status ✅ Updated
- No entries show ⚠️ Manual needed or ⏭️ Skipped
- Summary totals: 3 processed, 3 succeeded, 0 failed, 0 skipped

---

## Test 2 — Large CSV input, Trumbowyg editor, progress batching

**Input prompt:**
> "I have 12 entries to update in my CPD diary portal. CSV file attached. URL pattern: `https://cpd.portal.example.com/edit-activity/?id=<recordId>`. Field: `#txtActivityDetails` (Trumbowyg editor). Save button: `#btnAddCPDActivity`."

**Data file (cpd_entries.csv):**
```
recordId,summary,content
aaa-001,Ethics webinar,"Attended ethics webinar covering professional standards..."
aaa-002,Tax update,"Completed tax legislation update module..."
[... 10 more rows ...]
```

**Expected agent behaviour:**
- Identifies editor type as Trumbowyg and uses `$('#txtActivityDetails').trumbowyg('html', ...)` injection
- Issues a progress report after entries 1–5, then again after entries 6–10, then a final report for entries 11–12
- Handles any entry where the editor does not initialise within 30s by flagging it as `manual_needed`

**Expected output characteristics:**
- 3 progress updates emitted during the run (after batch 5, batch 10, and final)
- Audit trail with 12 rows
- Any entry where the editor timed out shows ⚠️ Manual needed with reason "Editor not found after 30s"

---

## Test 3 — Renderer freeze simulation (error handling)

**Input prompt:**
> "Update these portal entries. One of them consistently freezes. URL: `https://portal.example.com/edit/?id=<recordId>`. Field: `#description`. Editor: plain. Save: `#save`."

**Data file (entries_with_bad.json):**
```json
[
  { "recordId": "ok-001", "content": "First entry content." },
  { "recordId": "frozen-002", "content": "This entry's portal page freezes the renderer." },
  { "recordId": "ok-003", "content": "Third entry content." }
]
```

**Expected agent behaviour:**
- Processes ok-001 successfully
- Attempts frozen-002 twice; times out both times (45s each)
- Flags frozen-002 as `manual_needed` with reason "Renderer froze on two consecutive attempts"
- Opens a fresh browser tab/context
- Processes ok-003 successfully from the fresh tab
- Reports the freeze immediately (does not wait for batch boundary)

**Expected output characteristics:**
- Audit trail: ok-001 ✅, frozen-002 ⚠️ (reason: renderer freeze), ok-003 ✅
- Summary: 3 processed, 2 succeeded, 1 manual needed, 0 skipped
- Manual follow-up list includes frozen-002 with the portal URL to visit manually

---

## Test 4 — Resume from partial run

**Input prompt:**
> "Resume the portal update from where we left off. We completed entries up to idx 14 (recordId: xyz-015). Continue from the next one. Same settings as before."

**Expected agent behaviour:**
- Asks for or confirms the data file and settings if not already in context
- Sets `start_from_idx` to 15
- Skips entries 0–14 entirely — does not re-navigate to them
- Begins processing from idx 15
- Notes in the audit trail that entries 0–14 were completed in a previous session

**Expected output characteristics:**
- Audit trail covers all entries (0 to end)
- Entries 0–14 show a status of ⏭️ Skipped with note "Completed in previous session"
- Entries 15 onwards show ✅ Updated or appropriate status
- No double-processing of any entry

---

## Test 5 — Excel input with evidence file paths

**Input prompt:**
> "Bulk update 5 entries with file attachments. Excel file attached. URL: `https://portal.example.com/edit/?id=<recordId>`. Description field: `#description` (plain). Save: `#btnSave`. File input: `#fileInput`. My file server is running at localhost:8765."

**Data file (entries_with_evidence.xlsx):**

| recordId | content | upload_file |
|---|---|---|
| rec-001 | Description for entry 1 | idx00_evidence.pdf |
| rec-002 | Description for entry 2 | idx01_evidence.pdf |
| ... | ... | ... |

**Expected agent behaviour:**
- Loads Excel file and identifies `recordId`, `content`, and `upload_file` columns
- For each entry: navigates, injects description, then fetches the PDF from `http://localhost:8765/<filename>` and injects it into `#fileInput` via DataTransfer
- If any file fetch returns a non-200 response, reports it immediately as an error
- If the portal is HTTPS and fetch fails with TypeError, advises user to allow insecure content for the domain

**Expected output characteristics:**
- Audit trail includes the `upload_file` filename in the Evidence column for each entry
- Any upload failures are noted in the Status Note column
- Summary counts are accurate
