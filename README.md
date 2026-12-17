# The Official Rage-Coding Protocol

> **Rage-Coding** *(verb)* — Skipping straight past polite "vibe coding" into yelling at AI agents like misbehaving employees: firing models mid-build, spinning up swarms that burn through your token budget, and still getting a cute mouse when you demanded a menacing boss rat.

## Why This Exists

Yelling *"FIX IT OR YOU'RE FIRED"* at an AI swarm feels great — until three agents collide in the same repo, torch your token allowance, delete their own tests, and insist *"All fixed! ✨"*

This is a free skill + prompt kit for turning chaotic **rage-prompting** into software that ships. Keep the ruthless boss energy — just put a fence around the agents so you can catch them before they wreck your project or your bill. No framework, no lock-in.

## How to Use It (Right Now)

- **Option 1 — Drop-in Skill:** Copy [`rage-coding-recovery/`](./rage-coding-recovery/SKILL.md) into your assistant's skills folder (`.agents/skills/`, `.claude/skills/`, etc.) so it knows how to hit the brake and audit git on command.
- **Option 2 — Copy-Paste Prompts:** Hit **Stop** on the swarm, paste the containment prompt below (or grab all 5 prompts — including **Blind Roast**, **Bounded Hill-Climb**, and **"Are You Coding Blind?"** — in [`RAGE-RECOVERY-PROMPT.md`](./RAGE-RECOVERY-PROMPT.md)), then check git before trusting *"All fixed!"*.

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

## The 5 Rules of Controlled Rage-Coding

| # | Rule | Instead of Chaos… | Do This |
| --- | --- | --- | --- |
| **1** | **Panic Brake** | Yelling louder in a poisoned thread while agents overwrite each other | Stop the run and audit all five git change surfaces against your recorded base commit before prompting again. |
| **2** | **Blast-Radius Fence** | Letting an agent touch 14 unrelated files to tweak one feature | Name the exact 1–3 allowed files. If anything outside that list moved, set the whole attempt aside. |
| **3** | **Prove-Red-First** | Trusting *"All fixed! ✨"* (or filming yourself on the floor to explain it again) | Demand one failing check *before* edits and the same check passing *after* — zero output means **unverified**, not fixed. |
| **4** | **2-Strike Fire Rule** | Burning tokens on 12 angry retries in the same broken context | Two failed fixes in a row? **Fire the thread.** Save uncommitted work safely, open a fresh chat, and cut the task in half. |
| **5** | **The Blind Roast** | Letting the model that broke it grade its own homework | Paste the diff + test output into a **rival model** in a fresh chat (redacted first) with zero lore and let it tear the patch apart. |

<details>
<summary><strong>Safe Git Baseline, 5-Surface Audit & Stash Recovery Commands (PowerShell + Bash)</strong></summary>

### Before You Start
Check `git status -s -uall` and confirm sensitive files (like `.env`) are **not tracked** (`git ls-files .env` empty) and listed in `.gitignore` (adding an already-tracked file to `.gitignore` does not untrack or protect it). Run staging, inspection, and committing as **three separate steps** — stop if staging fails before inspecting or committing:

```bash
# Step 1: stage reviewed paths individually (avoid blind git add -A)
git add src/app.ts tests/app.test.ts
```

```bash
# Step 2: inspect what is actually staged
git diff --cached
```

```bash
# Step 3: commit only after Step 1 succeeded and Step 2 looks right
git commit -m "known good"
```

Then save your verified starting commit SHA (stop if it fails):

```powershell
# PowerShell — save starting commit SHA
$base = git rev-parse --verify HEAD
```

```bash
# Bash — save starting commit SHA
base=$(git rev-parse --verify HEAD)
```

### Audit All 5 Change Surfaces
Restore `$base` / `base` in your shell and **validate it as a nonempty commit SHA** before auditing committed, staged, unstaged, and nested untracked changes separately (an unset base silently omits committed changes in `git log ..HEAD`). Read every `??` file; untracked ignored files never appear here, whereas already-tracked files remain visible:

```powershell
# PowerShell — validate $base before auditing all 5 surfaces
if (-not $base) { Write-Error 'Set $base to your recorded commit SHA first.' } else { $baseOk = git rev-parse --verify -q ($base + '^{commit}'); if ($LASTEXITCODE -ne 0 -or -not $baseOk) { Write-Error 'Invalid $base commit SHA; stop and inspect.' } else { git status -s -uall; git log --oneline --name-status ($baseOk + '..HEAD') --; git diff $baseOk HEAD --; git diff --cached; git diff } }
```

