# Validation Checklist — Portal Bulk Editor

Run this checklist before every tagged release. All items must pass before a version is published.

---

## 1. Prompt consistency across adapters

- [ ] `platform-adapters/chatgpt/SKILL.md` references `master-prompt.md` and does not duplicate core logic
- [ ] `platform-adapters/claude/project-instructions.md` references `master-prompt.md` and `workflow-spec.md`
- [ ] `platform-adapters/gemini/gem-instructions.md` references `master-prompt.md`
- [ ] `platform-adapters/generic/system-prompt.md` is self-contained and consistent with `master-prompt.md`
- [ ] No adapter contradicts the injection patterns, error handling, or progress reporting rules in `workflow-spec.md`
- [ ] All adapters use the same editor type enum values: `plain`, `trumbowyg`, `tinymce`, `quill`, `ckeditor`
- [ ] All adapters specify the same 5 required inputs (data file, URL pattern, field selector, editor type, save selector)

---

## 2. Output template coverage

- [ ] `output-templates/audit-trail.md` covers all status values: ✅ Updated, ⚠️ Manual needed, ⏭️ Skipped
- [ ] `output-templates/audit-trail.md` includes the summary row with totals
- [ ] `output-templates/progress-report.md` includes running totals
- [ ] Both templates have field annotations (HTML comments explaining what each section should contain)
- [ ] Both templates match the output schema in `workflow-spec.md` Section 8

---

## 3. File completeness

- [ ] `README.md` exists and directory tree matches actual repo structure
- [ ] `CHANGELOG.md` has an entry for the current version
- [ ] `.gitignore` excludes: `.env`, `*.key`, `outputs/`, `*.csv`, `*.xlsx`, `*.json` (except whitelisted files)
- [ ] `workflow-spec.md` exists and version matches `CHANGELOG.md`
- [ ] `master-prompt.md` exists
- [ ] `review-checklist.md` exists
- [ ] All 4 platform adapter directories exist with the required files:
  - [ ] `platform-adapters/chatgpt/SKILL.md` + `setup-guide.md`
  - [ ] `platform-adapters/claude/project-instructions.md` + `project-knowledge-guide.md` + `setup-guide.md`
  - [ ] `platform-adapters/gemini/gem-instructions.md` + `setup-guide.md`
  - [ ] `platform-adapters/generic/system-prompt.md` + `integration-notes.md`
- [ ] `validation/smoke-test-inputs.md` exists
- [ ] `ops/packaging-instructions.md` + `github-release-instructions.md` + `maintenance-checklist.md` exist

---

## 4. Cross-platform parity check

For each of the 5 required inputs, confirm all adapters handle it consistently:

| Input | ChatGPT | Claude | Gemini | Generic |
|---|---|---|---|---|
| Data file loading | ☐ | ☐ | ☐ | ☐ |
| Edit URL pattern substitution | ☐ | ☐ | ☐ | ☐ |
| Field selector usage | ☐ | ☐ | ☐ | ☐ |
| Editor type injection method | ☐ | ☐ | ☐ | ☐ |
| Save button click | ☐ | ☐ | ☐ | ☐ |

For each error type, confirm all adapters handle it consistently:

| Error | ChatGPT | Claude | Gemini | Generic |
|---|---|---|---|---|
| Field not found | ☐ | ☐ | ☐ | ☐ |
| Renderer freeze | ☐ | ☐ | ☐ | ☐ |
| Tab/context stale | ☐ | ☐ | ☐ | ☐ |
| File upload mixed-content | ☐ | ☐ | ☐ | ☐ |
| Session expiry | ☐ | ☐ | ☐ | ☐ |

---

## 5. Smoke test

Run at least 3 inputs from `validation/smoke-test-inputs.md` before tagging a release. Record results:

| Test input | Platform | Result | Pass/Fail |
|---|---|---|---|
| [Input ID] | [Platform] | [Notes] | ☐ Pass / ☐ Fail |
| [Input ID] | [Platform] | [Notes] | ☐ Pass / ☐ Fail |
| [Input ID] | [Platform] | [Notes] | ☐ Pass / ☐ Fail |

---

## Sign-off

| Validator | Date | Version | Result |
|---|---|---|---|
| [Name] | [YYYY-MM-DD] | [v1.x.x] | ☐ Pass — ready to release / ☐ Fail — see notes |
