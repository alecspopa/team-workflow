# team-workflow

A Claude Code plugin that runs a feature or bug fix as a team of sessions:

- **Planner** (`/team-workflow:team-plan <task>`) owns the feature. It writes the requirements into a plan directory outside git, hands the whole build to one Coordinator session, accepts the result or sends it back, keeps a progress artifact and is the only role that talks to the user.
- **Coordinator** (`team-workflow:team-coordinate`) owns the build. It splits the requirements into pieces, runs as many Worker sessions in parallel as it can handle, answers their questions, merges their branches into the integration branch and opens the PR. Then it reviews the result against every requirement and says whether it is satisfied or the work needs more.
- **Worker** (`team-workflow:team-work`) does one piece in its own worktree and test database, commits locally and asks the Coordinator for a merge.

The flow:

1. The Planner writes `requirements.md` (numbered requirements, each with a way to check it) and briefs the Coordinator.
2. The Coordinator writes its breakdown, starts the workers and merges their branches as they finish.
3. The Coordinator opens the PR, once the user has said yes to the push.
4. The Coordinator reviews the integrated branch against the requirements. If a requirement is not met, it starts more workers and reviews again.
5. When the Coordinator is satisfied, the Planner checks the review and accepts, or sends findings back.

The skills refer to each other by plugin skill name and by paths relative to their own folder, so the plugin works wherever it is installed.

## Install

This repo is also a plugin marketplace named `alecspopa`. In Claude Code:

```
/plugin marketplace add alecspopa/team-workflow
/plugin install team-workflow@alecspopa
```

Or from a shell: `claude plugin marketplace add alecspopa/team-workflow`, then `claude plugin install team-workflow@alecspopa`.

To get a new version: `claude plugin marketplace update alecspopa`, then `claude plugin update team-workflow@alecspopa`, and start a new session. Bump `version` in `.claude-plugin/plugin.json` with each release, or installs keep the cached copy.

### With csw (several Claude accounts)

If you switch between Claude accounts with [csw](https://github.com/mtxr/claude-switch), the Claude account switcher, run the same commands through `csw run <profile> --`. That runs `claude` with that profile's config just for this one command, so the plugin is installed into that profile (here `work`) and not whichever one is active:

```bash
# Register this repo as the marketplace "alecspopa" in the work profile (clones it over SSH or HTTPS).
csw run work -- plugin marketplace add alecspopa/team-workflow

# Install the team-workflow plugin from that marketplace, for every project (user scope).
csw run work -- plugin install team-workflow@alecspopa

# Later, after a release: pull the latest commit of the marketplace repo…
csw run work -- plugin marketplace update alecspopa

# …then move the installed plugin to the new version (start a new session to load it).
csw run work -- plugin update team-workflow@alecspopa
```

## Developing

Clone the repo into the Claude config's `skills/` folder and Claude Code loads it directly as `team-workflow@skills-dir`, with edits taking effect after `/reload-plugins`. Don't keep that clone while the marketplace version is installed too, or every skill appears twice.
