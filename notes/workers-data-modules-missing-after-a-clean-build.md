# A Worker deployed cleanly and threw "Module not found" on the first request

A full-stack app on Cloudflare Workers renders PDFs on the server, so the Worker imports its fonts as data modules:

```ts
import interRegular from "./fonts/Inter-Regular.bin";
```

Local checks were green, `vite build` exited 0 and `wrangler deploy` uploaded without a complaint. The first request that reached a route importing that code failed. `wrangler tail` showed:

```
GET https://app.example.com/api/... - Exception Thrown
[ERROR] Error: Module not found: file:///bundle/assets/DMSans9pt-Bold-xRjGvizU.bin
      at Object.fetch (src/server/entry.ts:56:60)
```

Nothing before production could have caught it. The dev server and the test runner resolve the import from the source tree. Only the built output was wrong, and the chunk that imports the fonts is loaded with a dynamic `import()` inside the fetch handler, so the Worker started and answered routes that never loaded it.

## What the build did

Stack: Vite 8.4.2, `@cloudflare/vite-plugin` 1.72.1, TanStack Start 1.170.1, wrangler 4.173.1.

After a bare `vite build`:

```
$ ls dist/server/assets/*.bin | wc -l
0
$ ls dist/client/assets/*.bin | wc -l
9
```

The server chunk still contained `import dmSansBold from "./DMSans9pt-Bold-xRjGvizU.bin"`. The file it pointed at was in the other output directory.

I put a probe plugin in front of the others to see when the files went missing. It printed each environment's `viteMetadata.importedAssets` in `writeBundle`, and counted the files on disk in a `buildApp` hook with `order: "post"`:

```
PROBE env=client importedAssets.bin=9 emitted.bin=9
PROBE env=ssr importedAssets.bin=9 emitted.bin=9
PROBE after-buildApp-hooks server.bin=9 client.bin=9
```

So the server build did emit all nine modules, and they were still there when my hook ran. They were gone when the build finished. The step that runs in between is the Cloudflare plugin's own `buildApp` handler. For every Worker environment it takes the paths in `importedAssets` and transfers them to the client output directory, so that assets a Worker imports are served as static files. When the client directory already has a file with that name, it deletes the Worker's copy:

```js
if (fs.existsSync(dest)) {
	if (!preserveOriginalAssets) fs.unlinkSync(src);
} else {
	fs.renameSync(src, dest);
}
```

That is the right thing for an image or a stylesheet. It is the wrong thing for a data module, which the Worker imports by relative path and which must be uploaded next to the chunk that imports it. Here the client build had produced the same nine hashed file names first, so the delete branch ran and the build log said nothing about it.

A plain Worker project with only the Cloudflare plugin does not behave this way. The same import, the same plugin version and the same probe gave:

```
PROBE env=ssr importedAssets=none
```

and the `.bin` stayed in the Worker output. In that project the plugin's additional-modules step emits the file and nothing records it as an imported asset. In the full-stack build the same modules are recorded as imported assets in both environments. I did not trace which plugin in the stack adds them, so treat this as a property of the combination and check your own output.

## The fix

A post-build step reads the server chunks, finds every relative import of a non-JavaScript module, and copies back the ones that are missing. It fails the build when one cannot be found, so the failure moves from the first production request to the build.

```js
import { copyFileSync, existsSync, readdirSync, readFileSync } from "node:fs";
import { join } from "node:path";

const server = "dist/server/assets";
const client = "dist/client/assets";
const pattern = /["']\.\/([A-Za-z0-9._-]+\.(?:bin|wasm|txt))["']/g;

const wanted = new Set();
for (const file of readdirSync(server)) {
	if (!/\.(?:js|mjs)$/.test(file)) continue;
	const text = readFileSync(join(server, file), "utf8");
	for (const match of text.matchAll(pattern)) wanted.add(match[1]);
}

const missing = [];
let restored = 0;
for (const name of wanted) {
	const target = join(server, name);
	if (existsSync(target)) continue;
	const source = join(client, name);
	if (!existsSync(source)) {
		// Bundled libraries mention fixture names such as "./data.txt"
		// that are not modules this app imports.
		if (/\.bin$/.test(name)) missing.push(name);
		continue;
	}
	copyFileSync(source, target);
	restored += 1;
}

if (missing.length > 0) {
	console.error(`Server modules missing from the build: ${missing.join(", ")}`);
	process.exit(1);
}
console.log(`Restored ${restored} server module(s).`);
```

```json
"build": "vite build && node scripts/restore-server-modules.mjs",
"deploy": "pnpm build && wrangler deploy"
```

```
$ node scripts/restore-server-modules.mjs
Restored 9 server module(s).
$ ls dist/server/assets/*.bin | wc -l
9
```

Two things to keep in mind with this fix:

- `deploy` has to go through `build`. A deploy script that calls `vite build` directly skips the step and ships the broken output again.
- The fonts are also in the client output, which means they are publicly served static assets. That was true before the fix and is fine for fonts. It would not be fine for a data module that holds anything private, so look at `dist/client` before assuming a server-only import stays on the server.

## What I check now

- List the build output before the first deploy of anything that imports `.bin`, `.wasm` or `.txt` modules: every relative import in the server chunks should resolve to a file that exists.
- After a deploy, request one route for each lazily loaded part of the Worker. A health check on `/` proves only that the entry module loaded.
- Keep `wrangler tail` open during that first pass. The exception names the exact file.

## The same deploy, one error earlier

The first upload of that Worker was refused before it got this far. It declared a new Durable Object class the old way:

```json
"migrations": [{ "tag": "v1", "new_classes": ["Thread"] }]
```

```
[ERROR] A request to the Cloudflare API (/accounts/<account>/workers/scripts/<worker>) failed.

  Creating new key-value backed Durable Object namespaces is no longer supported on this account. Please create a namespace using a `new_sqlite_classes` migration instead. [code: 10099]
```

The change is one word, and it is free only before the first successful deploy:

```json
"migrations": [{ "tag": "v1", "new_sqlite_classes": ["Thread"] }]
```

The class kept using `ctx.storage.get`, `put`, `delete` and `setAlarm` unchanged. The key-value API works on a SQLite-backed object, so no code moved. The local runtime had accepted `new_classes` without comment.
