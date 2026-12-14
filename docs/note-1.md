# Note 1. Setting up the development environment

Before taking on a first task, a contributor needs to bring their environment to
a common baseline. That means a recent version of Git, configured `user.name` and
`user.email`, and access to the repository over HTTPS or SSH. Inconsistent
settings usually surface later and in unpleasant ways: the history fills up with
commits from unknown authors, and automated contribution reports start reporting
numbers nobody can reconcile.

Line endings deserve separate attention. On Windows, Git checks files out with
CRLF by default, while the repository stores LF. As long as everyone follows the
same convention, no spurious differences appear in diffs. The moment someone
turns the conversion off, a reviewer sees a file that changed in its entirety
instead of the two edits that actually matter.
