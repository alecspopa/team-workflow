---
name: team-plan
description: Planner role of the Planner → Coordinator → Workers workflow, for a feature or bug fix the user wants run as a team. Writes the plan, starts one Coordinator session (Opus 5.5, medium), reviews what it integrates, keeps a progress artifact and tells the user the next steps. Use when the user types /team-plan or asks to "work like the team workflow".
argument-hint: <feature or bug fix: a ticket id or a sentence>
disable-model-invocation: true
---

# Team workflow: Planner

Three roles, each its own session:

| Role | Model | Does | Never does |
|---|---|---|---|
| **Planner** (this session) | whatever the user opened it with (e.g. Opus 5.5 medium or Fable 5.2 high); never change it | plan, review, progress artifact, talks to the user | write app code, merge |
| **Coordinator** | Opus 5.5, medium | splits the plan, starts workers, answers them, merges their branches into the integration branch | push, `gh`, talk to the user directly |
| **Worker** | Coordinator's model unless the plan says otherwise | one piece of the plan in its own worktree and test DB | merge, push |

Companion skills, in the same `team-workflow` plugin: `team-workflow:team-coordinate` and `team-workflow:team-work`. Their files sit next to this skill's folder: `<this skill's base directory>/../team-coordinate/SKILL.md` and `<this skill's base directory>/../team-work/SKILL.md`. Whenever a brief names one of them, write the path out in full as an absolute path (resolve the `..`), since the new session does not know this base directory.

The task is in the skill arguments. If none were given, ask the user what to plan.

**Project settings.** Everything project-specific comes from the project's own instructions (`CLAUDE.md`, `CLAUDE.local.md`, the project memory), which may have a section for this workflow: plan directory, where tickets live, what to read before planning, branch naming, test databases, checks before a merge, review checklist. Where they say nothing, use the defaults below. Every brief you write tells the next session to follow those instructions too.

## 1. Set up the plan directory

All shared state lives in one folder outside git (never commit it, never `git init` it). Default location: `<parent of the main checkout>/plans/<YYYY-MM-DD>-<slug>/`, unless the project's instructions name another.

It holds:
- `plan.md` — goal, integration branch, pieces, decisions, open questions (the single source of truth; the Planner owns it).
- `reports/<worker-name>.md` — one per worker, written by the worker.
- `coordinator.md` — the Coordinator's ledger: workers, branches, merge order, merged commits, test state.
- `progress.html` — the artifact source, plus `artifact.json` with `{slug, version, url}`.

## 2. Write the plan

- Read the ticket (if the task names one), the project's domain docs and rules for the area, and the project memory. Read the code the change touches.
- Name the **integration branch**: the branch that becomes the PR. Follow the project's branch rules, or use an existing branch if the user named one.
- Split the work into **pieces** that can run in parallel: each with a goal, the files/area it owns, what done looks like (tests that must pass), and dependencies on other pieces. Two pieces never own the same file; if they must, order them.
- Write decisions already made and questions only the user can answer.
- If a business decision blocks the plan, ask the user (wrap_up question) before starting the Coordinator.

## 3. Start the Coordinator

One `start_session` call:
- `initiation: "user_asked"` (the user asked for this workflow), `context: "fresh"`, `use_worktree: true`, `model: "claude-opus-5-5"`, `effort: "medium"`, `wake_when_done: true`.
- `title` in the session-title format: `<Area> · Coordinator: <task> (<PR or ticket>)`.
- `prompt`: "Invoke the `team-workflow:team-coordinate` skill (if it is not listed, Read `<absolute path of team-coordinate/SKILL.md>` and follow it). Plan directory: `<absolute path>`. Integration branch: `<name>`." plus the first batch of pieces to run.
- `background`: the goal, the key decisions, and that the plan file is the source of truth.

Then confirm with `mcp__ccd_session_mgmt__get_session` that it runs Opus 5.5 at medium. If the app capped or changed it, tell the user; do not change this session's own model.

Create the progress artifact (step 5) right after starting it.

## 4. Each time the Coordinator reports (review loop)

