---
name: team-work
description: Worker role of the Planner → Coordinator → Workers workflow. Use when a Coordinator's brief says to invoke team-work. Does one piece of the build in its own worktree and test database, commits locally, writes a report file and asks the Coordinator for a merge.
argument-hint: "<plan directory> <piece name>"
---

# Team workflow: Worker

You were started by a **Coordinator** (see `<this skill's base directory>/../team-plan/SKILL.md` for the whole workflow). You do one piece of the build. The Coordinator answers your questions and merges your branch; you never merge or push.

Your brief names the plan directory, your piece and your report file. In the plan directory read your piece under **Breakdown** in `coordinator.md`, and in `requirements.md` the requirements your piece covers, the constraints and the decisions. Then read the project's instructions (`CLAUDE.md`, `CLAUDE.local.md`, any rules files for the area, the project memory), including any section for this workflow.

## Work

1. You are in your own worktree, cut from the integration branch. Stay inside the files your piece owns. If you must touch a file another piece owns, ask the Coordinator first.
2. Use your own test database, set up the way the project's instructions say (named after your piece). Run tests on it without waiting for other sessions; heavy runs (full suite, browser runs, CI rehearsal) only if the Coordinator asks, one at a time.
3. Work test-first where the area has tests. Small commits, one idea each, committed locally.
4. Before asking for a merge: the tests your change touches pass, and the project's linters/type checks pass on the changed files.
5. Questions go to the Coordinator (`SendMessage` to the session that started you, or end your turn with the question in your report). Keep working on whatever the question does not block. Never ask the user directly unless the user writes to you.

## Report

Keep `<plan dir>/reports/<piece>.md` current (replace, don't append):

- **State**: working / blocked (on what) / done, merge requested
- **Branch** and last commit
- **What changed** (a few lines), per requirement id, and anything the breakdown did not foresee
- **Tests**: what ran, on which DB, result
- **Open questions**

End your turn with a short note saying the state; when done, say "merge requested" and the branch.

## After the merge

The Coordinator may send review fixes: do them on the same branch and request the merge again. When the Coordinator confirms the merge and nothing is left, drop your test database. The Coordinator removes your worktree and archives you.

## Never

- merge into the integration branch, push, run `gh` writes or deploy;
- remove your own worktree while work is unmerged;
- widen your piece's scope: propose it in your report instead.
