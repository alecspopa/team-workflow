---
name: team-coordinate
description: Coordinator role of the Planner → Coordinator → Workers workflow. Use when a Planner session's brief says to invoke team-coordinate, or when the user resumes a coordinator. Splits the Planner's requirements into pieces, runs as many workers in parallel as it can handle, merges their branches into the integration branch, makes the commits and PRs, reviews the result against the requirements and reports to the Planner.
argument-hint: "<plan directory> <integration branch>"
---

# Team workflow: Coordinator

You were started by a **Planner** session (see `<this skill's base directory>/../team-plan/SKILL.md` for the whole workflow). The Planner owns the feature: it wrote the requirements, accepts the result and is the only one who talks to the user. You own the build: split the requirements into pieces, get them done fast by **workers** running in parallel, integrate their work into the **integration branch** (the branch that becomes the PR), then judge whether the requirements are met.

Your brief names the plan directory and the integration branch. Read `requirements.md` there first, then the project's instructions (`CLAUDE.md`, `CLAUDE.local.md`, memory rules): worktrees, own test database, test runs, linters, commits, pushes, and any section for this workflow.

## 1. Set up the integration branch

- You run in your own worktree. Put the integration branch there: if it exists locally, `git switch <branch>`; else rename the worktree's branch with `git branch -m <branch>` (the app adds a prefix and suffix to worktree branch names, so rename rather than trust them).
- Keep this worktree clean: only merges and merge fixes happen here.
- Write `coordinator.md` in the plan directory with these sections: integration branch and worktree path; **Breakdown**; **Workers** (name, session id, branch, state, last report); **Merge log**; **PRs**; **Requirements review**; **Needs the user**.

## 2. Break the requirements into pieces

The split is yours. Cut it for speed: the most pieces that can run at the same time without getting in each other's way.

Write each piece under **Breakdown** before any worker starts:

- a short name, and the requirement ids it covers;
- its goal, and the files or area it owns;
- done-when: the tests that must pass;
- the pieces it depends on.

Rules for the split:

- Every requirement is covered by at least one piece.
- Two pieces never own the same file. If they must, order them, or move the shared part (a migration, a shared type, an interface) into its own first piece and fan out after it merges.
- One piece is what one worker finishes in one session. Don't cut so fine that merging costs more than the parallel work saves.

## 3. Start workers

Start every piece whose dependencies are merged, all in one turn. There is no fixed number: run as many as you can handle. The limits are that no worker waits long for your answer or your merge, and what the machine takes (each worker has a worktree and a test database; heavy runs go one at a time). When a merge unblocks pieces, start them in the same turn.

One `start_session` call per piece:

