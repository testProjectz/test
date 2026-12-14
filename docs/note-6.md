# Note 6. Writing commit messages

A commit message is read far more often than it is written, usually by someone
trying to understand why a line looks the way it does. The subject line states
what the commit does, in the imperative and under roughly seventy characters:
"fix off-by-one in page counter", not "fixed bug" and not "changes". When the
project uses a prefix convention such as `docs:` or `fix:`, the prefix carries
the category so the rest of the line can carry the substance.

The body is optional, and it exists to record what the diff cannot show: the
reason for the change, the alternatives that were rejected, the ticket that
prompted it. A good test is to imagine reading the message a year later, next to
a line of code that now looks wrong. If the message explains why that line was
deliberate, it has done its job; if it only restates the diff, the reader is no
better off than before.
