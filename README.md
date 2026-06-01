# portal-bulk-editor

A vendor-neutral LLM workflow for automating bulk updates to web portal records via browser automation. Drive an AI agent to navigate to each record's edit URL, inject content into form fields or rich text editors, save, and produce an audit trail — without touching a single entry manually.

---

## What it does

Given a structured data file and a portal's edit URL pattern, the workflow:

1. Loads all entries to process from a JSON, CSV, or Excel file
2. Navigates to each record's edit page in a browser
3. Waits for the target field or rich text editor to be ready
4. Injects the specified content
5. Clicks save and confirms success
6. Reports progress every 5 entries and flags errors immediately
7. Produces an audit trail spreadsheet with per-entry status and evidence links

Works with plain input fields, textareas, and rich text editors (Trumbowyg, TinyMCE, Quill, CKEditor). Handles tab lifecycle failures, renderer freezes, and file upload requirements.

---

## Quick start

1. Prepare your data file — JSON, CSV, or Excel with at minimum: `recordId` and `content` columns
2. Open your target portal in Chrome and note the edit URL pattern (e.g. `https://portal.example.com/edit/?id=<recordId>`)
3. Inspect the target field and save button to get their CSS selectors
4. Choose your platform adapter below and follow its setup guide
5. Trigger the workflow with a prompt like: *"Bulk update all entries in my portal using data from entries.json"*

---

## Repository structure

```
portal-bulk-editor/
├── README.md                          ← This file
├── LICENSE                            ← MIT License
├── CHANGELOG.md                       ← Version history
├── .gitignore                         ← Secrets, outputs, OS files
├── workflow-spec.md                   ← Canonical platform-neutral spec
├── master-prompt.md                   ← Core reusable system prompt
├── review-checklist.md                ← QA checklist for output validation
├── output-templates/
│   ├── audit-trail.md                 ← Audit trail spreadsheet template
│   └── progress-report.md            ← Mid-run progress report template
├── platform-adapters/
│   ├── chatgpt/
│   │   ├── SKILL.md                   ← ChatGPT Skill manifest
│   │   └── setup-guide.md
│   ├── claude/
│   │   ├── project-instructions.md   ← Claude Project system prompt
│   │   ├── project-knowledge-guide.md
│   │   └── setup-guide.md
│   ├── gemini/
│   │   ├── gem-instructions.md       ← Gemini Gem instructions
│   │   └── setup-guide.md
│   └── generic/
│       ├── system-prompt.md          ← Drop-in for any OpenAI-compatible API
│       └── integration-notes.md
├── validation/
│   ├── validation-checklist.md
│   └── smoke-test-inputs.md
└── ops/
    ├── packaging-instructions.md
    ├── github-release-instructions.md
    └── maintenance-checklist.md
```

---

## Platform adapters

| Platform | Adapter path | Notes |
|---|---|---|
| ChatGPT | `platform-adapters/chatgpt/` | Requires Actions/browser tool access |
| Claude | `platform-adapters/claude/` | Use as Claude Project with browser tool |
| Gemini | `platform-adapters/gemini/` | Gemini Gem with browser/code execution |
| Generic API | `platform-adapters/generic/` | Any OpenAI-compatible endpoint |

All adapters reference `master-prompt.md` for core logic — platform files contain only setup and platform-specific configuration.

---

## Contribution notes

- Keep `master-prompt.md` and `workflow-spec.md` platform-neutral at all times
- Platform-specific logic belongs exclusively in `platform-adapters/<platform>/`
- Update `CHANGELOG.md` for every change, however small
- Run `validation/validation-checklist.md` before any release
- Test with at least 3 inputs from `validation/smoke-test-inputs.md` before tagging a release
