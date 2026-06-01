# GitHub Release Instructions

Step-by-step workflow for publishing a versioned release of portal-bulk-editor to GitHub.

---

## Prerequisites

- Repository exists at `github.com/AidenHiew/portal-bulk-editor`
- You have push access and the ability to create releases
- `git` CLI installed locally
- Package zip created following `packaging-instructions.md`

---

## Step 1 — Prepare the release commit

Ensure all changes are committed and pushed:

```bash
cd portal-bulk-editor/
git status              # Should show nothing to commit
git log --oneline -5    # Confirm recent commits look right
git push origin main    # Push any unpushed commits
```

---

## Step 2 — Create and push a version tag

Use annotated tags (not lightweight tags) for releases:

```bash
# Replace v1.0.0 with the new version
git tag -a v1.0.0 -m "Release v1.0.0 — initial release"
git push origin v1.0.0
```

Tag naming convention: `v<MAJOR>.<MINOR>.<PATCH>` — must match the version in `CHANGELOG.md` and `workflow-spec.md`.

---

## Step 3 — Create the GitHub release

### Via GitHub web UI

1. Go to your repository on GitHub
2. Click **Releases** → **Draft a new release**
3. In **Choose a tag**, select the tag you just pushed (e.g. `v1.0.0`)
4. Set **Release title**: `v1.0.0 — Portal Bulk Editor`
5. In the **Description** field, paste the release notes template below
6. Under **Assets**, click **Attach binaries** and upload `portal-bulk-editor-v1.0.0.zip`
7. If this is a pre-release, tick **Set as a pre-release**
8. Click **Publish release**

### Via GitHub CLI

```bash
gh release create v1.0.0 \
  --title "v1.0.0 — Portal Bulk Editor" \
  --notes-file release-notes-v1.0.0.md \  # create this file first from the release notes template above
  portal-bulk-editor-v1.0.0.zip
```

---

## Release notes template

Copy this template into the GitHub release description. Fill in the `[bracketed]` fields.

```markdown
## Portal Bulk Editor — v[VERSION]

Released: [YYYY-MM-DD]

### What's in this release

[1–3 sentence summary of the most important changes in this version.]

### Changes

[Copy the relevant section from CHANGELOG.md]

### Assets

- `portal-bulk-editor-v[VERSION].zip` — full repository package ready to use

### Platform adapters included

- ChatGPT (SKILL manifest + setup guide)
- Claude (Project instructions + knowledge guide + setup guide)
- Gemini (Gem instructions + setup guide)
- Generic API (drop-in system prompt + integration notes)

### Getting started

Unzip the package and follow the setup guide for your platform:
- `platform-adapters/claude/setup-guide.md`
- `platform-adapters/chatgpt/setup-guide.md`
- `platform-adapters/gemini/setup-guide.md`
- `platform-adapters/generic/integration-notes.md`

### Known limitations

[List any known issues or limitations in this version. If none, write "None."]
```

---

## Step 4 — Post-release

After publishing:

- [ ] Verify the release appears at `github.com/AidenHiew/portal-bulk-editor/releases`
- [ ] Verify the zip asset is attached and downloadable
- [ ] Update the `README.md` badge (if using a version badge) to reflect the new version
- [ ] Notify any team members or subscribers of the new release

---

## Hotfix releases

For urgent fixes to a released version:

```bash
# Create a hotfix branch from the release tag
git checkout -b hotfix/v1.0.1 v1.0.0

# Make and commit the fix
git commit -am "fix: [description of fix]"

# Update CHANGELOG.md with the hotfix entry
# Update workflow-spec.md version field

# Merge back to main
git checkout main
git merge hotfix/v1.0.1

# Tag and release
git tag -a v1.0.1 -m "Hotfix v1.0.1 — [brief description]"
git push origin main v1.0.1

# Delete hotfix branch
git branch -d hotfix/v1.0.1
```
