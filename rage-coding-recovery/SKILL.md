---
name: rage-coding-recovery
description: >-
  Use when a user interrupts a spiraling AI coding or agent-swarm session, asks
  to stop and audit what changed, or requests strict single-goal recovery with a
  file fence, prove-red-first checks, and explicit approval before Git changes.
---

# Rage-Coding Recovery

Use this skill whenever an AI coding session or multi-agent swarm starts looping, breaking unrelated files, or burning tokens without verifiable progress.

## 0. Hit the Brake Immediately

- **Stop editing** all files and stop spawning new subagents or retries immediately.
- **Never** run any Git state-changing command (`reset`, `checkout`, `restore`, `clean`, `stash`, `add`, `commit`, `push`, `merge`, or `rebase`), package install, deploy, or database change without explicit user approval.

## 1. Audit All 5 Change Surfaces First (Read-Only)

Ask for or restore the user's recorded starting commit SHA (`$base` in PowerShell; `base` in Bash), then run read-only checks before proposing any fix:

```bash
git status -s -uall
git log --oneline --name-status "${base}..HEAD" --
git diff "$base" HEAD --
git diff --cached
git diff
```

- Read every untracked (`??`) file separately so hidden or newly generated files are not missed.
- Explicitly acknowledge untracked ignored files (for example an untracked `.env` matched by `.gitignore`, which will not appear in `git status` or `git diff`, whereas already-tracked files remain visible) and any evidence you could not inspect.

## 2. Lock a Single-Goal Blast-Radius Fence

Before editing line 1 of any recovery fix, confirm two things with the user:
- **One-sentence goal:** If the previous prompt packed multiple unrelated tasks or fixes together, list them briefly and ask which single fix runs first.
- **Allowed files (1–3 exact paths):** Treat every other file — especially lockfiles, tests, auth/security guards, migrations, and configs — as strictly hands-off. If another file is genuinely required, stop and ask first.

## 3. Verify Live Context & Prove-Red-First

- **Check whether you are editing blind:** Before claiming a visual, UI, audio, or runtime issue is fixed, verify whether a live test runner, browser preview, runtime log, or tool bridge (such as MCP) is actually connected and returning real output. If not, state **"I am editing blind"** upfront and note what cannot be verified.
- **Reproduce on baseline first:** Run (or provide) one focused check using local or test data only that fails on the unchanged state before editing code, then re-run the same check plus relevant existing tests afterward.
- **Never** delete, skip, comment out, mock away, or weaken an existing test. Zero executed checks means **unverified**, not **passed**.

## 4. 2-Strike Stop & Fail-Closed Parking

If two consecutive attempts fail to fix the issue, **stop iterating in the same thread.**
- Ask the user for explicit approval before parking uncommitted changes.
- When approved (and after confirming a base commit exists), use fail-closed stashing: clear `$saved` / `saved` first (`$saved = $null` in PowerShell; `unset saved` in Bash), record `$before` / `before` (`git rev-parse --verify -q 'stash@{0}'`), run `git stash push --include-untracked -m "ai-spiral"` and verify exit `0`, capture `$candidate` / `candidate` (`git rev-parse --verify -q 'stash@{0}'`), and assign `$saved = $candidate` / `saved="$candidate"` **only** when `$candidate` is nonempty and differs from `$before` (otherwise stop with a nonzero error and leave `$saved` unset).
- Give the user the verified stash SHA and a separate guarded restore step (`if (-not $saved) { throw "Assign saved stash SHA first." }; git stash apply "$saved"` in PowerShell; `test -n "$saved" && git stash apply "$saved"` in Bash) while noting that untracked ignored files and commits already made are outside stash.
- Recommend starting a fresh chat with half the scope — or running a redacted blind second-opinion review in a different model.

## 5. Honest Recovery Report

In every reply, separate clearly:
- **Base commit SHA (`$base` and current `HEAD`) and tested working-tree state** (clean vs. dirty; exact files committed, staged, unstaged, or untracked)
- **What you directly observed** (exact commands run and real pass/fail output)
- **What you are proposing or changed** (inside the fence only)
- **What you could not verify** (state `"unknown"` instead of guessing)
