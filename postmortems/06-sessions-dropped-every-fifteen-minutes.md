# Sessions dropped every fifteen minutes

**Impact:** every user of one internal app was returned to the sign-in screen four times an hour.
**First diagnosis:** a cookie problem. It was not.

## What it looked like

Users signed in, worked, and a quarter of an hour later were bounced to sign-in. Signing in again worked instantly. The app's log said it was "treating the request as signed out", which pointed at the session cookie.

## Cause

The identity provider issued access tokens with a 15 minute lifetime and expected clients to refresh them. The app used its auth library's helper to get a current access token. That helper looked the provider up among the library's built-in social providers. The identity provider was registered through the library's generic OAuth plugin, not as a built-in.

While the token was still valid, the helper returned it unchanged, and everything looked correct. The moment the token expired, the same call threw "provider is not supported". The app caught the error, interpreted "could not get a token" as "not signed in", and redirected.

The bug was invisible in development and in every test that finished in under 15 minutes.

## Fix

The app does the refresh itself:

1. Read the account row the auth library already stores (access token, expiry, refresh token).
2. If the access token is spent, POST `grant_type=refresh_token` to the provider's token endpoint, taken from the discovery document, using the client authentication method the provider requires.
3. Store the new tokens.
4. If a concurrent request lost the race on a rotating refresh token, re-read the row instead of failing.

## Reproducing it on demand

Waiting 15 minutes per attempt is no way to debug. Force the condition:

```sql
update account set "accessTokenExpiresAt" = now() - interval '5 minutes' where ...;
```

Load a page, then confirm the row has a new expiry.

## Lessons

1. A helper that returns the right answer on the happy path and throws on the first refresh has never been exercised. Token expiry needs a test that expires a token.
2. "Signed out" is a conclusion, not an observation. Log the reason the token could not be obtained, separately from the decision to redirect.
3. Any bug with a period equal to a configured lifetime is that lifetime. Fifteen minutes on the dot is a clue, not a coincidence.
4. Refreshing a token does not weaken revocation, provided each page load still asks the provider whether the grant is alive. Keep those two mechanisms separate.
