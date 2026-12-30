# Architecture

One Python package with no runtime dependencies, and one skill file that tells Claude Code how to use it.

| Part | Where | What it does |
| --- | --- | --- |
| Command line | `src/parallel_sessions/cli.py` | `fanout`, `status`, `converge` and `cleanup` |
| Skill | `skills/parallel-sessions/SKILL.md` | Helps write the plan, then runs the command line |
| Plan template | `templates/plan.toml.example` | The starting point for a plan |

## How it works

1. `fanout` reads `plan.toml`, checks it, and creates one git worktree and one branch per thread under `worktrees/`. It writes `THREAD_BRIEF.md` in each and hides that file from `git status` through git's `info/exclude`.
2. The person works in each worktree.
3. `converge` pushes each branch that has new commits and opens one pull request for it.
4. `cleanup` removes the worktrees that have no uncommitted changes and whose commits are in `origin`'s main branch. It keeps the rest and says why.

There is no saved state: every command reads the worktrees and git as they are. Git does all repository work, and the GitHub command line (`gh`) opens the pull requests.
