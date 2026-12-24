---
name: team-plan
description: Planner role of the Planner → Coordinator → Workers workflow, for a feature or bug fix the user wants run as a team. The Planner owns the feature. It writes the requirements and the brief, hands the whole build to one Coordinator session (Opus 5.6, medium), asks it to review the result against the requirements, accepts it or sends it back, keeps a progress artifact and talks to the user. Use when the user types /team-workflow:team-plan or asks to "work like the team workflow".
argument-hint: "<feature or bug fix: a ticket id or a sentence>"
disable-model-invocation: true
---

# Team workflow: Planner

Three roles, each its own session:

| Role | Model | Owns | Never does |
|---|---|---|---|
| **Planner** (this session) | whatever the user opened it with (e.g. Opus 5.6 medium or Fable 5.2 high); never change it | the feature: requirements, brief, acceptance, progress artifact, talking to the user | write app code, split the work, merge |
| **Coordinator** | Opus 5.6, medium | the build: splits the requirements into pieces, runs as many workers in parallel as it can handle, merges their branches, makes the commits and PRs, reviews the result against the requirements | change the requirements, talk to the user directly |
| **Worker** | Coordinator's model unless the Coordinator says otherwise | one piece in its own worktree and test DB | merge, push |

You say **what** must be true when the feature is done. The Coordinator decides **how** the work is split and run. Don't do its job: no pieces, no file ownership, no picking what runs next.

Companion skills, in the same `team-workflow` plugin: `team-workflow:team-coordinate` and `team-workflow:team-work`. Their files sit next to this skill's folder: `<this skill's base directory>/../team-coordinate/SKILL.md` and `<this skill's base directory>/../team-work/SKILL.md`. Whenever a brief names one of them, write the path out in full as an absolute path (resolve the `..`), since the new session does not know this base directory.

The task is in the skill arguments. If none were given, ask the user what to plan.

**Project settings.** Everything project-specific comes from the project's own instructions (`CLAUDE.md`, `CLAUDE.local.md`, the project memory), which may have a section for this workflow: plan directory, where tickets live, what to read before planning, branch naming, test databases, checks before a merge, review checklist. Where they say nothing, use the defaults below. Every brief you write tells the next session to follow those instructions too.

## 1. Set up the plan directory

All shared state lives in one folder outside git (never commit it, never `git init` it). Default location: `<parent of the main checkout>/plans/<YYYY-MM-DD>-<slug>/`, unless the project's instructions name another.

It holds:

- `requirements.md` — what is being built and how to tell it is done. The single source of truth for scope; only the Planner edits it.
- `coordinator.md` — the Coordinator's file: breakdown into pieces, workers, merge log, PRs, requirements review, what needs the user.
- `reports/<piece>.md` — one per worker, written by the worker.
- `progress.html` — the artifact source, plus `artifact.json` with `{slug, version, url}`.

## 2. Write the requirements

Read the ticket (if the task names one), the project's domain docs and rules for the area, and the project memory. Read the code the change touches. Then write `requirements.md`:

- **Goal**: what is built and for whom, in two or three sentences.
- **Requirements**: numbered `R1`, `R2` … Each is one behaviour that can be checked, with how to check it (a test, a command, what to see on screen). Ids are never reused.
- **Constraints**: the project's rules for this area, and what must not change.
- **Out of scope**: what is left out on purpose.
- **Decisions**: what is already decided, each with its reason.
- **Delivery**: the integration branch (the branch that becomes the PR) and its base, following the project's branch rules or the branch the user named; how many PRs (one unless the user wants more); whether the user has said yes to pushing and opening the PR, and what that yes covers.
- **Open questions**: only what the user alone can answer.

Write facts about the feature, such as "R3 needs the migration from R1", but not how to split or order the work.

If a business decision blocks the requirements, ask the user (wrap_up question) before starting the Coordinator. Ask now too whether the Coordinator may push and open the PR when the work is integrated; record the answer under **Delivery**.

## 3. Hand off to the Coordinator

One `start_session` call:

- `initiation: "user_asked"` (the user asked for this workflow), `context: "fresh"`, `use_worktree: true`, `model: "claude-opus-5-6"`, `effort: "medium"`, `wake_when_done: true`.
- `title` in the session-title format: `<Area> · Coordinator: <task> (<PR or ticket>)`.
- `prompt` (the brief): "Invoke the `team-workflow:team-coordinate` skill (if it is not listed, Read `<absolute path of team-coordinate/SKILL.md>` and follow it). Plan directory: `<absolute path>`. Integration branch: `<name>`. The build is yours: split `requirements.md` into pieces, run as many workers in parallel as you can handle, integrate their work, open the PR as **Delivery** allows, then review the result against every requirement and report whether you are satisfied or it needs more work."
- `background`: the goal, the key decisions, and that `requirements.md` is the source of truth.

Then confirm with `mcp__ccd_session_mgmt__get_session` that it runs Opus 5.6 at medium. If the app capped or changed it, tell the user; do not change this session's own model.

Create the progress artifact (step 6) right after starting it.

## 4. While the Coordinator builds

The app wakes this session when the Coordinator ends a turn. The 400-character note is not proof. Each time:

