# A Vercel deployment can be blocked by the commit author, silently

**Symptom:** `vercel deploy --prod` prints "Building" and hangs. `vercel ls` shows the deployment as `UNKNOWN` indefinitely. `vercel inspect --logs` returns nothing. `vercel promote` answers only that the deployment is not ready (422).

## Cause

A deployment made from a git checkout carries the commit's author. If that author's email does not map to a team member with permission to deploy the project, the deployment is refused. The CLI does not say so.

The reason is visible only through the API:

```sh
curl -s -H "Authorization: Bearer $VERCEL_TOKEN" \
  "https://api.vercel.com/v13/deployments/<deployment-id>?teamId=<team-id>" \
  | jq '.readyState, .readyStateReason'
```

```
"BLOCKED"
"The deployment was blocked because the commit author doesn't have permission to create deployments for this project."
```

## How it happens in practice

- A developer has two email addresses, and the one in `git config` is not the one on their Vercel account.
- An automation or coding agent commits under its own identity.
- A repository is deployed from a machine whose global git identity belongs to someone else.

## Fix

Commit with an identity that is a member of the team, and set it per repository so it cannot drift:

```sh
git config user.email "member@example.com"
```

If the commits are local and unpushed, re-author them before deploying. If they are already shared, add a new commit by a permitted author rather than rewriting history.

## Lesson

When a platform shows a state with no reason, ask its API for the same object. The reason field often exists and is simply not rendered.
