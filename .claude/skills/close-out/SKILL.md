---
name: close-out
description: An instruction given in advance, usually with the task itself - do the task, and once it is finished, close it out - mark it done (spec archived or backlog item removed, changelog entry), commit this session's changes, merge into this repo's main, push main, and delete the temporary worktree. Use when the user calls close-out with or before a task, or says "once finished, mark it as done, commit, merge into main and push", "when you're done… delete the worktree".
---

# Close out

## 0. An instruction for later

The user calls this skill at the start, often together with the task (`/close-out implement
T-012`). It means: "when this task is finished, close it out." Don't run steps 1–7 now.

1. Record it so it survives a context summary: a to-do item "close-out when done: mark done,
   commit, merge into main, push, delete worktree", and a line in the spec's Progress log (or
   `progress.md` → Handoff) saying the user asked for close-out on completion.
2. Do the task as usual (`implement-spec` for spec or backlog work, `interview-qa` for Q&A files).
3. When the work is finished and verified, run steps 1–7 below without waiting to be asked
   again. Don't close out a task that is blocked, half done or failing its checks: report instead.
4. If the session must stop before the task is finished (`handoff`), put "close out when done"
   in the handoff note so the next session does it.

If the call comes with no task and the work is already finished, start at step 1 right away.

Run the steps in order. Stop and report if one fails; never skip ahead to merge or push.

## 1. Where am I

- `git rev-parse --show-toplevel` and `git branch --show-current`. A path like
  `../fullstack-web-dev-interview-questions-and-answers-<suffix>` on a `<type>/T-<id>-<slug>`
  branch is this task's worktree. The main checkout on `main` means the task was done on main:
  skip the merge in step 5.
- Work out the task's ID from the branch, the spec or the conversation. No ID (for example, a new
  Q&A file or a small follow-up): skip step 2, but still add the changelog line.

## 2. Mark it done

Follow the `implement-spec` skill, sections "Definition of Done" and "Archive"
(spec track) or steps 3-4 of "Quick track" (backlog item). In short:

- Spec: fill **Outcome**, `status: Done`, `completed: <today>`, `git mv` it from `specs/active/`
  to `specs/completed/`, remove its row from `progress.md`; follow-ups become backlog items with
  IDs from `Next ID` in `specs/backlog.md` (increment it).
- Backlog item: remove it from `specs/backlog.md`.
- Changelog: `specs/changelog.md`, under `Unreleased`. One line per item ending with its ID.

## 3. Verify

- Run `npx prettier --check --ignore-unknown <changed files>` on this session's files.
- Run `./claude/scripts/test-hooks.sh` if the task changed Claude Code hooks or scripts.
- If Q&A files or `docs/` folders changed: the `_Last updated_` lines are today's date, and
  `README.md` matches the `docs/` structure (rules in `CLAUDE.md`).

This repo has no typecheck, unit or e2e tests; if some are added, run them here through the
`test-runner` subagent. A failure stops the close-out: fix the root cause, or report it.
Never claim a pass you didn't run.

## 4. Commit only this session's changes

- `git status --porcelain`. Stage by explicit path (`git add <files>`), never `git add -A` or
  `git add .`: another session may have files in the same checkout. Files you didn't touch:
  leave them, and mention them.
- One commit per logical unit, Conventional Commits (`feat(T-012): …`, `docs(T-012): archive …`).
- If the pre-commit hook fails (file token budget, CLAUDE.md size, format), fix the cause and
  commit again. Never `--no-verify`.

## 5. Merge into main and delete the worktree

From a worktree, run these in order, and stop at the first one that fails:

1. `git -C <main checkout> status --porcelain`. If it has local changes, those are probably another
   session's: ask before committing, stashing or copying them. Also check that it is on `main`.
2. `git -C <main checkout> merge --no-ff <branch>`. Conflicts in `backlog.md`, `progress.md` or
   the changelog: keep both sides; "Next ID" keeps the higher number.
3. `cd <main checkout>`, then `git worktree remove <worktree path>`. Never `--force`: if it
   refuses, the worktree has uncommitted files, so report them.
4. `git branch -d <branch>`. Never `-D`.

A branch without a worktree: switch to `main`, then do steps 2 and 4. After the merge, rerun the
checks from step 3 in the main checkout.

## 6. Push main

The close-out request is the approval to push main, and only main. If the user asked only to
"commit and merge", skip the push and say so.

- `git -C <main checkout> push origin main`. Never force-push.
- Rejected because origin moved: `git -C <main> pull --no-rebase origin main`, rerun the checks
  from step 3, then push. Merge conflicts you can't resolve with "keep both sides": stop and ask.

## 7. Report

**Start** the report with this line, before any summary, and repeat it at the start of every later
reply about this task. At the end of a long report users miss it:

`CLOSED T-<id>|<short task name> · merged into main at <sha> · pushed: yes|no · worktree: removed|none|kept (<why>)`

After it, keep the summary short, and say what is left: unrelated uncommitted files, skipped checks, or new
follow-up IDs.
