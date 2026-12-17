---
name: rage-coding-recovery
description: >-
  Use when a user interrupts a spiraling AI coding or agent-swarm session, asks
  to stop and audit what changed, or requests strict single-goal recovery with a
  file fence, prove-red-first checks, and explicit approval before Git changes.
---

# Rage-Coding Recovery

Use this skill whenever an AI coding session or multi-agent swarm starts looping, breaking unrelated files, or burning tokens without verifiable progress.

## 0. Hit the Brake & Choose Mode (Audit-Only vs. Recovery-Edit)

- **Stop editing** all files immediately. **Pause any active writers or background agents** so existing swarms stop modifying files, stop spawning new subagents, and **require explicit user permission before resuming any paused writer**.
- **Never** run any Git state-changing command (`reset`, `checkout`, `restore`, `clean`, `stash`, `add`, `commit`, `push`, `merge`, or `rebase`), package install, deploy, or database change without explicit user approval.
- **Audit-only requests:** If the user asked only to stop, pause writers, and inspect what changed, complete §1 and §5 and **stop without editing any files**. Move to §2–§4 only when the user explicitly requests a recovery edit.

## 1. Audit All 5 Change Surfaces First (Read-Only)

Require a **nonempty, validated starting commit SHA** (`$base` in PowerShell; `base` in Bash) before running audit commands — an unset base silently omits committed changes in `git log ..HEAD`. If no base SHA was recorded, say so, show `git log --oneline -n 10`, and ask which commit to audit against instead of guessing.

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

- Read every untracked (`??`) file separately so hidden or newly generated files are not missed.
- Explicitly acknowledge untracked ignored files (for example an untracked `.env` matched by `.gitignore`, which will not appear in `git status` or `git diff`, whereas already-tracked files remain visible) and any evidence you could not inspect.

## 2. Lock a Single-Goal Blast-Radius Fence (Recovery-Edit Mode Only)

Before editing line 1 of any recovery fix, confirm two things with the user:
- **One-sentence goal:** If the previous prompt packed multiple unrelated tasks or fixes together, list them briefly and ask which single fix runs first.
- **Allowed files (1–3 exact paths):** Treat every other file — especially lockfiles, tests, auth/security guards, migrations, and configs — as strictly hands-off. If another file is genuinely required, stop and ask first.

## 3. Verify Live Context & Prove-Red-First (Recovery-Edit Mode Only)

- **Check whether you are editing blind:** Before claiming a visual, UI, audio, or runtime issue is fixed, verify whether a live tool **relevant to that behavior** (browser preview, screenshot tool, runtime log, matching test runner, or MCP/editor bridge) is actually connected and returning real output. If not, state **"I am editing blind"** upfront, list what cannot be verified, and **wait for explicit user authorization** before making code-only edits.
- **Reproduce on baseline first:** Run (or provide) one focused check using local or test data only that fails on the unchanged state before editing code, then re-run the same check plus relevant existing tests afterward.
- **Never** delete, skip, comment out, mock away, or weaken an existing test. Zero executed checks means **unverified**, not **passed**.

## 4. 2-Strike Stop & Worktree-Safe Stash Parking

If two consecutive attempts fail to fix the issue, **stop iterating in the same thread.**
- Ask the user for explicit approval before parking uncommitted changes (remembering Git shares `refs/stash` across worktrees).
- When approved, clear `$saved` / `saved` first, distinguish a missing `refs/stash` (`git show-ref --exists refs/stash` exiting `2` inside a valid repo with `HEAD`) from a lookup error (require a resolved `stash@{0}` on exit `0`, accept absence only on exit `2`, and abort on any other exit), generate a unique per-attempt marker (`$mark` / `mark`), run `git stash push --include-untracked -m "$mark"` and verify exit `0`, capture `$candidate` / `candidate` (`git rev-parse --verify -q 'stash@{0}'`) and its subject (`git show -s --format=%s "$candidate"`), and assign `$saved` / `saved` **only inside the verified success branch** when lookup succeeded, push exited `0`, `$candidate` is nonempty and differs from `$before`, and the subject ends with `": $mark"` (otherwise leave `$saved` unset and report an error).
- Give the user the verified stash SHA and a single guarded restore statement (`if ($saved) { git stash apply "$saved" } else { Write-Error "Assign saved stash SHA first." }` in PowerShell; `if [ -n "$saved" ]; then git stash apply "$saved"; else echo "Assign saved stash SHA first." >&2; false; fi` in Bash) while noting that untracked ignored files and commits already made are outside stash.
- Recommend starting a fresh chat with half the scope — or running a redacted blind second-opinion review in a different model.

## 5. Honest Recovery Report

In every reply, separate clearly:
- **Base commit SHA (`$base` and current `HEAD`) and tested working-tree state** (clean vs. dirty; exact files committed, staged, unstaged, or untracked)
- **What you directly observed** (exact commands run and real pass/fail output)
- **What you are proposing or changed** (inside the fence only — or `"none (audit-only)"`)
- **What you could not verify** (state `"unknown"` instead of guessing)
