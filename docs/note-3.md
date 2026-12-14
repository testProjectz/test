# Note 3. Branch naming conventions

A branch name is the first thing a reviewer sees in the list of pull requests,
so it should convey the substance of the change rather than its position in a
queue. On a real project a `type/short-description` scheme works well:
`feature/export-csv`, `fix/login-timeout`, `docs/release-process`. In this
learning repository the branches are named `feature-1` … `feature-5` on purpose,
because that makes them easy to match against the generated test data.

The second convention concerns lifetime. A branch lives exactly as long as a
single task needs: it is cut from a fresh `main`, receives one or two meaningful
commits, passes review and merges back. Long-lived branches accumulate
divergence from the main line, and instead of reviewing a change the team ends
up untangling merge conflicts that could have been avoided.
