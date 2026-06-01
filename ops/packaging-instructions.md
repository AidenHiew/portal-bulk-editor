# Packaging Instructions

How to package the portal-bulk-editor repository for distribution or versioned release.

---

## Standard zip package

For sharing with a team or attaching to a GitHub release:

```bash
# From the parent directory of the repo
cd /path/to/parent

# Create a clean zip (excludes git history and ignored files)
git archive --format=zip --output=portal-bulk-editor-v1.0.0.zip HEAD

# Verify contents
unzip -l portal-bulk-editor-v1.0.0.zip
```

If `git archive` is not available (non-git directory):

```bash
zip -r portal-bulk-editor-v1.0.0.zip portal-bulk-editor/ \
  --exclude "*.git*" \
  --exclude "*__pycache__*" \
  --exclude "*.DS_Store" \
  --exclude "*/outputs/*" \
  --exclude "*/tmp/*"
```

---

## Naming convention

Use semantic versioning in all package filenames:

```
portal-bulk-editor-v<MAJOR>.<MINOR>.<PATCH>.zip
```

Examples:
- `portal-bulk-editor-v1.0.0.zip` — initial release
- `portal-bulk-editor-v1.1.0.zip` — new feature (e.g. new editor type support)
- `portal-bulk-editor-v1.0.1.zip` — bug fix or documentation update

---

## What to include

The package must contain exactly these files and directories:

```
portal-bulk-editor/
├── README.md
├── LICENSE
├── CHANGELOG.md
├── .gitignore
├── workflow-spec.md
├── master-prompt.md
├── review-checklist.md
├── output-templates/
│   ├── audit-trail.md
│   └── progress-report.md
├── platform-adapters/
│   ├── chatgpt/
│   │   ├── SKILL.md
│   │   └── setup-guide.md
│   ├── claude/
│   │   ├── project-instructions.md
│   │   ├── project-knowledge-guide.md
│   │   └── setup-guide.md
│   ├── gemini/
│   │   ├── gem-instructions.md
│   │   └── setup-guide.md
│   └── generic/
│       ├── system-prompt.md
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

## What to exclude

- `.git/` directory
- Any `outputs/` or `runs/` directories (generated content)
- Any `data/` or `private/` directories (user data)
- `.env` files
- `*.log` files
- OS-specific files (`.DS_Store`, `Thumbs.db`)

---

## Pre-package checklist

Before creating the package:

- [ ] `CHANGELOG.md` updated with the new version entry
- [ ] `workflow-spec.md` version field updated to match
- [ ] All items in `validation/validation-checklist.md` passed
- [ ] No sensitive data files present in the repository directory
- [ ] `README.md` directory tree matches actual repo structure

---

## Verify the package

After creating the zip, do a quick sanity check:

```bash
# Unzip to a temp directory and verify structure
mkdir /tmp/verify-pkg
unzip portal-bulk-editor-v1.0.0.zip -d /tmp/verify-pkg
ls /tmp/verify-pkg/portal-bulk-editor/
# Should show: README.md, CHANGELOG.md, workflow-spec.md, master-prompt.md, etc.
rm -rf /tmp/verify-pkg
```
