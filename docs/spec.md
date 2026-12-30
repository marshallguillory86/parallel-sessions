# Specification

What the commands do. "Test" names the test in `tests/test_cli.py` that holds it; "CI" is the end-to-end job in `.github/workflows/ci.yml`; "none" means no test holds it yet.

| Id | Behaviour | Held by |
| --- | --- | --- |
| S1 | A plan with fewer than 3 or more than 5 threads is refused. | `test_rejects_two_threads`, `test_rejects_six_threads` |
| S2 | A thread without an id, branch, goal or owned paths is refused. | `test_rejects_missing_goal`, `test_rejects_missing_owns` |
| S3 | Two threads with the same id or branch are refused. | `test_rejects_duplicate_ids`, `test_rejects_duplicate_branch_names` |
| S4 | Two threads whose owned paths are the same, or one inside the other, are refused. Names that only start alike are accepted. | `test_rejects_identical_owned_paths`, `test_rejects_prefix_overlap`, `test_accepts_substring_but_not_prefix` |
| S5 | The plan template is a valid plan. | `test_example_plan_is_valid` |
| S6 | `fanout` creates one worktree and branch per thread, and `status` lists them. | CI |
| S7 | `converge --no-push` prints the commands and pushes nothing. | CI runs it; its output is not checked |
| S8 | `fanout` refuses a repository with uncommitted changes, and a worktree that already exists. | none |
| S9 | `cleanup` keeps a worktree with uncommitted changes or unmerged commits. | none |

## Known difference

The README says pull requests are ordered by `merge_order`. `converge` goes through the worktrees by thread number and does not read `merge_order`, so the two differ when a plan's order is not its numbering.
