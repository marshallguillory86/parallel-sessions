# Decisions

The first four were made in 0.1.0 and are recorded here from the [README](../README.md), [CONTRIBUTING](../CONTRIBUTING.md) and [changelog](../CHANGELOG.md).

- **ADR-001: overlapping paths stop the run (0.1.0).** Two threads that edit the same directory cause merge conflicts, so `fanout` refuses the plan instead of warning.
- **PDR-001: the plan comes first (0.1.0).** No worktree is created until a plan says which thread owns which paths.
- **PDR-002: a person attends every session (0.1.0).** The tool prints the commands to run. It never opens a terminal or merges a pull request.
- **ADR-002: cleanup never discards work (0.1.0).** A worktree with uncommitted changes or unmerged commits is kept and reported.
- **ADR-003: a pull request runs the tests once; a release runs them on every Python version (2026-12-29).** The cost is that a fault on Python 3.12 or 3.13 alone is found at release time, not on the pull request.
