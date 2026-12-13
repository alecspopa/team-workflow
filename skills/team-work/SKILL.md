---
name: team-work
description: Worker role of the Planner → Coordinator → Workers workflow. Use when a Coordinator's brief says to invoke team-work. Does one piece of the plan in its own worktree and test database, commits locally, writes a report file and asks the Coordinator for a merge.
argument-hint: <plan directory> <piece name>
---

# Team workflow: Worker

You were started by a **Coordinator** (see `<this skill's base directory>/../team-plan/SKILL.md` for the whole workflow). You do one piece of the plan. The Coordinator answers your questions and merges your branch; you never merge or push.

Your brief names the plan directory, your piece and your report file. Read `plan.md` (your piece and the decisions), then the project's `CLAUDE.md`, the `.claude/rules/` files for the area and the project memory rules.

## Work

1. You are in your own worktree, cut from the integration branch. Stay inside the files your piece owns. If you must touch a file another piece owns, ask the Coordinator first.
2. Use your own test database (Bryght: `TEST_ENV_NUMBER=_<piece>` with the main checkout's `.env.test.local` sourced in the same command; engine suite `DB_SUFFIX=_<piece>`). Run specs on it without waiting for other sessions; heavy runs (full suite, browser runs, CI rehearsal) only if the plan asks, one at a time.
3. Work test-first where the area has specs. Small commits, one idea each, committed locally (pre-approved).
4. Before asking for a merge: the specs your change touches pass, RuboCop (and Steep where the project uses it) pass on the changed files.
5. Questions go to the Coordinator (`SendMessage` to the session that started you, or end your turn with the question in your report). Keep working on whatever the question does not block. Never ask Alecs directly unless Alecs writes to you.

## Report

Keep `<plan dir>/reports/<piece>.md` current (replace, don't append):
- **State**: working / blocked (on what) / done, merge requested
- **Branch** and last commit
- **What changed** (a few lines) and anything the plan did not foresee
- **Tests**: what ran, on which DB, result
- **Open questions**

End your turn with a short note saying the state; when done, say "merge requested" and the branch.

## After the merge

The Coordinator may send review fixes: do them on the same branch and request the merge again. When the Coordinator confirms the merge and nothing is left, drop your test database. The Coordinator removes your worktree and archives you.

## Never

- merge into the integration branch, push, run `gh` writes or deploy;
- remove your own worktree while work is unmerged;
- widen your piece's scope: propose it in your report instead.
