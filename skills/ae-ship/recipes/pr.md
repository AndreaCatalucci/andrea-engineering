# Pull request

Confirm the intended work on the current branch. Commit remaining requested changes when needed, push the branch, and create or update its pull request against the repository's normal base branch.

Before opening a PR whose diff is large (roughly 400 changed lines or more, without lockfiles and generated files) or grew well past its estimate, run the `simplify-pr` skill if it is installed. The PR request covers its cuts that keep the behavior: apply and verify them instead of stopping after the audit. Leave cuts that trade something away unmade and open the PR. Then list each one in your reply as a decision for the user, with what it would remove and what it would give up. Smaller diffs skip this.

Get the title and body from the `write-pr` skill when its description covers this repository. Otherwise write a concise title and body covering the problem, resulting behavior, and meaningful limitations, with issue-closing syntax for an identified issue. State what was not done or not tested as exactly that.

Pass the body as a file. Open a draft only when asked. For images, reference each as `![alt](./shot.png)` relative to the body file and add `--attach <path>` to `gh pr create` or `gh pr edit`; gh uploads them and rewrites the references.

Return the PR URL and whether checks are pending, passing, or failing.
