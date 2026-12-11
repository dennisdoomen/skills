---
name: address-review-comments
description: >
  Address review comments on your own PR (GitHub or Azure DevOps): fix the code, fold the fix into the
  commit it belongs to, push to the fork, reply on each thread and resolve it. Use this skill whenever
  the user asks to address, fix, process or follow up on reviewer comments, or to rebase a PR and
  handle a reviewer's comment. For verifying someone else's rework, use check-rework instead.
---

# Address review comments

## 1 — Read the open threads

- GitHub: `GH_HOST=<host> gh api graphql` with `reviewThreads` on the PR. Take the thread `id`, `isResolved` and first comment. Also read the PR reviews and the REST comments (`pulls/{n}/comments`) for context.
- Azure DevOps: authenticate with a personal access token (PAT) with Basic auth. Read the PAT straight from where it is stored, such as the operating system's credential store. Do not use `git credential fill`: Git Credential Manager may hand out a Microsoft sign-in token instead, which gets a 401 on work items. Never use an admin identity, such as the Azure CLI login, because every call is then recorded under that account. Then list the PR threads through the REST API.

Skip resolved threads. If a comment is a question, an opinion or ambiguous, ask the user before changing code.

## 2 — Fix the code

Make the smallest change that fully answers the comment. Check the fix against the whole PR, not only the line the reviewer pointed at.

## 3 — Put the fix in the right commit

Create a backup branch first: `git branch backup/<branch>`. Then use the `fixup-commits` skill to fold the change into the commit it belongs to. Do not add a "Address review comments" commit. Verify with `git diff backup/<branch>..HEAD` that only the intended change differs.

## 4 — Push to the fork

Push to `origin` only (see the remote rules in `create-commits-and-pr`). Use `--force-with-lease=<branch>:<old-sha>` after a rewrite, never plain `--force`. Never push to `upstream`.

## 5 — Reply, then resolve each fixed thread

Reply briefly in the thread: what was wrong and what changed. Then resolve it.

Start every reply with `🤖 `. The replies are posted under the user's name, so readers must be able to tell that Claude wrote them. This also applies to answers on question threads.

- GitHub reply: `GH_HOST=<host> gh api -X POST repos/{owner}/{repo}/pulls/{n}/comments/{commentId}/replies -f body='...'`
- GitHub resolve:
  ```
  GH_HOST=<host> gh api graphql -f query='mutation{resolveReviewThread(input:{threadId:"PRRT_..."}){thread{isResolved}}}'
  ```
- Azure DevOps: add a comment to the thread, then set the thread `status` to `fixed` (or `closed`).

Resolve only threads you fixed. Leave a thread open when the reviewer's question needs their answer, or when you disagree. The reviewer's "changes requested" review stays until they re-review; say so in the report.

## 6 — Report

List each thread with a link, what was changed, and whether it is resolved. Mention the PR still needs re-review.
