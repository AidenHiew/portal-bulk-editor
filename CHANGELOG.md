# Changelog

All notable changes to this project will be documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).  
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] — 2026-05-12

### Added
- Initial release of portal-bulk-editor workflow
- `workflow-spec.md` — canonical platform-neutral specification
- `master-prompt.md` — core reusable system prompt
- `output-templates/audit-trail.md` — per-entry status and evidence template
- `output-templates/progress-report.md` — mid-run batch progress template
- `review-checklist.md` — operator QA checklist
- Platform adapter: ChatGPT (`platform-adapters/chatgpt/`)
- Platform adapter: Claude (`platform-adapters/claude/`)
- Platform adapter: Gemini (`platform-adapters/gemini/`)
- Platform adapter: Generic API (`platform-adapters/generic/`)
- `validation/validation-checklist.md`
- `validation/smoke-test-inputs.md` — 5 test inputs with expected output characteristics
- `ops/packaging-instructions.md`
- `ops/github-release-instructions.md`
- `ops/maintenance-checklist.md`

### Notes
- Derived from a real production run: bulk-updated 50+ entries in a professional body's compliance diary portal via browser automation
- Tested with Trumbowyg rich text editor, plain input fields, and DataTransfer file injection
- Known limitation: HTTPS portals block `http://localhost` file server fetches (mixed-content); workaround documented in `master-prompt.md`