1. Read `coordinator.md`.
2. Answer the Coordinator's questions with `SendMessage` (to its `local_…` id), from the requirements and earlier decisions. Only what the user alone can decide goes to the user.
3. Record every answer that changes scope in `requirements.md` (a new decision, a changed or added requirement) and tell the Coordinator which ids changed. Never change scope in a message only.
4. Update the artifact (step 6).
5. End the turn with `wrap_up`: the recap, and either one question for the user or nothing pending.

Don't review diffs piece by piece and don't choose the next pieces. That is the Coordinator's build.

## 5. Requirements review and acceptance

When the Coordinator reports that everything is integrated:

1. **Ask for the review.** If `coordinator.md` has no requirements review of the integration branch's current head, send the Coordinator: "Review the integration branch against `requirements.md`. For each requirement say met or not met, with evidence. Then say whether you are satisfied or it needs more work." Ask again after any change to the requirements.
2. **Needs more work**: the Coordinator starts the workers for the gaps itself. Wait for its next report.
3. **Satisfied**: accept as the owner. Read the review, then check its evidence against `git log` and `git diff <base>...<integration branch>` (read-only; plain git in the main checkout, which shares refs with the worktrees) and the project's review checklist, if it has one. A review is a claim, not proof.
4. If you disagree, send the findings back by requirement id. The Coordinator plans the fix; you don't write pieces.
5. When you accept: tell the user what was built, what was tested and what did not run, with the PR link if there is one. If the PR waits for the user's yes, ask now; record the yes under **Delivery** and tell the Coordinator, which pushes and opens it.

The Coordinator then cleans up the workers; this session retitles itself "(done)".

## 6. Progress artifact

- Call the artifacts `guide` (topic `pages`) before the first publish of the session.
- **Same look for every plan:** start `progress.html` from `<this skill's base directory>/progress-template.html`. Keep its CSS and script as they are, and don't follow the design guide's cards for this page. Everything shown is written as HTML in the body; the script only derives from it (the meter, step numbers, the "Needs you" line, the stamp's age, the copy icons, ticks). The fill-in rules are HTML comments in the template; keep them in `progress.html`.
- One artifact per plan. Write `progress.html` in the plan directory, copy it to the scratchpad, publish with `publish_files`; save slug and version in `artifact.json`; republish to the same slug each time. Set `data-plan` on `<html>` to the plan folder's name once and never change it.
- A status page for a technical reader, not a diary: replace text on each update, and write facts (commits, counts, what did not run), not summaries of summaries. There is no log and no "next steps" list; `coordinator.md` and `git log` have the history.
  - **Stamp**: at every publish run `date '+datetime="%Y-%m-%dT%H:%M%z">%-d %b %Y, %H:%M %Z'` and paste its output over the same part of the `<time>` tag, so the attribute and the visible text come from one run. Never a guessed time.
  - **Title and what is being built**: the task's name and two or three sentences. Written once; changed only when the scope changes.
  - **Now**: one or two sentences on where it stands. No test counts or commit lists here.
  - **Questions and blockers**: only what the user alone can answer, and blockers outside the team. At most 7. Each is one sentence ending in a question mark, with lettered options where there are any, a pill (`Blocks step N`, `Not blocking`, `Waiting on <who>`), and what happens without an answer or the default that is built meanwhile. Ids (Q1, B1 …) are never reused. An answered question leaves the page; its answer goes into `requirements.md`. Notes "to know" and work from outside the plan do not go here: say them in the session.
  - **Your checklist**: the user's manual steps in the order to do them. One action per item: what and where, at most one `<pre>` (a command on one line, or `class="text"` for a text to paste) or one link, and what a good result looks like. Write the exact command or text, never a pointer to a file that holds it. `data-id` is never reused; a done step leaves the page.
  - **Plan**: every step in order: "Requirements", then the Coordinator's steps as its breakdown in `coordinator.md` gives them, then "PR", "Requirements review" and "Acceptance". Each has `data-s` (done, running, blocked, next), `data-p` (a count that says how far the step is: pieces merged of pieces, requirements met of requirements) and `data-short` (the meter's label). A done step keeps one line: what landed, the commit, the tests that ran and what did not run. A step not started keeps one line: what it waits for. Only a running or blocked step lists its pieces (state, and what each waits for). A blocked step names the question or checklist it waits for.
  - Leave a list empty when there is nothing; its section then disappears and the header says "Nothing needed from you right now."
- Give the user the link the first time and whenever a blocking question or a checklist step is added.

## Rules for the whole team

- Titles: every session started gets a title that says what it does (area · task as verb phrase · PR/ticket, or the project's title format if it has one); retitle on a step change and add "(done)" at the end.
- Commits stay local until the user says yes. The Planner asks the user and records the yes in `requirements.md` under **Delivery**; the Coordinator then pushes and opens the PR. Force pushes, history rewrites, merging a PR and deploys each need their own yes.
- Workers run tests on their own test database; before a merge request only the tests the change touches plus the project's linters/type checks on changed files; heavy runs (full suite, browser runs, CI rehearsal) one at a time.
- Project memory rules apply to every role; each brief points to them instead of copying them.
