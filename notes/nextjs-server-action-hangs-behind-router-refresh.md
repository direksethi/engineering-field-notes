# A server action can hang forever behind router.refresh()

**Symptom:** a component stuck on its loading state with a clean console. No error, no failed request, and nothing in the network tab, because no request was ever sent.

## Cause

Next.js serialises server actions and router refreshes on one queue. If `router.refresh()` is called in the same tick as a state update whose effect then calls a server action, the action is queued behind the refresh. In the case that bit, the refresh never settled, so the action's POST was never issued and the awaited promise never resolved.

The concrete sequence: create a record, call `router.refresh()`, switch a panel to the new record. The panel's effect called a server action to load details and showed its skeleton forever.

## Fix

Do not refresh beside the state change that triggers a follow-up action. Await the action, then refresh:

```ts
void load(id).then(() => router.refresh());
```

A ref flag is the clean way to express "refresh once this has loaded" without adding a dependency that re-runs the effect.

## A relative of the same trap

Next.js patches `history.replaceState`. Calling it inside a `setState` updater produces React's "Cannot update a component (Router) while rendering a different component". Compute the next state above the `setState` call and write the URL beside it, not inside it.

## Debugging note

When a promise hangs and the network tab is empty, the request was never dispatched. Look for something upstream of the dispatch, not at the server.
