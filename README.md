# The Official Rage-Coding Protocol

> **Rage-Coding** — Minute 16 of vibe coding, right after the AI insists *"All fixed! ✨"* while quietly breaking 9 unrelated files and deleting your tests.

## Why This Exists

AI coding tools don't need hype or another framework — they need hard boundaries. This is a free, copy-paste survival checklist for turning AI coding spirals back into clean, verifiable fixes. No install required.

## How to Use It (Right Now)

1. **Hit Stop** on your AI tool — don't argue in a broken thread.
2. **Paste the emergency reset prompt below** (or grab all 3 prompts in [`RAGE-RECOVERY-PROMPT.md`](./RAGE-RECOVERY-PROMPT.md)).
3. **Check git before accepting anything** (expand the verified PowerShell & Bash commands below).

```text
STOP EDITING. We are switching to strict Rage-Coding recovery mode.

1. Goal (one sentence): <describe exact behavior>
2. Allowed files ONLY: <list 1-3 exact file paths>
   Do NOT create, delete, rename, edit or "clean up" any other file.
3. First, give me ONE command or test that reproduces the current failure.
   Wait for the real failing output before proposing any code change.
4. Never delete, skip, or loosen an existing test to make a suite pass.
5. Do not run ANY Git state-changing command (reset, checkout, restore, clean, stash, add, commit, push, merge, or rebase) without my explicit approval. Ask me before any package install, deploy, or database change.
6. In your reply, separate:
   - What you directly observed in the files/output
   - What you are proposing to change
   - What you could not verify
If you are unsure, say "unknown" instead of guessing.
```

## The 5 Rules

| # | Rule | What To Do |
| --- | --- | --- |
| **1** | **Panic Brake** | Stop prompting. Audit all five git change surfaces against your recorded starting commit before editing again. |
| **2** | **Blast-Radius Fence** | Name the exact 1–3 files allowed to change. If anything outside that list moved, set the attempt aside. |
| **3** | **Prove-Red-First** | Demand one failing check *before* edits and the same check passing *after* — zero output means **unverified**, not fixed. |
| **4** | **2-Strike Cap** | Same bug fails twice in a row? **STOP.** Save uncommitted work safely, open a fresh thread, and cut the task in half. |
| **5** | **Blind Roast** | Paste the diff + command output into a **fresh chat** (ideally a second model, redacted first) with zero lore and ask what's broken. |

<details>
<summary><strong>Safe Git Baseline, 5-Surface Audit & Stash Recovery Commands (PowerShell + Bash)</strong></summary>

### Before You Start
Check `git status -s -uall` and confirm sensitive files (like `.env`) are **not tracked** (`git ls-files .env` empty) and listed in `.gitignore` (adding an already-tracked file to `.gitignore` does not untrack or protect it). Stage reviewed paths individually (avoid blind `git add -A`), inspect `git diff --cached`, commit, and save your starting commit SHA:

```bash
git add src/app.ts tests/app.test.ts
git diff --cached
git commit -m "known good"
```

```powershell
# PowerShell — save starting commit SHA (stop if it fails)
$base = git rev-parse --verify HEAD
```

```bash
# Bash — save starting commit SHA (stop if it fails)
base=$(git rev-parse --verify HEAD)
```

### Audit All 5 Change Surfaces
Restore `$base` / `base` in your shell and check committed, staged, unstaged, and nested untracked changes separately (read every `??` file; untracked ignored files never appear here, whereas already-tracked files remain visible):

```bash
git status -s -uall
git log --oneline --name-status "${base}..HEAD" --
git diff "$base" HEAD --
git diff --cached
git diff
```

### Save a Verified Backup (Fail-Closed)
Clear `$saved` / `saved` first, record the previous top stash SHA, verify `git stash push` exits `0`, and assign `$saved` / `saved` **only** if a genuinely new stash was created. Note: `git stash` does **not** cover untracked ignored files or commits already made (`"${base}..HEAD"`).

```powershell
# PowerShell — Save and verify a NEW stash
$saved = $null
$before = git rev-parse --verify -q 'stash@{0}'
git stash push --include-untracked -m "ai-spiral"
if ($LASTEXITCODE -ne 0) { throw "git stash push failed; stop and inspect." }
$candidate = git rev-parse --verify -q 'stash@{0}'
if (-not $candidate -or $candidate -eq $before) { throw "No new stash was created; stop and inspect." }
$saved = $candidate
```

```bash
# Bash — Save and verify a NEW stash
unset saved
before=$(git rev-parse --verify -q 'stash@{0}' || true)
git stash push --include-untracked -m "ai-spiral" &&
candidate=$(git rev-parse --verify -q 'stash@{0}' || true) &&
test -n "$candidate" && test "$candidate" != "$before" &&
saved="$candidate" || { echo "No new stash was created; stop and inspect." >&2; false; }
```

### Restore Later (Separate Step — Retains Backup)
Avoid bare `git stash pop` or applying an unassigned variable. Never run `git reset --hard`, `git checkout .`, `git restore .`, `git clean`, or `git stash drop` without a verified backup first.

```powershell
# PowerShell
if (-not $saved) { throw "Assign saved stash SHA first." }
git stash apply "$saved"
```

```bash
# Bash
test -n "$saved" && git stash apply "$saved"
```

</details>

## Honest Limits

- **A prompt is guidance, not a lock.** AI tools can still ignore instructions — always verify with the git checks and your own tests before shipping.
- **Not a replacement for backups or security review.** Always redact secrets and customer data before sharing diffs with a second AI.

---

*Made by MERCAP · https://mercap.io*

## License

Text © 2026 MERCAP, licensed under [CC BY 4.0](./LICENSE). The copy-paste prompts and shell commands are also dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): paste and adapt them anywhere, no credit needed. Provided as is, with no warranty. Read any command before you run it, and commit reviewed work first.
