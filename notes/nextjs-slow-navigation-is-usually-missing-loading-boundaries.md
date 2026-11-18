# Slow navigation in Next.js is usually a missing loading boundary

An internal dashboard felt slow on every click. The proposed fix was a rewrite from Server Components to client components. The actual cause was three defaults, and the rewrite would have made it worse.

## What was wrong

- Every route was dynamic and none had a `loading.tsx`, a `<Suspense>` boundary or an `error.tsx`. A dynamic route is not prefetched unless it has a loading boundary, so nothing in the app was ever prefetched.
- The client cache lifetime for a dynamic segment defaults to zero, so going back to the page you just left fetched all of it again.
- With no loading boundary there is no streamed shell. A click left the old page on screen, showing nothing, until the entire next page had resolved. That is the "waiting on every click" feeling, literally.

## What fixed it

- A `loading.tsx` per route group, so links prefetch and clicks paint a shell immediately.
- `experimental.staleTimes` so recently visited dynamic pages are reused briefly.
- Independent server calls started concurrently instead of awaited one after another.
- Bookkeeping writes (last seen, audit rows) moved into `after()` so they stop delaying the response.
- Filters that only re-slice rows the page already has became local state instead of links that trigger a server round trip.

## What does not need fixing

Shared layouts are not refetched on client-side navigation. Only the changed segment is. Work in a layout is not the per-click cost.

## The habit

Before blaming a rendering model, read the framework's own table of what is prefetched and cached for the kind of route you have. The bundled docs in `node_modules/next/dist/docs/` match the version you are actually running.
