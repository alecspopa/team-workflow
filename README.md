# team-workflow

A Claude Code plugin that runs a feature or bug fix as a team of sessions:

- **Planner** (`/team-workflow:team-plan <task>`) writes the plan into a plan directory outside git, starts one Coordinator session, reviews what it integrates, keeps a progress artifact and is the only role that talks to the user.
- **Coordinator** (`team-workflow:team-coordinate`) splits the plan into pieces, starts one Worker session per piece, answers their questions and merges their branches into the integration branch.
- **Worker** (`team-workflow:team-work`) does one piece in its own worktree and test database, commits locally and asks the Coordinator for a merge.

The skills refer to each other by plugin skill name and by paths relative to their own folder, so the plugin works wherever it is installed.

## Install

This repo is also a plugin marketplace named `alecspopa`. In Claude Code:

```
/plugin marketplace add alecspopa/team-workflow
/plugin install team-workflow@alecspopa
```

Or from a shell: `claude plugin marketplace add alecspopa/team-workflow`, then `claude plugin install team-workflow@alecspopa`.

To get a new version: `claude plugin marketplace update alecspopa`, then `claude plugin update team-workflow@alecspopa`, and start a new session. Bump `version` in `.claude-plugin/plugin.json` with each release, or installs keep the cached copy.

## Developing

Clone the repo into the Claude config's `skills/` folder and Claude Code loads it directly as `team-workflow@skills-dir`, with edits taking effect after `/reload-plugins`. Don't keep that clone while the marketplace version is installed too, or every skill appears twice.
