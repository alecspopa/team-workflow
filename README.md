# team-workflow

A Claude Code plugin that runs a feature or bug fix as a team of sessions:

- **Planner** (`/team-workflow:team-plan <task>`) writes the plan into a plan directory outside git, starts one Coordinator session, reviews what it integrates, keeps a progress artifact and is the only role that talks to the user.
- **Coordinator** (`team-workflow:team-coordinate`) splits the plan into pieces, starts one Worker session per piece, answers their questions and merges their branches into the integration branch.
- **Worker** (`team-workflow:team-work`) does one piece in its own worktree and test database, commits locally and asks the Coordinator for a merge.

The skills refer to each other by plugin skill name and by paths relative to their own folder, so the plugin works wherever it is installed.

## Install

It lives in the Claude config's `skills/` folder (`~/.claude.work/skills/team-workflow`), where Claude Code loads it as `team-workflow@skills-dir`. Edits take effect in a new session, or after `/reload-plugins`.

## Project-specific parts

Some steps name Bryght conventions (plan folder under `~/Work/bryght/plans/`, `TEST_ENV_NUMBER` test databases, branch prefixes, the user's name). Other projects follow their own `CLAUDE.md` and memory rules in those places.
