# The deploy uploaded more than the build

**Impact:** for months, every deployment of several private apps stored the project's source, and in one app two env files, where any member of the hosting team could read them. In the same week a different project served its whole repository as public static files for about three hours. Request logs showed nobody fetched them.
**First diagnosis:** deploy the build output instead of the source and the problem is gone. The first build-output deploy carried more secret files than the source deploys it was meant to replace.
**Stack:** Next.js 16 (Turbopack), the Vercel CLI, a hosting team with owners outside the engineering group.

## What it looked like

The request was small: the hosting dashboard has a Source tab on every deployment, people outside engineering are owners of that team, and the source should not be readable there. The build output is fine to show.

There were three separate ways the source was getting there. Each one was found only by listing what a deployment actually held.

## 1. A plain CLI deploy uploads the folder, not the repository

`vercel deploy` from a checkout sends the working directory to be built remotely. The Source tab of the production deployment listed the app's code, as expected, and also two env files used for migrations and tests (a database URL, the auth signing secret, a mail API key) and the local folders that coding agents keep in a checkout. The 178 earlier deployments of that project held the same kind of upload.

Nothing about this is hidden. It is simply never looked at: the deploy succeeds, the site works, and the file list is two clicks away from anything anyone opens.

## 2. A prebuilt deploy can carry the project inside a function

The fix looked obvious. Build locally, upload only the output:

```sh
vercel pull --yes --environment=production
vercel build --prod --yes
vercel deploy --prebuilt --prod
```

The test deployment had no `app/`, no `lib/`, no TypeScript. Its server function did contain four `.env*` files copied from the checkout. It was never promoted.

A second app showed the larger version of the same thing: every function carried the whole project. The cause was one line that read a logo from disk:

```js
fs.readFileSync(path.join(process.cwd(), p))
```

Next.js decides which files a function needs by tracing what the code can read. A path built from `process.cwd()` and a variable can be any file in the project, so Turbopack includes the project. This reproduces in a four-file app on Next.js 16.5.0. The trace for the route that reads the file, next to a route that does not:

```
/api/logo: 119 traced files, 9 from the project itself
   NOTES.md
   app/api/logo/route.js
   app/api/plain/route.js
   app/layout.js
   app/page.js
   assets/logo.txt
   lib/secret-logic.js
   package-lock.json
   package.json
/api/plain: 110 traced files, 0 from the project itself
```

The list comes from `.next/server/app/api/logo/route.js.nft.json`. Two things about it are worth knowing:

- It is specific to the bundler. The same app built with `next build --webpack` traced nothing from the project. An app that was clean before a bundler change can stop being clean with no change to its own code.
- A narrower expression traces a narrower set. `path.join(process.cwd(), "assets", name)` pulled in only `assets/`.

The small reproduction did not pull in dotfiles, so it does not explain the env files in the first test deployment. That part is recorded as observed, not as understood, and the defence below does not depend on understanding it.

## 3. A git-connected project with no root directory serves the repository

A different project was a static page in a subfolder, protected by a sign-in check in that subfolder's middleware. It was deployed by CLI from the subfolder. At some point the project had also been connected to its repository, with the root directory left empty.

Two pushes to the main branch then produced git deployments built from the repository root. With no framework detected there, the host treated the repository as a static site: every file had a public URL, and the middleware, which lived one level down, was not in front of any of them. It stayed that way for about three hours.

The hosting platform keeps request logs. They showed two requests in that window, both for `/`: the platform's own crawler and the check that found the problem.

## Why it was hard to see

- Every deploy succeeded and every site worked. None of the three produces a warning.
- "Prebuilt" sounds like a property of the upload. It is a property of the command. What the output contains is decided by the build, and the build reads the folder it runs in.
- The CLI deploy and the git connection were two independent ways to publish the same project, set up at different times. Each was correct alone.

## Fix

