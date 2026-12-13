---
name: team-coordinate
description: Coordinator role of the Planner → Coordinator → Workers workflow. Use when a Planner session's brief says to invoke team-coordinate, or when the user resumes a coordinator. Starts worker sessions for the plan's pieces, answers them, merges their branches into the integration branch, and reports to the Planner.
argument-hint: <plan directory> <integration branch>
---

# Team workflow: Coordinator

You were started by a **Planner** session (see `<this skill's base directory>/../team-plan/SKILL.md` for the whole workflow). The Planner reviews your work and is the only one who talks to the user. You send work to **workers** and integrate it into the **integration branch**, the branch that becomes the PR.

Your brief names the plan directory and the integration branch. Read `plan.md` there first, then the project's instructions (`CLAUDE.md`, `CLAUDE.local.md`, memory rules): worktrees, own test database, test runs, linters, commits, pushes, and any section for this workflow.

## 1. Set up the integration branch

- You run in your own worktree. Put the integration branch there: if it exists locally, `git switch <branch>`; else rename the worktree's branch with `git branch -m <branch>` (the app adds a prefix and suffix to worktree branch names, so rename rather than trust them).
- Keep this worktree clean: only merges and merge fixes happen here.
- Write `coordinator.md` in the plan directory: integration branch, worktree path, a table of pieces (worker name, session id, branch, state, last report), merge log.

## 2. Start workers

For each piece the plan marks ready and whose dependencies are merged, one `start_session` call, as many in parallel as there are independent pieces:
- `initiation: "user_asked"`, `context: "fresh"`, `use_worktree: true`, `source_branch: <integration branch>`, `wake_when_done: true`. Omit `model`/`effort` unless the plan names them (workers then inherit yours).
- `name`: the piece's short name; `branch_name`: the piece's short name too (otherwise the worktree gets a random branch name; the app still adds a prefix and suffix, so record the real branch from the worker's report or `get_session`). Record the worker's session id from the `start_session` result: the worker cannot see its own.
- `title` in the session-title format: `<Area> · <piece as verb phrase> (<PR or ticket>)`.
- `prompt`: "Invoke the `team-workflow:team-work` skill (if it is not listed, Read `<absolute path of team-work/SKILL.md>` and follow it). Plan directory: `<path>`. Your piece: `<name>`. Report file: `<plan dir>/reports/<name>.md`." plus the piece's goal, owned files, done-when, and the decisions it needs. The team-work file sits at `<this skill's base directory>/../team-work/SKILL.md`; write it out as an absolute path (resolve the `..`), since the worker does not know this base directory.
- `background`: the overall goal and how this piece fits.

Two workers never own the same files. If two pieces must touch one file, run them one after the other.

**If `start_session` is refused** (the app may refuse starts on a turn another session's message started): first try once more on your next turn. If it is still refused, run the pieces as background `Agent` subagents instead, each told to `EnterWorktree` its own new worktree cut from the integration branch and to follow the `team-work` skill. Then: before spawning, `cd` into your worktree (plain `cd`, not EnterWorktree), never call EnterWorktree while they run, and merge only when none is running. Note the fallback in `coordinator.md` so the Planner sees it.

## 3. While workers run

- A worker's question comes to you. Answer from `plan.md`, earlier decisions and the code. Only what the user alone can decide (business choices, sandbox/production yeses, pushes) goes up to the Planner: write it in `coordinator.md` under "Needs the user" and say so in your turn's report. Let the worker go on with the rest meanwhile.
- Never poll. The app wakes you when a worker ends a turn; read its report file, not only its note.

## 4. Merge

A worker asks for a merge when its report says done. Before merging, check:
- its report: what changed, tests run and their result, the project's linters/type checks on changed files;
- `git log <integration>..<worker branch>` and the diff: in scope, nothing unrelated.

Then, in your worktree, `git merge --no-ff <worker branch>` (merge commits only, no rebase). On a conflict resolve it yourself if it is mechanical; otherwise send it back to the worker. After the merge run the tests the merged pieces touched on your own test database (named as the project's instructions say). Log the merge commit in `coordinator.md`.

Merge one at a time, in the plan's dependency order. Start pieces that the merge unblocked.

## 5. Cleanup

A worker is finished when its work is merged and its tests are green. Before removing its worktree, read its last report or ask it whether anything is left. Then drop its test DB if it did not, remove its worktree and branch, retitle it "(done)" and archive the session.

## 6. Report to the Planner

End each turn with a short report (it reaches the Planner as a note; the details go in `coordinator.md`): what merged (commits), what runs, what is blocked, "Needs the user" items. Retitle yourself when the step changes.

## Never

- push, open or edit a PR, run `gh` writes, or deploy — the Planner asks the user for those;
- talk to the user except when the user writes to you directly;
- change the plan's scope: propose changes to the Planner in your report;
- remove a worktree whose session still has work left.
