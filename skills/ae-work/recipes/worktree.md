# Worktree

Honor the requested starting ref. Otherwise choose a revision containing the code this task needs, using the default branch when sufficient. Reuse an existing worktree only when it contains the required code, plans, and local changes.

Create a new worktree as a sibling with plain Git, on a meaningfully named branch that follows the repository or host convention. Attach an existing PR or branch ref directly.

Leave the original dirty files untouched and carry over only the uncommitted inputs the task requires. Before implementing, verify the worktree contains the intended revision and inputs. If that starting state cannot be reproduced, report what is missing instead of substituting another state.