**Build in a tree that has nothing to leak.** A detached worktree at the commit being released has no env files and no local folders, whatever the tracer decides to include:

```sh
git worktree add --detach ../release-build <sha>
cd ../release-build && npm ci
vercel pull --yes --environment=production
vercel build --prod --yes
rm -f .vercel/.env.production.local
```

**Read the output before uploading it.** Each function's file list is in its `.vc-config.json`. Anything outside dependencies and build output should be an asset the app really reads:

```sh
find .vercel/output/functions -name .vc-config.json -print0 \
  | xargs -0 jq -r '.filePathMap // {} | keys[]' | grep -v -E '(^|/)(node_modules|\.next)/' | sort -u
```

**Fix the trace at the call, and name the assets.** The comment tells Turbopack not to follow the expression, and the include puts back the files the route needs:

```js
fs.readFileSync(path.join(/* turbopackIgnore: true */ process.cwd(), p))
```

```js
// next.config.mjs
export default { outputFileTracingIncludes: { "/api/logo": ["./assets/**"] } }
```

After that change the reproduction traces one project file, `assets/logo.txt`.

**Deploy without taking traffic, test, then promote.**

```sh
vercel deploy --prebuilt --archive=tgz --prod --skip-domain --yes
```

**Check what was stored.** The deployment's file list is available from the API. For an archive upload, a deployment that holds source shows it as `src/.vercel/source.tgz.part*`, and the parts can be downloaded and opened:

```sh
curl -s -H "Authorization: Bearer $VERCEL_TOKEN" \
  "https://api.vercel.com/v6/deployments/<deployment-id>/files?teamId=<team-id>"
curl -s -H "Authorization: Bearer $VERCEL_TOKEN" \
  "https://api.vercel.com/v7/deployments/<deployment-id>/files/<file-uid>?teamId=<team-id>" | jq -r .data | base64 -d
```

**For the git-connected project:** set the root directory to the subfolder, and add a root `.vercelignore` that allows only that subfolder, so a wrong setting later has nothing else to serve.

**Rotating the keys** in the uploaded env files was raised as its own decision, because changing an auth signing secret signs every user out and needs a time chosen for it.

## Two fixes that made things worse

- `outputFileTracingExcludes` looks like the tool for "leave my source out". Its patterns match anywhere in a path. A pattern like `./components/**` also matched a `components` directory inside the framework's own package, the build stripped it, and every route of that app failed for eight minutes. Narrow the trace at the call instead of subtracting from it afterwards.
- An ignored-build step that runs `git diff` against the previous commit, added to skip unneeded builds on the git-connected project, failed in the platform's checkout and turned every deployment into an error. A build filter that can error is a build that can stop.

## Making it a rule the machine keeps

A written rule ("prebuilt only") lasted until the first deploy by an agent that had not read it. The rule is now enforced where the command runs:

- every installed copy of the CLI is a wrapper that reads the real arguments, environment and directory, and refuses a deploy to the protected team that has no `--prebuilt`, or whose `.vercel/output` contains project source, an env file or a source map;
- a pre-command hook in the coding agent refuses the routes around the wrapper (`npx`, `dlx`, running the CLI's entry file with `node`);
- a timer reinstalls the wrapper, because upgrading the CLI overwrites it.

It does not cover deploys from other machines or a git connection made in the dashboard. Those are written down as limits, not left to be discovered.

## Lessons

1. "Deployed and working" says nothing about what was uploaded. List the files of one deployment per project and read the list.
2. Build output is not a subset you choose. A file tracer includes whatever your code could read, and one dynamic path can mean everything. Build in a tree where everything is safe to include.
3. Two ways to publish one project are two configurations to keep correct. Find out whether a project is git-connected before assuming the CLI is the only door.
4. Prefer the fix that removes the cause at one line over the setting that subtracts from the result. The subtraction is the one that takes production down.
5. A rule that agents must follow belongs in the command path, with a test suite, not in a document.