```bash
# Bash — validate base before auditing all 5 surfaces
if [ -z "$base" ] || ! base_ok=$(git rev-parse --verify -q "${base}^{commit}") || [ -z "$base_ok" ]; then
  echo "Set base to a valid recorded commit SHA first." >&2; false
else
  git status -s -uall
  git log --oneline --name-status "${base_ok}..HEAD" --
  git diff "$base_ok" HEAD --
  git diff --cached
  git diff
fi
```

### Save a Verified Backup (Fail-Closed & Worktree-Safe)
Git shares `refs/stash` across worktrees. Clear `$saved` / `saved` first, distinguish a missing `refs/stash` (`git show-ref --exists refs/stash` exit `2` inside a valid repo; require resolved stash on `0` and abort on any other exit) from a lookup error, tag this attempt with a unique marker (`$mark` / `mark`), verify `git stash push` exits `0`, and assign `$saved` / `saved` **only** when `stash@{0}` is nonempty, differs from `$before` / `before`, and its commit subject ends with `": $mark"`. Note: `git stash` does **not** cover untracked ignored files or commits already made (`"${base}..HEAD"`).

```powershell
# PowerShell — Save and verify a NEW stash for this attempt (safe to paste line by line)
$saved = $null; $before = $null; $lookupOk = $false; $pushed = 1; $candidate = $null; $candOk = $false; $msgOk = $false; $candMsg = $null
$mark = "ai-spiral-" + [guid]::NewGuid().ToString("N")
git show-ref --exists refs/stash
$refRc = $LASTEXITCODE
if ($refRc -eq 0) { $before = git rev-parse --verify -q 'stash@{0}'; $lookupOk = ($LASTEXITCODE -eq 0 -and [bool]$before) } elseif ($refRc -eq 2) { git rev-parse --verify -q HEAD | Out-Null; $lookupOk = ($LASTEXITCODE -eq 0) }
if ($lookupOk) { git stash push --include-untracked -m "$mark"; $pushed = $LASTEXITCODE; if ($pushed -eq 0) { $candidate = git rev-parse --verify -q 'stash@{0}'; $candOk = ($LASTEXITCODE -eq 0 -and [bool]$candidate); if ($candOk) { $candMsg = git show -s --format=%s "$candidate"; $msgOk = ($LASTEXITCODE -eq 0) } } }
if ($lookupOk -and $pushed -eq 0 -and $candOk -and $msgOk -and $candidate -ne $before -and $candMsg -and $candMsg.EndsWith(": $mark")) { $saved = $candidate; "Saved stash $saved" } else { Write-Error "No verified stash was created for this attempt; stop and inspect." }
```

```bash
# Bash — Save and verify a NEW stash for this attempt
unset saved before candidate cand_msg
mark="ai-spiral-$(date -u +%Y%m%dT%H%M%SZ)-$$-$RANDOM"
ref_rc=0; git show-ref --exists refs/stash || ref_rc=$?
if [ "$ref_rc" -eq 0 ]; then
  before=$(git rev-parse --verify -q 'stash@{0}') && test -n "$before"
elif [ "$ref_rc" -eq 2 ]; then
  git rev-parse --verify -q HEAD >/dev/null && before=""
else
  false
fi &&
git stash push --include-untracked -m "$mark" &&
candidate=$(git rev-parse --verify -q 'stash@{0}') &&
test -n "$candidate" && test "$candidate" != "$before" &&
cand_msg=$(git show -s --format=%s "$candidate") &&
case "$cand_msg" in *": $mark") true ;; *) false ;; esac &&
saved="$candidate" && echo "Saved stash $saved" || { echo "No verified stash was created for this attempt; stop and inspect." >&2; false; }
```

### Restore Later (Separate Step — Retains Backup)
Avoid bare `git stash pop` or applying an unassigned variable. Never run `git reset --hard`, `git checkout .`, `git restore .`, `git clean`, or `git stash drop` without a verified backup first.

```powershell
# PowerShell
if ($saved) { git stash apply "$saved" } else { Write-Error "Assign saved stash SHA first." }
```

```bash
# Bash
if [ -n "$saved" ]; then git stash apply "$saved"; else echo "Assign saved stash SHA first." >&2; false; fi
```

</details>

## Honest Limits

- **A skill or prompt is guidance, not a lock.** AI tools can still ignore instructions — always verify with the git checks and your own tests before shipping.
- **Not a replacement for backups or security review.** Always redact secrets and customer data before sharing diffs with a second AI.

---

*Made by MERCAP · https://mercap.io*

## License

Text © 2026 MERCAP, licensed under [CC BY 4.0](./LICENSE). The drop-in skill (`rage-coding-recovery/SKILL.md`), copy-paste prompts (`RAGE-RECOVERY-PROMPT.md`), and shell commands are also dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): copy and adapt them anywhere, no credit needed. Provided as is, with no warranty. Read any command before you run it, and commit reviewed work first.
