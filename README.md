# The Official Rage-Coding Protocol

> **Rage-Coding** *(verb)* — What happens at minute 16 of "vibe coding," right after the AI insists *"All fixed! ✨"* while quietly deleting your login page, rewriting 11 unrelated files, and inventing a library that does not exist.

This is a standalone, plain-English survival protocol for turning frantic AI coding spirals back into working software — without throwing your keyboard across the room.

No hype. No magic prompts. Just five blunt rules for keeping an AI from wrecking your project.

---

## The 5 Stages of Vibe Coding → Rage-Coding

| Minute | Stage | What Is Actually Happening |
| --- | --- | --- |
| **0–5** | **Pure Vibes** | The AI builds a gorgeous prototype in 30 seconds. You start pricing yachts. |
| **6–12** | **Mild Suspicion** | You ask for one tiny button tweak. The navbar vanishes. |
| **13–15** | **Polite Begging** | *"Please don't touch the CSS, just fix the submit handler."* It rewrites the CSS and the database config. |
| **16–25** | **FULL RAGE-CODING** | You are typing in ALL CAPS. The AI replies *"You're absolutely right! My apologies!"* and breaks the exact same bug a fourth way. |
| **26+** | **The Protocol** | You stop prompting louder, put a fence around the AI, and actually ship the fix. |

---

## Check Your Rage Level

| Level | Symptom | Immediate Move |
| --- | --- | --- |
| **Level 1 · Eyebrow Twitch** | AI edited 1 file you didn't mention. | Name exact allowed files before the next prompt (**Rule 2**). |
| **Level 2 · Deep Sigh** | AI says *"Fixed!"* without running anything. | Demand a failing test/check first (**Rule 3**). |
| **Level 3 · ALL CAPS** | Same bug failed 2+ times in a row. | Hit the **2-Strike Cap** (**Rule 4**) — stop iterating in that thread. |
| **Level 4 · Tab Explosion** | 9 modified files, app won't even start, you forgot what worked. | Pull the **Panic Brake** (**Rule 1**): audit every change surface, verify a saved backup, then restart cleanly. |
| **Level 5 · Existential Dread** | AI deleted tests so the test suite would "pass." | Run the **Blind Roast** (**Rule 5**) and undo unauthorized changes safely (**Rule 1**). |

---

## The 5 Rules of Rage-Coding

**Before you start:** these rules need git and one verified commit of a version that works. Check `git status -s -uall` and confirm sensitive files (such as `.env`) are **not tracked** (`git ls-files .env` returns empty) and are listed in `.gitignore` — adding an already-tracked file to `.gitignore` does **not** untrack or protect it. Stage reviewed paths individually, inspect `git diff --cached`, commit, and record the starting commit SHA (stop if `git rev-parse` fails, and keep that SHA across fresh sessions):

```bash
# Stage reviewed files one by one (avoid blind `git add -A`)
git add src/app.ts tests/app.test.ts
git diff --cached
git commit -m "known good"
```

```powershell
# PowerShell: save your verified starting commit
$base = git rev-parse --verify HEAD
```

```bash
# Bash: save your verified starting commit
base=$(git rev-parse --verify HEAD)
```

### Rule 1 · Pull the Panic Brake Before Prompting Again
Never ask a confused AI to fix a mess on top of an unreviewed mess. Restore your recorded `$base` / `base` SHA in your shell, then inspect **all five change surfaces** before sending another message:

```bash
git status -s -uall                          # every modified, staged, deleted, or nested untracked file
git log --oneline --name-status "${base}..HEAD" --   # commits the AI made on its own
git diff "$base" HEAD --                     # committed changes since your known-good base
git diff --cached                            # staged changes
git diff                                     # unstaged working-tree changes
```

Read every untracked (`??`) file separately. Remember that **untracked** ignored files (such as an untracked `.env` matched by `.gitignore`) do not appear in these commands (already-tracked files remain visible even if listed in `.gitignore`).

If 8 files changed when you asked for a 1-file fix, **save uncommitted work and prove a genuinely new backup was created** (checking only a label is not enough, because an older stash can share the same label). Clear `$saved` / `saved` first, record the previous top stash SHA, run `git stash push`, capture the result in `$candidate` / `candidate`, and assign `$saved` / `saved` **only** if the push succeeded and the candidate is nonempty and different from `$before` / `before`:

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

Later, when you want to restore that exact backup (while retaining it in the stash list), verify `$saved` / `saved` is assigned to your recorded SHA first and run the restore step separately:

```powershell
# PowerShell — Restore a verified stash SHA (retains backup)
if (-not $saved) { throw "Assign saved stash SHA first." }
git stash apply "$saved"
```

