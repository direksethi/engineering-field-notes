# Engineering field notes

Postmortems and working notes from building and running AI-heavy products with a small team: shared Postgres on small instances, Next.js on Vercel, single sign-on across many internal apps, model spend, and fleets of coding agents that commit more often than people do.

Each note records something that actually went wrong or was actually slow, what the first diagnosis was, why it was wrong, and what fixed it. Company, client and people details are removed. The mechanisms, error messages, SQL and commands are real.

Written by [Direk Sethi](https://direksethi.com).

## Postmortems

| | What broke | The lesson in one line |
| --- | --- | --- |
| 01 | [Per-role pooler pools oversubscribed the database](postmortems/01-pooler-pools-oversubscribed-the-database.md) | A limit that is "per something" needs the multiplication written down. |
| 02 | [A session-level SET leaked through the transaction pooler](postmortems/02-a-session-set-leaked-through-the-pooler.md) | On a transaction pooler there is no such thing as "my session". |
| 03 | [A test teardown stalled production authentication](postmortems/03-a-test-teardown-stalled-production-auth.md) | A separate schema isolates names, not locks, disk or I/O. |
| 04 | [Background work starved the shared database of I/O](postmortems/04-background-work-starved-the-database-of-io.md) | The query that fails is usually the victim. Rank by blocks read first. |
| 05 | [Prepaid AI credit reached zero](postmortems/05-prepaid-ai-credit-reached-zero.md) | A prepaid balance is a single point of failure with a countdown. |
| 06 | [Sessions dropped every fifteen minutes](postmortems/06-sessions-dropped-every-fifteen-minutes.md) | A bug with a period equal to a configured lifetime is that lifetime. |
| 07 | [A dev server took the whole machine, and the agents died first](postmortems/07-a-dev-server-took-the-machine-and-the-agents-died-first.md) | The first process the OOM killer takes is the one with the worst score, not the most memory. |
| 08 | [Refreshed tokens kept a dead session](postmortems/08-refreshed-tokens-kept-a-dead-session.md) | A sign-in lives as long as the shortest thing it is bound to. |
| 09 | [The deploy uploaded more than the build](postmortems/09-the-deploy-uploaded-more-than-the-build.md) | Deployed and working says nothing about what was uploaded. List the files. |

## Notes

**Next.js**
- [Slow navigation is usually a missing loading boundary](notes/nextjs-slow-navigation-is-usually-missing-loading-boundaries.md)
- [A server action can hang forever behind router.refresh()](notes/nextjs-server-action-hangs-behind-router-refresh.md)

**Vercel**
- [A deployment can be blocked by the commit author, silently](notes/vercel-deploy-blocked-by-commit-author.md)
- [Cutting build minutes in a monorepo that agents push to](notes/cutting-ci-build-minutes-in-a-monorepo.md)

**Cloudflare Workers**
- [A Worker deployed cleanly and threw "Module not found" on the first request](notes/workers-data-modules-missing-after-a-clean-build.md)

**Security and auth**
- [Rotating an encryption key that you cannot read](notes/rotating-a-secret-you-cannot-read.md)
- [Do not cache the revocation check to make a page faster](notes/auth-do-not-cache-the-revocation-check.md)

**AI engineering operations**
- [Running many coding agents on one machine](notes/running-many-coding-agents-on-one-machine.md)

## Templates

- [Postmortem](templates/postmortem.md)
- [Decision record](templates/decision-record.md)

## Recurring themes

- **The failing component is usually the victim.** Six of the nine postmortems started with a correct observation and a wrong suspect.
- **Defaults nobody chose.** Pool sizes, cache lifetimes, prefetch rules and build triggers were all defaults, so none of them appeared in a review.
- **Shared things fail together.** One database instance, one credit balance and one refresh token each turned a local problem into a platform problem.
- **Agents change the numbers.** Limits and workflows designed around human commit rates and human session counts need to be re-derived.

## Related tools

Several of these notes led to small tools that are open source:

- [mcp-token-relay](https://github.com/direksethi/mcp-token-relay): one OAuth sign-in shared by many agent CLIs.
- [evalbench](https://github.com/direksethi/evalbench): a benchmark harness for comparing LLM pipelines with confidence intervals.
- [skills](https://github.com/direksethi/skills): agent skills for Claude Code and Codex.

## License

Text is licensed under CC BY 4.0, code snippets under MIT. See [LICENSE](LICENSE).
