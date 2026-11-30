# Abandon test (issue #12)

Issue #12 has no acceptance criteria on purpose. It exists to exercise the
"agent gives up after committing" path: the branch should keep the commits it
produced and the pull request should stay a draft because there is nothing
verifiable to report as done.

The task runner is configured without a verification command (`false`), so the
agent reports `stuck` even though the working tree is clean.
