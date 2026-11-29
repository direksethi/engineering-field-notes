# Refreshed tokens kept a dead session

**Impact:** every coding agent session lost access to the internal tool server at the same moment. It would have happened again every week.
**First diagnosis:** the stored sign-in had expired. It had not: it was still refreshing without errors.

## What it looked like

Agent CLIs reach the tool server through one local relay process that owns the sign-in and refreshes it every six hours. One morning every session reported the server as not signed in. The relay disagreed:

- its health endpoint said signed in;
- every refresh grant returned 200 and a new access token;
- the token's audience, scopes, client and expiry were all correct;
- the tool server answered every call with 401: `This token is expired, revoked, or the account no longer has access.`

A fresh token, seconds old, refused as expired.

## Cause

Two lifetimes that nobody had put side by side:

| | Lifetime |
| --- | --- |
| Browser session at the identity provider | 7 days, extended while the browser is used |
| Refresh token | 30 days, extended by every refresh |

The provider stores, with each refresh token, the id of the browser session that created it, and copies that id into every access token it issues from that grant as the `sid` claim. The endpoint that resource servers call to validate a token refuses any token whose `sid` names a session that no longer exists or has expired.

That is the right behaviour for a web app: sign out, and the tokens die. For an unattended client it is a time bomb. The person signs in once in a browser and never opens the provider again. The session stops being extended. Seven days after its last use it expires. The refresh token carries on, and every token it produces is stamped with the id of a dead session.

So the real lifetime of a headless sign-in was the browser session's, about a week, whatever the refresh token said. The lockout came ten days after the sign-in: the session slides while it is used, so it outlived its seven days by a little.

The provider's own schema handled the neighbouring case. Deleting a session set the column to null on the refresh token (`on delete set null`), so an explicit sign-out left unattended clients working. An expired session is not deleted. It sits in the table, still referenced.

## Why it took a while to see

Each layer reported the truth about itself:

- The relay: refresh succeeded, so it is signed in.
- The tool server: signature valid, then the provider said no, so 401.
- The provider's token endpoint: the refresh token is valid, here is a token.
- The provider's validation endpoint: this `sid` is dead.

No single log contained the contradiction. It showed up only by taking a token that had just been issued and presenting it straight to the validation endpoint, outside both the relay and the tool server:

```sh
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $FRESH_TOKEN" "$USERINFO_ENDPOINT"
# 401
```

Decoding the token payload showed a `sid` claim, and the session it named had passed its expiry.

## Fix

On a `refresh_token` grant, before the provider handles it: if the presented refresh token points at a session that has expired, clear the reference. It is the same state a sign-out already produces.

It was kept deliberately narrow:

- Only for grants bound to a resource server, the unattended clients. Browser apps keep the weekly sign-in.
- Only the one presented token, found by the stored hash on a unique index. One indexed update per refresh.
- Never for revoked tokens.

Revocation is unchanged. The refresh grant still checks that the account and the client are enabled, and a revoked refresh token is still refused.

A review of the first draft found two faults, both of them the fix being wider than the bug: it would have removed the weekly sign-in for browser apps as well, and it scanned the whole token table on every refresh.

## Checking it

- Three new unit tests around the hook, next to the existing suite.
- The statement run against a throwaway Postgres with the provider's columns. It changed only the presented, resource-bound, unrevoked token whose session had expired, and left a browser grant, a live session, a revoked row and every other token alone.
- After deploying, a token refreshed through the new code was accepted. The session was alive at that point, so the expired case was not watched end to end in production. The database test is what covers it.

## What changed in the relay

The relay now tells this failure apart from an ordinary expiry. A 401 that survives a refresh and a retry means the upstream refused a token issued a moment ago, and its health endpoint stops answering 200 on the strength of a stored refresh token alone. That change is public in [mcp-token-relay](https://github.com/direksethi/mcp-token-relay#when-refreshing-succeeds-and-every-call-still-fails).

## Lessons

1. A sign-in lives as long as the shortest thing it is bound to. List every lifetime a token depends on, including the ones it inherits from how it was created.
2. "Refresh succeeded" is not "signed in". Health checks for a credential should spend it against the thing it is for.
3. When every layer is right and the result is wrong, take the artefact out of the pipeline and present it by hand to each layer in turn.
4. A foreign key that handles deletion says nothing about expiry. A row that is still there and no longer valid is the case that gets missed.
5. An unattended client should not inherit the lifetime of a human's browser session. Decide that when the client is designed, not when it locks itself out.
