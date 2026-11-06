# GitHub

Read this file when the PR is on GitHub.

## Use the right host

`gh api` goes to github.com unless you say otherwise, even inside a clone from GitHub Enterprise. For a PR on another host, such as `mycompany.ghe.com`, set `GH_HOST` for every `gh` call, `gh api user` included: `GH_HOST=mycompany.ghe.com gh api user --jq .login`. Without it, you get the github.com login, the check for a pending review finds nothing, and a second review gets created.

## Read existing comments

Do this in step 4, before the review starts. Read the review comments and the conversation comments. Include the comments of the PR author.

## Link to a comment

Use the `html_url` of the comment.

## Check for a pending review first

Always do this before you post anything.

1. Get the current user: `gh api user --jq .login`
2. List the reviews: `gh api repos/{owner}/{repo}/pulls/{pr}/reviews --jq '[.[] | {id, node_id, state, user: .user.login}]'`
3. Look for `state == "PENDING"` by the current user.
4. If one exists, read its comments first. Do not repeat them.
5. A pending review is the user's own draft. Never delete it. Add your comments to it. Leave the submission to the user.

## Add comments to a pending review

There is no REST endpoint for this. `POST .../reviews/{id}/comments` returns 404. Use GraphQL. Make one call per comment, with the `node_id` of the review:

```
gh api graphql -f query='mutation($r:ID!,$p:String!,$b:String!,$l:Int!){addPullRequestReviewThread(input:{pullRequestReviewId:$r,path:$p,body:$b,line:$l,side:RIGHT}){thread{id}}}' -f r=<node_id> -f p=<path> -f b=<body> -F l=<line>
```

Keep the comments in a UTF-8 JSON file. Loop over it with `jq` from bash. This keeps the emoji correct.

## No pending review

Put all comments in one new review. Submit it yourself.

- `POST /repos/{owner}/{repo}/pulls/{pr}/reviews`
- Use a `comments` array. Each entry has its own `path`, `line`, `side` and `body`.
- Set `event: "COMMENT"`.
- Do not post separate review comments one by one. One call gives one grouped review, with one comment for each code element.

## Lines outside the diff

GitHub cannot attach an inline comment to a line that is not part of the PR diff. The API either rejects it or creates a comment with no visible place. For a finding about a file or line that the PR did not touch (for example a 🏕️ note), do not use a line comment. Post a general PR conversation comment. Name the file and line in the text.

## PowerShell

When you post comment bodies with `gh` from PowerShell, use single-quoted strings. In double-quoted strings, PowerShell treats the backtick as an escape character. This damages code spans and em-dashes in the posted comment.

## Check the result

Read the posted comment back before you tell the user that posting is done:
`gh api repos/{owner}/{repo}/issues/comments/{id} --jq .body`
Use the matching review-comment endpoint for review comments.