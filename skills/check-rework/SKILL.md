---
name: check-rework
description: "Verify that the author of a pull request properly addressed every code review comment, on GitHub or Azure DevOps. Use when asked to check rework, verify review feedback, or see whether a PR is ready for another look. Reports problems with links to the threads and changes nothing itself."
---

# Check rework

Verify that all comments from the code review were addressed properly. Check that the requested changes were made, that questions were answered, and that suggestions were considered. Do not only check that the author changed something: check that the change is right and fully answers the comment.

Do not change anything yourself. Only report.

For each comment that was not addressed properly, give a short summary of the problem and a link to the thread, so the author can find it at once.

## Thread links

- GitHub: use the `html_url` of the review comment. On GitHub Enterprise, set `GH_HOST=<host>` for every `gh` call.
- Azure DevOps: `https://dev.azure.com/{org}/{project}/_git/{repo}/pullRequest/{prId}?discussionId={threadId}`. Authenticate with a personal access token (PAT) and Basic auth, never with an admin identity such as the Azure CLI login.
