---
name: Commit
description: Analyze working-tree changes in a git repository, split them into logical commits, and offer to push. Use when asked to commit, stage, or push changes.
---

# Commit

Group uncommitted changes into coherent commits, then ask before pushing.

## 1. Inspect first

Run these before touching anything:

- `git status --porcelain=v1 -b` — branch, staged, unstaged, untracked
- `git diff` and `git diff --cached` — read the actual changes, not just filenames
- `git diff --stat` — size overview
- `git log --oneline -10` — match the repo's message style and conventions

Stop and report if: this is not a git repo, there is nothing to commit, HEAD is
detached, or an operation is in progress (merge, rebase, cherry-pick, bisect).

## 2. Plan the split

Read the diffs and group changes into the smallest set of independent,
meaningful commits:

- One commit per coherent change: a feature, a fix, a refactor, a docs update.
- Keep code, its tests, and its docs for the same change together.
- Separate unrelated changes even if they touch the same area.
- Separate pure formatting or renames from behavior changes.
- Keep generated files with the source change that produced them; never commit
  build artifacts unless the repo already tracks them.
- Each commit should ideally build and pass on its own. Order dependent
  changes logically (e.g. refactor before the feature that uses it).

If the user explicitly asked for a single commit, do that instead of splitting.

Flag but do not silently commit: secrets or credentials (`.env`, keys, tokens),
large binaries, lockfile churn unrelated to the change, or files that look
accidentally modified. Ask about them.

## 3. Commit each group

For each planned commit:

1. Stage only that group: `git add <paths>`. When one file mixes concerns, use
   `git add -p` and stage the relevant hunks.
2. Verify the staging area: `git diff --cached --stat` and review the staged
   diff. It must match the group and contain nothing else.
3. Write the message:
   - Follow the repo's convention (Conventional Commits only if the log shows
     it).
   - Imperative mood, concise subject (roughly 72 chars), no trailing period.
   - Body explains *why* when the change is not obvious.
   - No emojis, no generated attributions unless the repo's style has them.
4. Commit with a heredoc so multi-line messages survive:

   ```bash
   git commit -m "$(cat <<'EOF'
   subject line

   optional body
   EOF
   )"
   ```

Never `git commit -a` (it bypasses the group), never `--no-verify` unless the
user asks, and never amend or rewrite history without asking.

## 4. Offer to push

After all commits are made, show a summary (`git log --oneline <base>..HEAD`)
and ask the user whether to push. Wait for an answer. Only push if confirmed:

- `git push` when the branch has an upstream.
- `git push -u origin <branch>` when it does not (say so first).

Never force-push. If the push is rejected (non-fast-forward), report it and
ask how to proceed instead of resolving it silently.

## Report

Summarize: the commits created (hash + subject), what was left uncommitted and
why, and whether anything was pushed.
