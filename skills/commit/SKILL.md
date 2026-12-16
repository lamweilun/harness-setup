---
name: Commit
description: Inspect git changes, split them into logical commits, and offer to push. Use when asked to commit, stage, or push changes.
---

# Commit

Group uncommitted changes into coherent commits, then ask before pushing.

## 1. Inspect first

Run before touching anything:

- `git status --porcelain=v1 -b` — branch, staged, unstaged, untracked
- `git diff` and `git diff --cached` — actual changes, not filenames
- `git diff --stat` — size overview
- `git log --oneline -10` — repo message style and conventions

Stop and report if: not a git repo, nothing to commit, detached HEAD, or an operation in progress (merge, rebase, cherry-pick, bisect).

## 2. Plan the split

Group changes into the smallest set of independent, meaningful commits:

- One commit per coherent change: feature, fix, refactor, docs update.
- Keep code, tests, and docs for the same change together.
- Separate unrelated changes, even in the same area, and separate pure formatting/renames from behavior changes.
- Keep generated files with the source change; never commit build artifacts unless already tracked.
- Each commit should ideally build and pass alone. Order dependent changes logically (e.g. refactor before the feature using it).

If the user asked for a single commit, do that instead of splitting.

Flag, don't silently commit: secrets or credentials (`.env`, keys, tokens), large binaries, unrelated lockfile churn, accidentally modified files. Ask about them.

## 3. Commit each group

For each planned commit:

1. Stage only that group: `git add <paths>`; for a file mixing concerns, use `git add -p`.
2. Verify the staged diff (`git diff --cached --stat` and review it) matches the group and nothing else.
3. Write the message: follow repo convention (Conventional Commits only if the log shows it); imperative concise subject (~72 chars), no trailing period; body explains *why* when not obvious; no emojis or generated attributions unless repo style has them.
4. Commit with a heredoc so multi-line messages survive:

   ```bash
   git commit -m "$(cat <<'EOF'
   subject line

   optional body
   EOF
   )"
   ```

Never `git commit -a`, never `--no-verify` unless asked, never amend or rewrite history without asking.

## 4. Offer to push

After committing, show `git log --oneline <base>..HEAD` and ask whether to push; wait for an answer. Only push if confirmed:

- `git push` when the branch has an upstream.
- `git push -u origin <branch>` when it does not (say so first).

Never force-push. If the push is rejected (non-fast-forward), report it and ask how to proceed.

## Report

Summarize: commits created (hash + subject), what was left uncommitted and why, and whether anything was pushed.
