# Note 2. Repository structure

A directory layout is an agreement about where to look for things, not a matter
of taste. In this learning project it is deliberately minimal: the top-level
`README.md` answers the question "what is this", and the `docs/` directory
collects notes on process. Such a skeleton is easy to extend: once there is
code, `src/` appears next to it; once there are checks, `tests/` follows.

The main rule is that every file has one obvious home. As soon as a document
could sit equally well in two directories, the structure starts to drift, and a
few months later finding a file means grepping the whole tree. New directories
are therefore introduced deliberately and described in the README, rather than
appearing as a side effect of somebody else's pull request.
