# Azure DevOps

Read this file when the PR is on Azure DevOps.

Authenticate with a personal access token (PAT) with Basic auth. Read the PAT straight from where it is stored, such as the operating system's credential store. Do not use `git credential fill`: Git Credential Manager may hand out a Microsoft sign-in token instead, which gets a 401 on work items. Never use an admin identity, such as the Azure CLI login, because every call is then recorded under that account. Build `$headers` from it.

## Read existing threads

Do this in step 4, before the review starts.

```
GET https://dev.azure.com/{org}/{project}/_apis/git/repositories/{repo}/pullRequests/{prId}/threads?api-version=7.1
```

Read all threads, including threads by the PR author. Do not repeat an observation that is already there.

## Link to a thread

```
https://dev.azure.com/{org}/{project}/_git/{repo}/pullRequest/{prId}?discussionId={threadId}
```

## Pending review

Check how your Azure DevOps setup treats this. As far as we know, the REST API has no draft review. A thread you post is visible at once. So do this instead:

1. Read the existing threads of the user.
2. Do not repeat or change them.
3. Reply to an existing thread with `POST .../threads/{threadId}/comments` when the point already exists there.
4. Post new points as new threads, after the user has confirmed.

## Post one thread per finding

```
POST https://dev.azure.com/{org}/{project}/_apis/git/repositories/{repo}/pullRequests/{prId}/threads?api-version=7.1
```

```json
{
  "comments": [ { "parentCommentId": 0, "commentType": "text", "content": "🔧🤖 ..." } ],
  "status": "active",
  "threadContext": {
    "filePath": "/src/Orders/OrdersApiFunctions.cs",
    "rightFileStart": { "line": 262, "offset": 1 },
    "rightFileEnd":   { "line": 262, "offset": 1 }
  }
}
```

- `filePath` is relative to the repository root. It **must start with `/`**.
- Use `rightFileStart` and `rightFileEnd` for added lines and for existing lines. Use `leftFileStart` and `leftFileEnd` for deleted lines.
- Leave out `threadContext` for a comment on the whole PR.
- Azure DevOps can attach a comment to a line outside the diff. So 🏕️ notes can be posted inline.
- **Send the body as UTF-8 bytes.** Otherwise the emoji prefix is damaged.

```powershell
$json  = $payload | ConvertTo-Json -Depth 6
$bytes = [Text.Encoding]::UTF8.GetBytes($json)
Invoke-RestMethod -Method Post -Uri $uri -Headers $headers -Body $bytes
```

## Check the result

GET the threads again. Check that the emoji and code spans are correct before you tell the user that posting is done.