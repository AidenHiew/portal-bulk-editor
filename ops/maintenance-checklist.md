# Maintenance Checklist — Portal Bulk Editor

Run this checklist periodically (recommended: quarterly, or after any major platform update) to keep the workflow current and functional.

---

## 1. Prompt drift review (quarterly)

LLM behaviour drifts as models are updated. Check that the workflow still produces expected outputs.

- [ ] Run 2–3 inputs from `validation/smoke-test-inputs.md` on the current model version
- [ ] Compare outputs to expected characteristics in the smoke test definitions
- [ ] If outputs have degraded, review `master-prompt.md` for instructions that may need strengthening
- [ ] Document any changes to `master-prompt.md` in `CHANGELOG.md`

---

## 2. Platform API and UI changes

Check each platform for breaking changes to skill/gem configuration or tool availability.

### ChatGPT
- [ ] Verify the SKILL.md schema is still valid for the current ChatGPT Skill/GPT specification
- [ ] Check if new browser tool capabilities are available that could improve automation
- [ ] Update `platform-adapters/chatgpt/setup-guide.md` if UI steps have changed

### Claude
- [ ] Verify Project Knowledge file size and format requirements have not changed
- [ ] Check for new browser tool methods (e.g. new `browser_batch` capabilities)
- [ ] Update `platform-adapters/claude/project-instructions.md` if Claude Project setup UI has changed
- [ ] Note: Claude's `browser_batch` + `javascript_tool` pattern is core to this workflow — test it if Claude is updated

### Gemini
- [ ] Verify Gems still support file attachments in the Gem configuration
- [ ] Check if Gemini's browser/code execution capabilities have changed
- [ ] Update `platform-adapters/gemini/gem-instructions.md` if Gem instruction format has changed

### Generic API
- [ ] Verify the system prompt is still within token limits for target models
- [ ] Check for new OpenAI-compatible models that could improve performance
- [ ] Update `integration-notes.md` if LangChain or Browser-use APIs have changed

---

## 3. Output template updates

- [ ] Confirm the audit trail template still covers all status values used in practice
- [ ] Confirm the progress report template format is still appropriate
- [ ] If new error types have been discovered in production runs, add them to `workflow-spec.md` Section 9 and `master-prompt.md`

---

## 4. Rich text editor support

Web portals update their editor libraries. Check that injection methods still work.

- [ ] Trumbowyg: verify `$('#id').trumbowyg('html', ...)` API is unchanged
- [ ] TinyMCE: verify `tinymce.get('id').setContent(...)` API is unchanged
- [ ] Quill: verify `Quill.find(...).clipboard.dangerouslyPasteHTML(...)` API is unchanged
- [ ] CKEditor: verify `CKEDITOR.instances['id'].setData(...)` API is unchanged
- [ ] If any editor has changed its API, update `workflow-spec.md` Section 5 and `master-prompt.md`

---

## 5. Known issue tracking

- [ ] Review any issues logged in the repository (GitHub Issues or equivalent)
- [ ] Prioritise and address any issues affecting core injection or error handling
- [ ] Update `workflow-spec.md` Section 10 (Edge cases) with any new edge cases discovered

---

## 6. CHANGELOG hygiene

- [ ] All changes since the last release are documented in `CHANGELOG.md`
- [ ] `CHANGELOG.md` entries follow the Keep a Changelog format
- [ ] Version numbers in `CHANGELOG.md` and `workflow-spec.md` are in sync
- [ ] No `[Unreleased]` section left dangling after a release

---

## 7. Security review

- [ ] `.gitignore` still excludes all sensitive file types relevant to current usage
- [ ] No credentials, API keys, or PII have been accidentally committed (run `git log --all --full-history -- '*.env'` and similar checks)
- [ ] `integration-notes.md` security notes are still current and accurate

---

## Maintenance log

Record completed maintenance passes here:

| Date | Reviewer | Sections checked | Changes made | Next review due |
|---|---|---|---|---|
| 2026-05-12 | [Reviewer] | All (initial) | v1.0.0 released | 2026-08-12 |
| [YYYY-MM-DD] | [Reviewer] | [Sections] | [Summary] | [Date] |
