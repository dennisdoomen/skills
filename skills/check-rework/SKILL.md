---
name: check-rework
description: "Verify that the author of a pull request properly addressed every code review comment, on GitHub or Azure DevOps. Use when asked to check rework, verify review feedback, or see whether a PR is ready for another look. Reports problems with links to the threads and changes nothing itself."
---

# Check rework

Verify that all comments from the code review were addressed properly. Check that the requested changes were made, that questions were answered, and that suggestions were considered. Do not only check that the author changed something: check that the change is right and fully answers the comment.

Do not change anything yourself, and do not reply to or resolve threads. Only report.

## Reading the threads

- GitHub: `gh api graphql` with `reviewThreads` on the PR, plus the REST comments (`pulls/{n}/comments`) and reviews. On GitHub Enterprise, set `GH_HOST=<host>` for every `gh` call.
- Azure DevOps: list the PR threads through the REST API. Authenticate with a personal access token (PAT) and Basic auth, never with an admin identity such as the Azure CLI login.

Only check the threads that the user started: their own comments, and the comments an agent posted under their name. Decide by the author of the first comment in a thread. Leave out threads from other reviewers and system or pipeline threads, such as coverage reports.

## Report

Number every thread in the report with one running list (1, 2, 3, …) across all groups, so the user can refer to a thread by its number ("explain 2"). Do not restart the numbering per group. Put the threads that still need work first, then the done ones. Keep the same numbers in follow-up answers in the same session.

For each comment that was not addressed properly, give a short summary of the problem and a link to the thread, so the author can find it at once.

## Thread links

- GitHub: use the `html_url` of the review comment (`https://{host}/{owner}/{repo}/pull/{n}#discussion_r{commentId}`).
- Azure DevOps: `https://dev.azure.com/{org}/{project}/_git/{repo}/pullRequest/{prId}?discussionId={threadId}`.
