---
name: git-tag
description: Cut a new release tag for the current application. Reads the latest semver tag, proposes the next patch bump, lets the user accept or override, then bumps `artifacts/<source>/package.json`, commits, creates an annotated git tag, and pushes both to origin. Use when the user says "git-tag", "git tag", "tag the version", "tag a release", "cut a release", "make a new tag", or asks to bump/tag/release the version.
---

# git-tag — Release tagging flow

A repeatable, interactive flow to cut a new version tag for the app. The footer in `artifacts/<source>/src/pages/home.tsx` reads `pkg.version` from `artifacts/<source>/package.json`, so bumping that one field is all that's needed for the visible version to update — there is no link, just text (private repo).

## Triggers

Run this skill when the user says any of:
- "git-tag" / "git tag" / "tag it"
- "tag the version" / "tag a release" / "tag this"
- "cut a release" / "release v…" / "make a new tag"
- "bump the version" (without other context)

## Flow (9 steps)

### 1. Read the latest tag

```bash
git --no-optional-locks tag --list --sort=-v:refname | head -1
```

If output is empty, treat the latest tag as `v0.0.1`.

### 2. Compute the proposed next tag

Default bump = **patch**. Parse the latest tag with regex `^v(\d+)\.(\d+)\.(\d+)$`, then:

```text
v{major}.{minor}.{patch + 1}
```

Examples: `v0.1.0` → `v0.1.1`, `v1.2.9` → `v1.2.10`.

### 3. Ask the user (text input, default pre-filled)

Use a `user_query` text question. Put the proposed tag in the question text so the user knows what "just hit enter" means, and accept whatever they type back:

```javascript
await user_query({
  queries: [{
    question: `Do you want to increment the sem-ver? The new tag would be ${proposed} (override by typing any other tag like v0.2.0 or v1.0.0).`,
  }],
});
```

The user's reply is either the proposed tag (accept default) or any other string (override).

### 4. Validate the chosen tag

- Must match `^v\d+\.\d+\.\d+$` — reject and re-ask if not.
- Must not already exist:

  ```bash
  git --no-optional-locks tag --list <tag>
  ```

  Non-empty output = already taken; ask the user to pick another.

### 5a. Bump `artifacts/<source>/package.json`

Set the `version` field to the chosen tag **without** the leading `v` (e.g. tag `v0.2.0` → `"version": "0.2.0"`). Use the `edit` tool, not a script — it's a single field on a known line. Do not touch any other `package.json` in the monorepo; only the source code artifact's version drives the footer.

### 5b. Sweep the codebase for other version references

The footer in `artifacts/<source>/src/pages/home.tsx` already reads `pkg.version` dynamically, so it updates automatically once step 5a lands — but the version string can show up in **other** places that aren't wired to `package.json` (HTML `<meta>` tags, `<title>`, source-file header comments, README badges, hand-written "Version: X.Y.Z" strings in About dialogs, OpenAPI spec `info.version`, deploy banners, etc.). Find and update every stale reference so the released codebase is internally consistent.

Run a focused ripgrep for the **previous** tag (both with and without the `v` prefix), scoped to source code (skip lockfiles, generated bundles, and the git history):

```bash
prev_no_v="${prev#v}"   # e.g. prev=v0.1.0 -> prev_no_v=0.1.0
rg -n --hidden -g '!**/node_modules/**' -g '!**/dist/**' -g '!**/.git/**' \
   -g '!pnpm-lock.yaml' -g '!**/*.lock' \
   -e "${prev}" -e "${prev_no_v}" -e 'Version:?\s*[0-9]+\.[0-9]+\.[0-9]+'
```

For each hit, decide:

- **Update in place** if it's a literal version string in user-visible content, a header comment, an HTML meta tag, or a config field (e.g. `info.version` in `lib/api-spec`).
- **Leave alone** if it's already dynamic (reads from `pkg.version` / an env var / `process.env.npm_package_version`), if it's a CHANGELOG entry recording the *old* release (those are historical and should stay), or if it's a dependency version in another `package.json`.

When in doubt, surface the hit to the user with a one-line `user_query` confirm before editing.

Common spots to double-check even if ripgrep misses them (e.g. because they show the version through interpolation):
- `artifacts/<source>/src/pages/home.tsx` — footer (already dynamic; verify it still reads `pkg.version`).
- `artifacts/<source>/index.html` — `<title>`, `<meta name="version">`, OG tags.
- `lib/api-spec/openapi.yaml` (or `.json`) — `info.version`.
- Any `README.md` shields/badges or "Latest version" lines.
- Top-of-file banner comments in entry points.

Only after step 5b is clean do you proceed to the git ops below — the release commit should bundle the `package.json` bump **and** every other version touch-up in one atomic commit so the tag points at a fully-consistent tree.

### 6, 7, 8. Mutating git ops — DELEGATE TO A PROJECT TASK

**Important**: per this environment's rules, `git commit`, `git tag` (write), and `git push` are destructive/mutating and must be delegated to a project task — they are blocked from running directly in the main shell. After completing step 5, write a plan file under `.local/tasks/` and call `bulkCreateProjectTasks` + `proposeProjectTasks` for a task whose Steps are exactly:

```bash
git add -A   # picks up package.json + any other version touch-ups from step 5b
git commit -m "chore(release): <tag>"
git tag -a <tag> -m "Release <tag>"
git push origin HEAD && git push origin <tag>
```

Suggested task title: `Release <tag>`. The plan file's `## Done looks like` should list: commit pushed to `origin/main`, annotated tag `<tag>` exists locally and on origin.

### 9. Report back

After the task is approved and merged, summarize for the user:
- Previous tag → New tag
- Commit SHA of the bump
- Tag push status (`origin/<tag>` created)
- Note that the footer text now reads `v<new>` automatically on next reload

## Read-only commands the main agent CAN run

These don't need a project task:

```bash
git --no-optional-locks tag --list --sort=-v:refname | head -1   # latest tag
git --no-optional-locks tag --list <tag>                         # check existence
git --no-optional-locks log -1 --oneline                         # current HEAD
git --no-optional-locks status                                   # working tree
```

## Edge cases

- **No tags yet**: Latest = `v0.0.0`, proposed = `v0.0.1`.
- **User types a non-semver string**: Re-ask with the same default; don't proceed.
- **User types a tag that already exists**: Re-ask; don't proceed.
- **User types a tag lower than the latest** (e.g. latest is `v0.2.0`, user types `v0.1.5`): Allow it but warn — the user may be intentionally fixing a missed historical release.
- **Working tree is dirty with unrelated changes**: Note this to the user before bumping; the release commit will sweep them up unless the user wants to stash first. Ask before proceeding.
- **Footer wiring changes**: If the version source ever moves off `artifacts/<source>/package.json`, update step 5 in this skill accordingly. The single source of truth today is that file's `version` field.

## Out of scope

- Major/minor shortcuts (the user can type any tag they want in step 3).
- Linkifying the footer version (private repo, intentionally plain text).
- Changelog/release notes generation.
- GitHub Releases API.
- Syncing `version` across other workspace packages.
