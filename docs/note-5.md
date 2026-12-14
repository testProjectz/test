# Note 5. The release process

A release is a snapshot of `main` that has been given a name. The version is
recorded as a tag such as `v1.0`, and once published the tag is never moved:
external links, reports and builds must keep pointing at unchanged content. If a
release turns out to contain a bug, the next version is cut rather than the
previous one patched in place.

Release notes are assembled from the titles of the merged pull requests, which is
exactly why the earlier notes set expectations for them. When the titles are
meaningful, automatically generated release notes read like a normal changelog.
When they read "fix" and "update", the notes have to be rewritten by hand, and a
step that should take a minute stretches into half an hour.
