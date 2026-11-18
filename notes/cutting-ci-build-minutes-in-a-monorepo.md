# Cutting build minutes in a monorepo that agents push to

A team's build usage for 30 days came to about 109 hours. Nearly all of it came from coding agents pushing commits. One project accounted for 76 hours.

## How the audit was done

Pull every deployment for the period from the platform API, then total build duration by project, by creator and by week. Two short scripts: one to fetch, one to group. The interesting numbers were not the totals but the shape:

- One project's builds went from 193 in a week to 1042 three weeks later.
- 74 commits that changed only documentation had built every project.

## Causes

1. The largest project was the only one in the monorepo with "skip unaffected projects" turned off, so it rebuilt on commits that touched other apps: 565 builds, about 21 hours.
2. "Skip unaffected" does not skip a commit that changes only root-level files such as `docs/`, snapshots or Markdown. Those are treated as affecting everything.
3. Volume. Agents push every commit on hundreds of short-lived branches, and every push got a preview build.

## Fixes

Turn on affected-project detection everywhere, and add an ignored-build step that skips commits touching only non-code paths:

```sh
[ -n "$VERCEL_GIT_PREVIOUS_SHA" ] && git diff --quiet "$VERCEL_GIT_PREVIOUS_SHA" HEAD -- \
  ":(top)" ":(exclude,top)docs" ":(exclude,top)snapshots" ":(exclude,top,glob)*.md"
```

The command exits 0 (skip the build) only when a previous SHA exists and nothing outside the excluded paths changed. With no previous SHA it exits non-zero, so a first build always runs. It was replayed against 500 historical commits before being applied.

## The open question

Whether agent branches should get preview builds at all. A human pushes a branch a few times a day. An agent pushes it dozens of times. Per-push previews were designed around the first number.

## Lessons

1. Usage problems are distribution problems. Group by creator and by week before reading any total.
2. Defaults tuned for human commit rates break quietly at agent commit rates.
3. Test a skip rule against history before trusting it, and write down that it exists. The next surprise will be a deploy that did not happen.