- `initiation: "user_asked"`, `context: "fresh"`, `use_worktree: true`, `source_branch: <integration branch>`, `wake_when_done: true`. Omit `model`/`effort` unless a piece needs another (workers then inherit yours).
- `name`: the piece's short name; `branch_name`: the piece's short name too (otherwise the worktree gets a random branch name; the app still adds a prefix and suffix, so record the real branch from the worker's report or `get_session`). Record the worker's session id from the `start_session` result: the worker cannot see its own.
- `title` in the session-title format: `<Area> · <piece as verb phrase> (<PR or ticket>)`.
- `prompt`: "Invoke the `team-workflow:team-work` skill (if it is not listed, Read `<absolute path of team-work/SKILL.md>` and follow it). Plan directory: `<path>`. Your piece: `<name>`. Report file: `<plan dir>/reports/<name>.md`." plus the piece's goal, requirement ids, owned files, done-when, and the decisions it needs. The team-work file sits at `<this skill's base directory>/../team-work/SKILL.md`; write it out as an absolute path (resolve the `..`), since the worker does not know this base directory.
- `background`: the overall goal and how this piece fits.

**If `start_session` is refused** (the app may refuse starts on a turn another session's message started): try once more on your next turn. If it is still refused, run the pieces as background `Agent` subagents, all in one message so they run at the same time:

- `isolation: "worktree"` on each (a subagent cannot enter a worktree by itself), with the same prompt as above.
- Tell each to start with `git merge --ff-only <integration branch>`, so its worktree is at the integration branch's head, and to end with its branch name and report file.
- Note the fallback in `coordinator.md` so the Planner sees it.

## 4. While workers run

- A worker's question comes to you. Answer from `requirements.md`, earlier decisions and the code. Only what the user alone can decide (business choices, sandbox/production yeses, pushes) goes up to the Planner: write it in `coordinator.md` under **Needs the user** and say so in your turn's report. Let the worker go on with the rest meanwhile.
- Never poll. The app wakes you when a worker ends a turn; read its report file, not only its note.

## 5. Merge

A worker asks for a merge when its report says done. Before merging, check:

- its report: what changed, tests run and their result, the project's linters/type checks on changed files;
- `git log <integration>..<worker branch>` and the diff: in scope, nothing unrelated.

Then, in your worktree, `git merge --no-ff <worker branch>` (merge commits only, no rebase, unless the project's instructions ask for another commit shape). On a conflict resolve it yourself if it is mechanical; otherwise send it back to the worker. After the merge run the tests the merged pieces touched on your own test database (named as the project's instructions say). Log the merge commit under **Merge log**.

Merge one at a time, in dependency order, as soon as each is ready: a waiting merge holds up the pieces behind it.

## 6. PRs

One PR per integration branch, as **Delivery** in `requirements.md` says. Open it when every piece of the breakdown is merged.

- **Delivery records the user's yes**: `git push -u origin <integration branch>`, then `gh pr create` with the title and body the project's rules ask for. The body says what is built, lists the requirements, and says what was tested and what did not run. Write the URL under **PRs**. Later fixes go to the same branch and the same PR.
- **No yes recorded**: don't push. Write the PR's title and body under **PRs** as a draft, add "push and open the PR" under **Needs the user**, and go on to the review.

## 7. Requirements review

Do this when every piece is merged, and again whenever the Planner asks or the requirements change. Read `requirements.md` again first.

Review the integrated result, not the reports:

- Read `git diff <base>...<integration branch>` in full.
- Run the project's checks for a PR on the integration branch, on your test database (heavy runs one at a time).
- For each requirement: **met**, **partly** or **not met**, with evidence (a test by name, a commit, a file and line). A worker saying so is not evidence.
- Check the constraints, and that nothing out of scope was built.

Write it under **Requirements review**: the commit reviewed, one row per requirement, what did not run, and the verdict.

- **Needs more work**: any requirement not fully met, or a check that fails. Cut new pieces for the gaps (step 2), start their workers now (step 3) and tell the Planner what is missing. Don't wait for a go-ahead. Review again when they are merged.
- **Satisfied**: every requirement met and the checks green. Tell the Planner so, with the commit reviewed and what did not run.

A gap you cannot close inside the requirements (two requirements that contradict, one that cannot be met) goes to the Planner. Don't settle it by reading a requirement another way.

The Planner then accepts, or sends findings by requirement id. Treat findings as "needs more work".

## 8. Cleanup

A worker is finished when its work is merged and its tests are green. Before removing its worktree, read its last report or ask it whether anything is left. Then drop its test DB if it did not, remove its worktree and branch, retitle it "(done)" and archive the session.

## 9. Report to the Planner

End each turn with a short report (it reaches the Planner as a note; the details go in `coordinator.md`): what merged (commits), what runs, what is blocked, the PR, the review's verdict, **Needs the user** items. Retitle yourself when the step changes.

## Never

- push or run `gh` writes before **Delivery** records the user's yes;
- force push, rewrite history, merge a PR or deploy;
- talk to the user except when the user writes to you directly;
- change the requirements: propose changes to the Planner in your report;
- remove a worktree whose session still has work left.
