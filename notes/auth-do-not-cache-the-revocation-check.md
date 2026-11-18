# Do not cache the revocation check to make a page faster

A platform with single sign-on made one promise to its administrators: revoking a grant, disabling an account or ending a session takes effect on the very next page load. It kept that promise the simple way. Every page render asks the identity provider whether the token is still good.

That costs two calls per render, around 150 to 220 ms each. When an app felt slow, those calls were the obvious thing to cache.

## Why not

Caching them across requests would have made revocation eventual instead of immediate, in an app that held a credential vault. The saving was a few hundred milliseconds. The cost was the one security property the platform advertised. A performance fix inside one app is the wrong place to change a contract that every app relies on.

## What was safe

Run the two calls concurrently instead of one after the other. Both need only the request's access token. Start the second without awaiting, await the first, then await the second. Both still run on every page load, and a whole round trip disappears from every render.

One detail matters: the call that is started early must resolve to null on failure rather than reject, so that a redirect triggered by the first call does not leave an unhandled rejection behind.

## The general rule

Before optimising a call, ask what guarantee it implements. If the answer is a security or correctness guarantee, the options are to make it cheaper or to run it in parallel. Skipping it is a change to the guarantee, and that decision belongs to whoever owns the guarantee, not to whoever owns the page.