```bash
# Bash — Restore a verified stash SHA (retains backup)
test -n "$saved" && git stash apply "$saved"
```

Avoid bare `git stash pop` or `git stash apply` with an unassigned variable, which can restore an unrelated older stash (and `pop` drops the backup on clean apply). Note the limits: stashing saves tracked working-tree edits and non-ignored untracked files only; it does **not** cover untracked ignored files or commits the AI already made (`"${base}..HEAD"`). Never run destructive git commands (`git reset --hard`, `git checkout .`, `git restore .`, `git clean`, or `git stash drop`) without a verified backup first.

---

### Rule 2 · Draw a Blast-Radius Fence (`Allowed Files Only`)
AI loves "helpful" drive-by refactors. Stop them upfront by listing the **exact files** it is allowed to edit — and banning everything else:

- **Allowed to edit:** `src/components/PricingButton.tsx`, `tests/pricing.test.ts`
- **Hands off:** everything else (no config files, no lockfiles, no unrelated styles, no existing tests)

If `git status -s -uall` or `git log --oneline --name-status "${base}..HEAD" --` lists a single file outside the fence (changed, new, committed, or deleted), **stop and set the unauthorized work aside** using Rule 1. Do not negotiate with it.

---

### Rule 3 · Prove-Red-First (Ban the `"Fixed! ✨"` Lie)
An AI will happily tell you a bug is fixed without ever proving the bug existed or disappeared.

Force a strict two-step loop:
1. **Show it broken (Red):** Run one small test or command that **fails** right now because of the bug.
2. **Make it pass (Green):** Edit only inside the fence until that exact check passes — **without deleting, skipping, or weakening any existing test**.

If there is no check output, it is **unverified** — do not call it fixed.

---

### Rule 4 · The 2-Strike Rage Cap
Yelling louder at a broken chat thread almost never works — the context window is already poisoned with bad guesses.

- **Strike 1:** First fix fails → share the exact error output and allow **one** focused retry.
- **Strike 2:** Second fix fails → **STOP.**
  - Do not send a third angry prompt.
  - Inspect all five change surfaces, verify a saved backup of uncommitted work (Rule 1), open a **fresh thread**, and cut the task in half.

---

### Rule 5 · The Blind Roast (Second Opinion With Zero Lore)
Never trust the model that wrote the code to grade its own homework.

Open a **fresh chat** (ideally a different model) with **none** of your arguments or chat history. Give it only:
1. The 2-sentence goal, allowed-files fence, and your recorded `$base` commit SHA.
2. The full change evidence: `git log --oneline --name-status "${base}..HEAD" --`, `git diff "$base" HEAD --`, `git diff --cached`, `git diff`, plus the full text of every untracked (`??`) file listed by `git status -s -uall`.
3. The actual command/test output (and note any ignored files or unavailable evidence).

Before you paste, remove passwords, API keys, tokens and customer data, and only share code you're allowed to share with that AI service.

Tell it: *"Assume this patch is lying. Find every hidden breakage, untouched edge case, weakened test, or out-of-scope edit."*

---

## 60-Second Emergency Copy-Paste Prompt

Mid-spiral right now? Stop the run first (your tool's Stop button or interrupt key), then paste this straight into your AI coding tool (or grab the full version in [`RAGE-RECOVERY-PROMPT.md`](./RAGE-RECOVERY-PROMPT.md)):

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

---

## Honest Limits (What This Does and Doesn't Do)

- **What this helps with:** Stopping scope creep, catching "fixed!" hallucinations, keeping diffs auditable and reversible, and cutting wasted back-and-forth turns.
- **What this does *not* replace:** Backups, version control discipline, security reviews on auth/payments, or actually reading the diff before shipping to real users.
- **A prompt is a request, not a lock.** AI tools can ignore it. The five git audit checks against your recorded `$base` commit, not the prompt, tell you whether the fence held.
- **Git can't see everything.** Untracked ignored files (such as an untracked `.env` matched by `.gitignore`) never show in `git status` or `git diff`, and `git stash` leaves them untouched (already-tracked files remain visible even if matched by `.gitignore`). Commits an AI tool makes automatically also stay outside `git stash` — always check `"${base}..HEAD"` and acknowledge ignored files or missing evidence explicitly.

---

*Made by MERCAP · https://mercap.io*

## License

Text © 2026 MERCAP, licensed under [CC BY 4.0](./LICENSE). The copy-paste prompts and shell commands are also dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): paste and adapt them anywhere, no credit needed. Provided as is, with no warranty. Read any command before you run it, and commit reviewed work first.
