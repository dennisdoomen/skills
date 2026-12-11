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

```json
{
  "query": "mutation($r:ID!,$p:String!,$b:String!,$l:Int!){addPullRequestReviewThread(input:{pullRequestReviewId:$r,path:$p,body:$b,line:$l,side:RIGHT}){thread{id}}}",
  "variables": { "r": "<node_id>", "p": "<path>", "b": "<body>", "l": <line> }
}
```

Write one such UTF-8 file per comment and post it with `gh api graphql --input <file>` (see "Write bodies to a file").

## No pending review

Put all comments in one new pending review. Do not submit it.

- `POST /repos/{owner}/{repo}/pulls/{pr}/reviews`
- Use a `comments` array. Each entry has its own `path`, `line`, `side` and `body`.
- Leave out `event`. The review then stays pending, so the user can check the comments on GitHub before anyone else sees them. The user submits it.
- Do not post separate review comments one by one. One call gives one grouped review, with one comment for each code element.

## Lines outside the diff

GitHub cannot attach an inline comment to a line that is not part of the PR diff. The API either rejects it or creates a comment with no visible place. For a finding about a file or line that the PR did not touch (for example a 🏕️ note), do not use a line comment. Put it in the `body` of the review, so everything stays in one review. Name the file and line in the text.

## Write bodies to a file

Always write the request to a UTF-8 JSON file and pass it with `gh api ... --input <file>`. Never pass comment bodies as inline arguments. PowerShell mangles quotes and backticks in inline arguments, which damages code spans, em-dashes and emoji in the posted comment.

## Check the result

Read the posted comments back before you tell the user that posting is done. They are review comments, so use the review-comment endpoint:
`gh api repos/{owner}/{repo}/pulls/comments/{id} --jq .body`