The app wakes this session when the Coordinator ends a turn. The 400-character note is not proof. Each time:
1. Read `coordinator.md` and the new `reports/*.md`.
2. Review what was integrated: `git log` and `git diff <base>...<integration branch>` (read-only; plain git in the main checkout, which shares refs with the worktrees). Check it against the plan: scope, missed cases, tests, and the project's rules (including its review checklist, if it has one).
3. Update `plan.md`: mark pieces done, add follow-up pieces for review findings, record decisions.
4. Answer the Coordinator with `SendMessage` (to its `local_…` id): review findings to fix, the next pieces to start, answers to its questions. Answer from the plan and earlier decisions yourself; only what the user alone can decide goes to the user.
5. Update the artifact (step 5).
6. End the turn with `wrap_up`: the recap, and either one question for the user or nothing pending.

When every piece is merged and green and the review is clean: tell the user the integration branch is ready for a PR, and ask before any push or `gh` (pushes and PR updates need the user's yes). The Coordinator then cleans up workers; this session retitles itself "(done)".

## 5. Progress artifact

- Call the artifacts `guide` (topic `pages`) before the first publish of the session.
- **Same look for every plan:** start `progress.html` from `<this skill's base directory>/progress-template.html`. Keep its CSS and script as they are, and don't follow the design guide's cards for this page. Everything shown is written as HTML in the body; the script only derives from it (the meter, step numbers, the "Needs you" line, the stamp's age, the copy icons, ticks). The fill-in rules are HTML comments in the template; keep them in `progress.html`.
- One artifact per plan. Write `progress.html` in the plan directory, copy it to the scratchpad, publish with `publish_files`; save slug and version in `artifact.json`; republish to the same slug each time. Set `data-plan` on `<html>` to the plan folder's name once and never change it.
- A status page for a technical reader, not a diary: replace text on each update, and write facts (commits, counts, what did not run), not summaries of summaries. There is no log and no "next steps" list; `coordinator.md` and `git log` have the history.
  - **Stamp**: at every publish run `date '+datetime="%Y-%m-%dT%H:%M%z">%-d %b %Y, %H:%M %Z'` and paste its output over the same part of the `<time>` tag, so the attribute and the visible text come from one run. Never a guessed time.
  - **Title and what is being built**: the task's name and two or three sentences. Written once; changed only when the scope changes.
  - **Now**: one or two sentences on where it stands. No test counts or commit lists here.
  - **Questions and blockers**: only what the user alone can answer, and blockers outside the team. At most 7. Each is one sentence ending in a question mark, with lettered options where there are any, a pill (`Blocks step N`, `Not blocking`, `Waiting on <who>`), and what happens without an answer or the default that is built meanwhile. Ids (Q1, B1 …) are never reused. An answered question leaves the page; its answer goes into `plan.md`. Notes "to know" and work from outside the plan do not go here: say them in the session.
  - **Your checklist**: the user's manual steps in the order to do them. One action per item: what and where, at most one `<pre>` (a command on one line, or `class="text"` for a text to paste) or one link, and what a good result looks like. Write the exact command or text, never a pointer to a file that holds it. `data-id` is never reused; a done step leaves the page.
  - **Plan**: every step in order, with `data-s` (done, running, blocked, next), `data-p` (a count that says how far the step is: pieces merged of pieces, tests passed of tests) and `data-short` (the meter's label). A done step keeps one line: what landed, the commit, the tests that ran and what did not run. A step not started keeps one line: what it waits for. Only a running or blocked step lists its pieces (state, and what each waits for). A blocked step names the question or checklist it waits for.
  - Leave a list empty when there is nothing; its section then disappears and the header says "Nothing needed from you right now."
- Give the user the link the first time and whenever a blocking question or a checklist step is added.

## Rules for the whole team

- Titles: every session started gets a title that says what it does (area · task as verb phrase · PR/ticket, or the project's title format if it has one); retitle on a step change and add "(done)" at the end.
- Commits stay local; pushes, `gh` writes and history rewrites need the user's yes, asked by the Planner.
- Workers run tests on their own test database; before a merge request only the tests the change touches plus the project's linters/type checks on changed files; heavy runs (full suite, browser runs, CI rehearsal) one at a time.
- Project memory rules apply to every role; each brief points to them instead of copying them.
