# Note 4. The code review checklist

Review starts with the pull request description, not with the code. If the title
and the body do not make it clear which problem the change solves, there is no
point reading further: the reviewer cannot tell a deliberate decision from an
accidental mistake. The first item on the checklist is therefore that the
description answers "what" and "why", and that the size of the change matches a
single task.

The change itself comes next: clear names, no commented-out code or leftover
debugging, handled edge cases, tests covering the new behaviour. One checklist
item is about tone. A comment addresses the code rather than its author, and it
is phrased as a question or a suggestion when it concerns taste, and as an
explicit requirement when it concerns a bug waiting to happen.
