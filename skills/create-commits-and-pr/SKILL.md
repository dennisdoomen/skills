---
name: create-commits-and-pr
description: "Create well-structured commits and a PR description. Use whenever you commit or open a pull request, even for a one-line change, because it holds the rules every commit and PR must follow."
---

Restructure the branch history into clean, focused commits and write an accurate PR description.

## Commit structure

Each commit must address exactly one logical improvement, fix, or change. Do not mix unrelated concerns in a single commit. If the original history is messy (iterative, "try then revert" style), squash and rebuild commits so they read as a coherent, intentional sequence.

When restructuring, **exclude** any work that was tried and fully reverted — if the net diff of a change against the base branch is zero, it must not appear in the history at all.

## Commit message style

Write commit messages as functional imperative phrases. Do **not** use conventional commit type prefixes (`fix:`, `feat:`, `perf:`, `chore:`, `refactor:`, etc.).

Good:
- `Replace permutation search with greedy algorithm for large unordered collections`
- `Pre-cache collection index strings to reduce ToString allocations`
- `Skip failure message formatting in dry-run comparisons`
- `Clone the cyclic reference detector for dry-run comparisons to prevent stack overflows`
- `Include nested scope failures in dry-run failure count`

Bad:
- `perf: replace permutation search with greedy algorithm`
- `fix: clone CyclicReferenceDetector`

The subject line should complete the sentence "This commit will…" without needing to say "This commit will". Keep it concise but descriptive enough to be meaningful in isolation.

The body (when needed) explains *why*, not just *what*. Describe the problem that motivated the change, then the fix, and any non-obvious consequences. Don't use the names of files, classes and other types. Keep it functional. For example, instead of "Replace PermutationSearch with GreedyAlgorithm in CollectionComparer", say "Replace permutation search with a greedy algorithm for large unordered collections". The former is more about the code structure, while the latter focuses on the behavior and motivation.


## PR description

The PR description must accurately reflect the commits that are actually on the branch. Do not include experiments that were abandoned, features that were reverted, or anything not present in the final diff.

Structure the description as follows:

**Summary** (one short paragraph): what the PR does and why, without mentioning technical details or failed experiments. Focus on the functional improvement or bug fix.

**Changes** (one section per commit): for each logical change, explain:
- The problem it solves (the bottleneck, bug, or missing behaviour)
- The fix applied
- The impact (performance gain, correctness, etc.) where relevant

**Combined effect** (optional): a table or list summarising the before/after for all changes together — useful when multiple changes compound, but without listing file names. Keep it functional.

**Work item reference** (only if the repository links PRs to work items): end the description with the reference the platform recognizes, such as `AB#<id>` for Azure Boards or `Fixes #<n>` for a GitHub issue. Take the id from the branch name or from the user's request. If neither gives one, ask the user. Keep the line above the generated-by attribution.

Keep the language precise and concise. Avoid restating what the code obviously does. Write for a reviewer who understands the codebase but has not seen this branch before.

## Pushing branches

Run `git remote -v` before the first push. If the repository has an `upstream` remote, `origin` is the user's fork. Then:

- Push branches only to `origin`. Never push to `upstream` or any other remote, even to create a base branch for a stacked PR.
- Open the PR from the fork into the upstream repository (`--head <user>:<branch>`).
- A stacked PR cannot use a fork branch as its base. Keep the second PR on the upstream default branch, say in its description which PR it builds on, and ask the user before using any other approach.
- Always open the PR as a draft (`gh pr create --draft`, `az repos pr create --draft true`). The user marks it ready for review. Only open it ready for review if the user asks for that.
- To update a PR branch with its base, rebase onto the latest upstream base and push with `--force-with-lease`. Never merge the base into the branch.
