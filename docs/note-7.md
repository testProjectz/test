# Note 7. Working with issues

An issue is the place where a task exists before anyone writes code for it. A
usable issue names the observed problem rather than a guessed solution: "export
times out on accounts with more than ten thousand rows" tells the next reader
something, while "add pagination to export" has already chosen an answer and
hidden the question. Reproduction steps, expected behaviour and actual behaviour
belong in the body, because the person who picks the task up is rarely the person
who filed it.

The second half of the practice is keeping the tracker honest. An issue that no
longer matters is closed with a one-line reason rather than left to rot, and an
issue being worked on is linked from the pull request so the two stay in step.
Analytics over a repository leans on exactly this hygiene: the gap between when
an issue was opened and when its pull request merged is only meaningful if
issues are closed when the work is actually done.
