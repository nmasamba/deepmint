# Devlog

Ongoing development notes, decisions, and status updates for Deepmint.

---

## 2026-12-02 — Production Deploys Sync Inngest

The 2026-11-26 entry found that a deploy does not sync Inngest, so jobs and triggers added since the last sync (the market regime, the daily consensus run) never ran in production. This finds why, and makes each production deploy sync.

- **Cause.** The Vercel integration syncs against the deployment's own URL. The project has Deployment Protection (Vercel Authentication) on for every URL but the custom domains (`ssoProtection: all_except_custom_domains`), so that URL answers with a redirect to a Vercel login. On 2026-12-02 `GET` on the latest production deployment's `*.vercel.app/api/inngest` returned `302 Protected by Vercel Authentication`, and on `www.deepmint.ai/api/inngest` `200` with 17 functions. The manual sync works because it goes to `www`.
- **Fix.** A new workflow, `.github/workflows/inngest-sync.yml`, runs on `deployment_status`. When Vercel reports a `Production` deployment as `success`, it sends `PUT https://www.deepmint.ai/api/inngest` (three retries) and fails unless the answer says `Successfully registered`. Vercel creates the GitHub deployment when the deploy turns READY (the latest: READY 21:48:06.9 UTC, GitHub deployment 21:48:07), after the production domains point to it, so `www` already serves the new code. It also runs by hand (`workflow_dispatch`). It needs no secret: the route signs the registration with the deployment's own signing key. Preview deployments are skipped.
- **Not done.** The other way to fix it is in Inngest's Vercel integration settings (a Protection Bypass for Automation secret, or a custom production URL), which needs the Inngest login nobody has found yet. Turning Deployment Protection off was not considered: it guards preview deployments.
- **How it was verified.** The cause, as above, with read-only requests, and the timing from the Vercel deployment and GitHub's deployment list. The workflow itself first runs on the deploy that merges it; check that run in the Actions tab. No sync was sent from this session.

---

## 2026-11-26 — Inngest Is Synced by Hand

After the waves 9 and 10 deploys (#19 and its follow-up #20, 2026-11-25), nothing called `/api/inngest` until the maintainer ran `curl -sS -X PUT https://www.deepmint.ai/api/inngest --fail-with-body`. That registers the functions with Inngest using the deployment's signing key. So a deploy does not sync the app, and Inngest had been running an older list of functions.

- **What it explains.** Production had never stored a market regime, though the job has existed since October and the Polygon key works (the ticker page shows the latest close). It had no consensus signal either. The night after the sync, the 17:30 job stored the first regime (2026-11-25: bear, only VIX defaulted, as on this plan it always is), consensus signals appeared for all seven stocks, and Vercel recorded no runtime error.
- **What it does not show.** Whether ingest and markout ran, whether each step was its own request, and whether the Polygon jobs took turns are visible only in the Inngest dashboard. The maintainer has not found the login yet: the keys came from the Vercel integration. The sync always answers `modified: true`, even when nothing changed, so that answer proves nothing.
- **Docs.** The README and EXTERNAL_KEYS say to run the sync after a deploy that adds a worker function or changes one's trigger, limits or retries. The plan's to-do list records what was checked, and adds finding the Inngest login.

---

## 2026-11-23 — Remediation Waves 9 and 10: Dead Code, Tooling, One Polygon Job at a Time

Waves 9 and 10 of [REMEDIATION_PLAN.md](REMEDIATION_PLAN.md), the last pair: packages 68–77, one commit each, plus one extra commit, with no migration, in one PR under the pairs rule. The maintainer made four choices on 2026-11-23: `vercel.json` stays at the repo root, compose gets the Redis REST proxy, the two dormant instrument procedures stay, and Inngest's step checkpointing is turned off in the extra commit. Packages 21, 22 and 25 stay out, by the maintainer's choice that day: `RESEND_API_KEY`, `SNAPTRADE_CLIENT_ID`, `SNAPTRADE_CONSUMER_KEY` and `NEXT_PUBLIC_SENTRY_DSN` are still empty and `DIGEST_FROM_EMAIL` and `BROKER_CREDENTIALS_KEY` missing. The PR closes 12 [KNOWN_ISSUES.md](KNOWN_ISSUES.md) entries and narrows 2, which took the register from 22 open issues (0 high, 2 medium, 20 low) to 10; a follow-up after the merge adds 1, so it stands at 11 (0 high, 2 medium, 9 low). Every package was re-verified against `1dbbd11` before it changed, and every deletion was grepped again first.

- **Problem, in short.** A job ran after every scoring run and did nothing. The model benchmark reported a dead model as working. The repo tracked an unsafe migration script, personal config and 14 MB of unused images. Compose started a Redis nothing could reach. Four scoring helpers fed no score, and whether a price target was reached counted for nothing. Snapshot code with two heavy dependencies never ran. Ten tRPC procedures, six error classes, four UI components and a handful of helpers had no caller. Comments cited specs a clone does not have. Two Polygon jobs on two instances could together pass the plan's rate.
- **Found while building, and handled in the same packages:**
  - **The Vercel entry was wrong (70).** The register said Vercel ignores the root `vercel.json` and takes its commands from the dashboard. The dashboard has Root Directory `apps/web` and no overrides, and Vercel's own comparison shows production built with exactly that file's values. So the file is live and stays, and the README says where the commands come from.
  - **The Polygon cache never hit (71).** `@deepmint/shared` did not declare `@upstash/redis`, so outside Next its cache was off. Declaring it was not enough: the client parses JSON on `get`, and `getCached` parsed the result again, which threw, so every read counted as a miss, inside Next too. The client is now told not to parse.
  - **A target already passed counts as hit (72).** Markout calls a long with its target below the entry, or a short with it above, hit on the first bar. The local ledger has three such outcomes, all shorts stored as hits. `target_hit_rate` leaves them out, as it does targets within 1% of the entry.
  - **More citations of a gitignored file (76).** Three comments cited numbered invariants of `CLAUDE.md`, which the register had not listed, and `influence.ts` said the direction must match, which the code only records.
  - **The plan's list of Polygon jobs was out of date (77).** `signal-simulate`, `paper-equity-snapshot` and `extract-claims` call Polygon too. The first two take the slot. Extraction does not: its steps hold a model call of up to four minutes, so in a model outage it would hold up markout and scoring, and it looks up one close only for a claim with a stated rating date, which markout prices later if the lookup fails.
  - **One request ran a whole job (extra commit).** Inngest SDK 4 turns on checkpointing by default, which runs a run's steps back to back in one request until it sleeps, with no time limit. Step budgets since wave 3 assume one step per request, so about 24 due markouts or a long backfill would have been cut off at 300 s. The worker's client now sets `checkpointing: false`. Each request replays the code between steps, so a failed step's log line now repeats on every later request of its run.
- **Package 77 narrows its issue rather than closing it.** The key stops two steps running at once. It does not space two short steps on different instances, and pages and the `paper` and `signalSimulate` routers call Polygon outside Inngest, where no key reaches. `polygon-throttle-not-serialized` is rewritten to say so. That and the entry added below are why 11 issues remain and not the 9 the plan expected.
- **An independent review of the branch found these, all confirmed against the code and fixed in their packages:**
  - **A failed regime lookup would have been cached (71).** With every indicator defaulted the lookup returned its defaults, and now that reads hit, every retry for an hour would have read them back. It throws instead, so nothing is cached.
  - **A local Redis would have answered the Polygon tests (71).** They clear the variable.
  - **Comments and docs:** which metrics `scores` holds, which price lookups are cached, what the cited tests cover, and stale lines in `.env.example`, EXTERNAL_KEYS and the README on keys that are unset.
- **A second review, finished as [#19](https://github.com/nmasamba/deepmint/pull/19) was merged (2026-11-25), found these, handled in a follow-up.** Four agents were cut short by a usage limit, and their checks were read and finished by hand.
  - **A feed switched off mid-run would have lost posts (extra commit).** Each request now replays the code between steps, and `ingest-sources` read its feed list there. A feed switched off mid-run ended the run before its stored posts were sent for extraction, and later runs skip them by hash. The list is now read in a step.
  - **Target metrics count some targets met before the entry** (`target-met-before-entry`, new in the register). `targetPrecision` gives a wrong short with its target above the entry up to a perfect 1 and a right one 0, and for a claim priced at its creation day's close, markout counts a target touched earlier that day as reached.
  - **Wording** in the CHANGELOG and this entry that claimed more than had been checked. Four merged commit messages keep theirs: `939843c` (two Guides differ from the unguarded share, not three), `b28bd02` and `58d1df3` (docs and config did name what was deleted; no code used it) and `fed2ce2` (VIX was defaulted, so the regime was not whole).
- **How it was verified.** Live, against the local Docker Postgres, real Polygon and Hugging Face keys, the real `CLERK_WEBHOOK_SECRET`, the real compose proxy and the local Next dev server. `npx inngest-cli` is still blocked, so worker functions ran through their real handlers in a local harness, and the app's route was driven as Inngest drives it, with a stand-in for the Inngest dev server. Experiments on ledger rows ran in throwaway databases. Pages behind sign-in were checked through a stub in a scratch checkout, never in the branch.
  - **68, dead job:** through the real ingest handler, no feed gave 0 processed and 0 new; a local feed with two fresh Mag-7 posts, an old one and an off-topic one gave 2 and 2, and a second run 2 and 0. The app registers 17 functions.
  - **69, benchmark:** the default model answered both runs with 2 claims; a made-up model reported `ok: false`, where the old script reported `ok: true` with the fallback's 2 claims. Both ran from another directory.
  - **70, repo:** no code, config or page names a deleted file (the docs' history does), and the two logo files were one blob. No Vercel setting was changed.
  - **71, Redis:** through the compose proxy, the cache hit on the second read, where the old read path never did; a ticker page's close was read by another process in 26 ms with an invalid Polygon key; `X-RateLimit-Remaining` counted 59, 58, 57; the 11th claim in an hour was refused, on a throwaway database; a failed regime lookup left nothing cached; a wrong token got 401. With the variables unset everything was a no-op, as before.
  - **72, scoring:** through the real scorer on a copy, 10 Guides got `target_hit_rate`, each equal to an independent SQL count, and it shows on a profile's Stats tab. `drizzle-kit generate` finds no schema change.
  - **73, snapshots:** the web build passes and its server output holds no Playwright or S3 code; the lockfile loses 101 packages and still has one `next`.
  - **74, procedures:** the caller grep covers the app, REST v1, MCP, the workers and the tests; the api package has no unused import, its 78 tests pass on the local database, and all ten deleted ones answer 404 on the running server.
  - **75, shared code:** type check and lint unchanged; in the browser the Signal Simulate comparison prints -99.11% and +0.00% through the shared formatter, and the ticker page's dispersion 11.7%, unsigned.
  - **76, comments:** with comments stripped, every changed file is identical to before.
  - **77, Polygon:** the registration the app sends carries the key on eight functions, with scoring's own limit beside it; Inngest's docs and server code accept that, count running steps only and share a fixed key across functions. With real Polygon calls, six jobs started within about 30 seconds in separate processes made 43 calls with 17 refused (429): the day's regime was computed twice and stored with a defaulted dispersion, and three of four due markouts were put off to the next day. Through one slot (a lock standing in for the key) they made 31 calls with 6 refused, the regime was computed once with only VIX defaulted (the plan has no index data, so it always is), and the 17:30 regime job found it stored. The longest waits were 143 s for a mirror trade and 158 s for the regime job, both behind scoring's 163 s regime step, so nothing is unacceptably late. The 6 refusals were a burst of short steps on separate instances, the worst case, and put the same three markouts off.
  - **Checkpointing:** driving the real route as Inngest does, ingest's steps took one request together before and one each now, with no checkpoint call. With the only feed switched off after the first of two posts was stored, the run ended there and sent nothing before the fix; after it, the run stored and sent both. A run with no feed takes one step and does nothing.
  - **Suites:** with keys, scoring 129, shared 77, api 78 and ingestion 92 passed, and the web suite's 66 against the dev server, with the one opt-in MCP write test skipped. Type check passes and lint is as on `main` (0 errors, 11 warnings). With no keys, in a fresh clone of the final code under `env -i` with empty Clerk keys, the whole CI job passed: type check, lint, scoring 129, shared 75 with 2 skipped, ingestion 79 with 13 skipped, api 30 with 48 skipped, web 67 skipped, and the web build. Each package's commit also type-checks and passes the scoring, ingestion and api tests on its own, and the PR's preview build ran both `vercel.json` commands.
- **Not fixed.**
  - Packages 21, 22 and 25 wait for their keys (`digest-placeholder-recipient`, `snaptrade-secret-plaintext`, `sentry-inert`, and what remains of `broker-sync-error-sticky`), and `linked-guide-keeps-broker-link` waits for SnapTrade.
  - `domain-mismatch` is narrowed to the digest's `deepmint.app`, which package 21 replaces.
  - `polygon-throttle-not-serialized` is narrowed, as above. Holding the slot for 12.5 s after a step's last call would space the jobs; pages need a slot in Upstash (D23 option 2), last recorded as unset in production.
  - `api-docs-nav-for-all`, `ticker-requests-no-ui` and `feed-first-read-dates-old-posts` stay open, as before, and `target-met-before-entry` is new: fixing it changes a score, which is the maintainer's call.
  - The key and the checkpointing switch were checked through the real route and a lock standing in for the key, not on Inngest itself: the Inngest dev server is blocked here.
- **Before merge.** No migration. Copy `.claude/launch.json` in every other checkout first: pulling the merge deletes the tracked copy. `/logo.png` on the site goes away.
- **After deploy.** In Inngest, check for 17 functions and eight with the `"polygon"` key, then that the next weekday evening's jobs finish. The full list, with the steps earlier waves still owe, is the plan's [To-do, by priority](REMEDIATION_PLAN.md#keys-to-request-and-maintainer-steps).

---

## 2026-11-10 — Remediation Waves 7 and 8: Regime EIV, Guide Applications, Account Deletion, Audit Proofs, Equity History

Waves 7 and 8 of [REMEDIATION_PLAN.md](REMEDIATION_PLAN.md): packages 58–67, one commit each, with migrations 0014 and 0015, in one PR under the pairs rule, plus one extra commit for `feed-first-read-dates-old-posts`. The maintainer made four choices on 2026-11-10: a Guide application may link a user's account to their ingested Guide even when they already have claims ("link anyway"); `/audit` stays behind sign-in; a feed read skips posts over 7 days old; and admin deletion leaves Clerk alone. Packages 21, 22 and 25 stay out: `RESEND_API_KEY`, `SNAPTRADE_CLIENT_ID`, `SNAPTRADE_CONSUMER_KEY` and `NEXT_PUBLIC_SENTRY_DSN` were still empty and `DIGEST_FROM_EMAIL` and `BROKER_CREDENTIALS_KEY` missing on 2026-11-10. The PR closes 13 [KNOWN_ISSUES.md](KNOWN_ISSUES.md) entries, narrows 3 and registers 1; the register goes from 34 open issues (0 high, 7 medium, 27 low) to 22 (0 high, 2 medium, 20 low). Every package was re-verified against `328bed2` before it changed.

- **Problem, in short.** "Regime-aware" EIV never used a regime, and a fixed 0.4 penalty shrank every EIV. Nothing could make anyone a Guide. The admin key page could not mint a write key or set an expiry. Screens called a claim a prediction and EIV "Earned Information Value". Claims, search, paper trades and consensus each took a different set of stocks. Two "verified" flags disagreed. Deleting a Clerk account left the profile in place, and `deleted_at` was read but never set. The paper equity curve was two points. The nightly Merkle roots were read by nothing. A feed's first read turned old posts into claims dated today.
- **Found while building, and handled in the same packages:**
  - **tRPC reserves `apply` (58).** A router key named `apply` throws when the router is built, so the plan's `guides.apply` is `guides.submitApplication`.
  - **The resolver would have duplicated a linked Guide (58).** It matched a slug only on a Guide with no Clerk user, so a Guide linked to its analyst's account would have lost its ratings to a new `-2` Guide. It now also matches a Guide an approved application linked, and still never an account that only shares a firm's name.
  - **Linking keeps the record where it was made (58).** Claims cannot move, so the account moves instead: the Clerk id, name and avatar, portfolios, mirrors, watchlist, follows, notifications, settings and broker link go to the Guide, and the old Player keeps its claims under the user's name. Deleting the account anonymises both.
  - **Old roots and ties (67).** Version 1 roots were built by created date in an order the ledger does not keep for rows stored together. The rebuild tries each order of tied rows, within a bound, and shows no proof when nothing reproduces the stored root.
- **An independent review of the first seven packages found these, all confirmed against the code and fixed in their packages:**
  - **A late `user.updated` could write a deleted user's name back (64).** It read the row just before the deletion committed and updated it just after. Every such update now re-checks `deleted_at`; a two-connection test reproduced the race on the old code and showed the new code writes nothing.
  - **A deletion that arrived before the account existed (64).** A late `user.created` would have created a live entity for a deleted user. A deleted placeholder now holds the Clerk id.
  - **What deletion leaves running (64).** The account's own mirrors kept trading, its imported broker trades stayed, others could still follow or mirror it, the influence board still dropped it, and pages rendered for it. Mirrors stop, trades are deleted, follows and mirrors of it are refused, it stays on the influence board, and pages treat it as signed out. Keys an admin minted for others now stay: they never act as the admin. Someone holding `deleted-<id>` can no longer block a deletion, and the SnapTrade user id stays until SnapTrade confirms its own deletion.
  - **A made-up regime (59).** When the day's regime could not be computed, scoring labelled its EIV "bull". It now uses the latest stored regime, or writes no regime EIV.
  - **The cost of a public proof (67).** Each view rebuilt the day's root; rebuilt roots are now kept per instance, and the tie search no longer recurses once per row.
  - **One covered list (62),** shared by the predicate and the SQL filters, and smaller fixes to messages and comments.
- **A second independent review, of packages 58, 65, 66 and the feed commit, found these; all were fixed in their commits except the last:**
  - **A firm's record could become one person's account (58).** Every extracted rating that names a firm goes to that firm's Guide, so linking an employee to it would have made each later rating of the firm their claim, for good. A Guide that holds Wall Street ratings can no longer be named or linked, and the review page says why.
  - **Deletion and Guide applications (58).** Deleting an account kept the application's text, which says who the applicant is; it is now blanked, and an open application closes. A deletion that raced a link anonymised only the old record; deletion now follows the link from either record.
  - **A link could create a self-mirror (58),** which the app otherwise refuses; a mirror the user ran of that Guide now stops. An admin can no longer approve their own application, the rejection note the docs promised has a box, and a link drops the Guide's cached follower count.
  - **The equity job's gaps (66).** At 19:00 a failed fetch counted as success, so that session was lost for good, and Polygon's latest close was not certain to be the day's. The job now runs at 07:00 US Eastern, Tuesday to Saturday, and values the session that closed the day before, when its close is final and no other Polygon job runs; a missing close makes it retry, and only the last attempt skips the portfolios it cannot value.
  - **The feed cutoff (feed commit)** cannot judge an undated post, and a post that a backfill also stored inside the feed's last 7 days becomes a second claim. `feed-first-read-dates-old-posts` is narrowed rather than closed, and `/admin/guides` warns about both.
  - **A linked Guide keeps the user's broker link (58),** with a ×1.8 consensus weight no other Guide can reach and no way to reconnect, since only Players can link a broker. It is latent while SnapTrade is not configured, and is registered as `linked-guide-keeps-broker-link`.
- **How it was verified.** Live, against the local Docker Postgres, real Polygon and Hugging Face keys, the real `CLERK_WEBHOOK_SECRET` and the local Next dev server. `npx inngest-cli` is still blocked, so worker functions ran through their real handlers in the local harness. Experiments on ledger rows ran in throwaway databases. Pages behind sign-in were checked through an uncommitted local sign-in stub, reverted before the last commit.
  - **Migrations:** the six blocks in the PR (preflight, migration with its journal row, and check, for 0014 and then 0015) were pasted into a copy of the local database taken before 0014. Every block ran, a second paste of each migration failed whole, and each preflight stopped a database in the wrong state: already migrated, 0015 before 0014, and 0014 without 0013's journal row.
  - **Today's code after the paste:** `main` at `328bed2`, run against that migrated copy, went through Clerk `user.created` and `user.updated`, a profile edit, a claim and a note, review approval and rejection, paper trades, an agent key, the leaderboard and profile reads, the `claims/created` chain, markout, scoring with live Polygon, consensus, influence and the Merkle audit, with no error and no trigger refusal.
  - **59, regime EIV:** through the real scorer on a copy with three extra regime days: steps regime 162.8 s, each bars step 12.4–12.6 s, compute-scores 0.2 s. Regime counts matched an independent SQL count for every entity, the entity with 4 outcomes in the regime got no regime EIV, and every `eiv_overall` rose by the removed 0.4. With no key, scoring used the latest stored regime; with none stored, it wrote no regime EIV.
  - **60, keys:** in the browser, a key for a new agent with 30 days and a second key for that agent with a year landed on one agent with those expiries; a write key with no agent was refused before any call.
  - **61, wording:** type-checked and read on the pages.
  - **62, coverage:** with ORCL added and TSLA deactivated on a copy: ORCL refused for a claim and a paper trade, TSLA refused as inactive, AAPL accepted; search and the dashboard grid left ORCL out, in Mag-7 order; a crypto instrument was rejected; consensus wrote rows for the six active Mag-7 only.
  - **63, Verified:** Priya Patel (old flag only) has no badge, Alex Trading (broker-verified) has one, and NVDA's Top Guides show none.
  - **64, deletion:** 11 signed webhook tests against the running server and 10 api tests on the local database; the real digest against a stand-in Resend API mailed the live follower and not the deleted one; in the browser an admin deleted a test user and landed on its anonymised profile, and a deleted account browsing kept no admin pages and no profiles.
  - **58 and 65, Guides:** 9 api tests (sign-in and admin rules, apply rules, a full link with every moved table, the stopped self-mirror and the old record, a taken Guide, an admin's own application, in place, reject, and deletion of both from either record, with the application's text blanked and an open one closed) and 2 resolver tests; the firm guard on a copy against a real firm's record, where naming it was refused, the review page flagged it and a direct link was refused; in the browser a local user applied from Settings naming a local Guide, an admin approved with the link, and the user then owned the Guide profile while the old Player kept its record.
  - **66, equity history:** all 24 snapshots equalled the live valuation, a rerun wrote nothing, the closes step took 12.8 s with two tickers and 75.3 s with seven, an unknown ticker held made the first attempt retry and the last write 23 of 24 portfolios, and the chart showed Start, 11-09 and Now.
  - **67, audit proofs:** on a copy, the real worker built a version 2 root of 7 claims (five tied, one backdated, one pending) and every proof verified; a pending claim stayed hidden signed out; a version 1 root with tied rows stored out of id order was recovered; a root that does not rebuild gave no proof; the three "in no root" cases each gave their own reason. In the browser, signed out, a claim page's check passed.
  - **Feeds:** through the real parser against a local feed, a post 3 days old was kept and one 16 days old was not; five days later the first was dropped too, and undated items stayed, dated at the read.
  - **Suites:** with keys, scoring 135, shared 76, api 90 and ingestion 98 passed, and the web suite's 71 against the dev server, with the one opt-in MCP write test skipped. With no keys, in a fresh clone under `env -i`, CI passed: type check, lint (0 errors, 11 warnings, as on `main`), scoring 135, shared 74 with 2 skipped, ingestion 85 with 13 skipped, api 35 with 55 skipped, and the web build.
- **Not fixed.**
  - Packages 21, 22 and 25 wait for their keys (`digest-placeholder-recipient`, `snaptrade-secret-plaintext`, `sentry-inert`, and what remains of `broker-sync-error-sticky`).
  - Nothing in packages 49 and 64's SnapTrade side has run against SnapTrade, and `linked-guide-keeps-broker-link` waits for it too.
  - `api-docs-nav-for-all` stays open: API Docs publishes no address.
  - `feed-first-read-dates-old-posts` stays open, narrowed to undated feeds and posts a backfill also stored.
  - The audit roots are not anchored outside the database (D20 option 2, after launch), and the audit queries have no index on the claim date columns, which is fine at today's size.
  - A write already in flight when a link commits can land on the old record: a request that read the user's Player just before, such as a new portfolio, a follow or a Clerk name sync, writes to the ownerless profile. An admin approves while the user waits, so this is unlikely, and it is left as is.
  - As decided, the old Player after a link is still listed with Players and can be followed and mirrored; its followers do not see the person's later claims, and outcome notifications for its claims reach no one.
  - Not checked with a real Clerk session or a real Clerk delivery: the review, key, Settings and audit pages were checked through the local stub, and `user.deleted` through signed payloads.
- **Before merge.** Paste 0014 and then 0015 into Supabase; the PR gives each preflight, migration, journal row and check. Both can be pasted while today's code is deployed.
- **After deploy.** Subscribe the Clerk endpoint to `user.deleted` (and `user.updated` if not done), send one `markouts/completed`, and check the first `paper-equity-snapshot` run at 07:00 US Eastern on the next Tuesday to Saturday. The full list is the plan's [To-do, by priority](REMEDIATION_PLAN.md#keys-to-request-and-maintainer-steps).

---

## 2026-11-05 — Remediation Waves 5 and 6: Audit Coverage, Review Guards, Daily Book, Agents, Mirroring Guides

Waves 5 and 6 of [REMEDIATION_PLAN.md](REMEDIATION_PLAN.md): packages 45–57, one commit each, with migrations 0012 and 0013, in one PR under the pairs rule. The maintainer chose to build package 49 without SnapTrade keys, so it was tested with a stand-in for the SDK, and to publish no contact address in package 50. Both sit after 57 in the history, because they waited on those answers. Packages 21, 22 and 25 stay out: `RESEND_API_KEY`, `SNAPTRADE_CLIENT_ID`, `SNAPTRADE_CONSUMER_KEY` and `NEXT_PUBLIC_SENTRY_DSN` were still empty and `DIGEST_FROM_EMAIL` missing on 2026-11-05. The pair closes 13 [KNOWN_ISSUES.md](KNOWN_ISSUES.md) entries, narrows 7 more and adds one; the register goes from 46 open issues (0 high, 11 medium, 35 low) to 34 (0 high, 7 medium, 27 low). Every package was re-verified against `80f5ac9` before it changed.

- **Problem, in short.** The nightly Merkle root missed every claim stored after its date and left out prices. A firm named in a Guide's own post moved the claim to the firm with no review, a publication could be approved into a ranked Guide, and the review page never said why a claim was held. Neutral claims fed raw price drift into returns. Player Sharpe, Calmar and drawdown treated a claim's whole return as one day's. Users could not edit a profile and Clerk changes never reached it. Regime chips emptied the leaderboard. Paper fills did not say which close they used. MCP write tools acted as the admin who minted the key. Mirroring a Guide did nothing, because only self-logged claims announced themselves, and a Guide's feed could only be switched on with SQL. A broker link earned Verified for listing any account, and nothing withdrew it. Explore was a stub in the main nav, and API Docs did not say how to get a key.
- **Found while verifying, and fixed in the same packages:**
  - **Two more readers of `return_bps` (47).** The plan named the scorer, but the ticker page's top lists average the stored return in SQL, and claim cards and pages print it. Both now go by the claim's direction. An entity with only neutral outcomes gets no return metrics at all, because a written 0 would outrank anyone who lost money, and a max drawdown of 0 would top that board.
  - **The audit's first day (45).** Windowed by `recorded_at` alone, claims stored before 0012 on the day it is pasted would have been in no root. A row with no `recorded_at` now falls back to `created_at`. Rows from one insert share a `recorded_at`, so ties break on id, or a root could not be recomputed.
  - **A short's daily moves (48).** Marking a short by its daily change does not compound to its outcome: +10% then back to entry gives −1.8%, not 0. Positions are marked on their entry price, which telescopes exactly.
  - **The default of `leaf_version` (45).** It has to be 1, not 2: the deployed code keeps writing version 1 roots between the paste and the merge.
  - **`completeLink` set `last_sync_at` to now (49).** Under the new rule that would have fetched no trades from before the link, so nobody with a history could become Verified without trading again. It now leaves it unset. Both sync paths share `syncBrokerLink`, a retry that succeeds restores the link, and a failed link offers Reconnect, because it would otherwise lose the badge with no way back.
- **An independent review of the branch found six more, all confirmed against the code and fixed in their packages:**
  - **One Calmar could stop scoring for everyone (55).** Annualising a two-session book reached 10^12, past `scores.value`'s numeric(18,6), and one failed insert would have failed the step for every entity, on every run. A value that does not fit is now skipped, like a non-finite one.
  - **The 48 h rule read the ledger's date only (56).** A feed read for the first time brings old posts, which the ledger dates the day they are stored. Mirrors and follower notices now take the older of the claim's date and its post's own date.
  - **A short could come back from total loss (48).** Its value went to 0 and then recovered at the next close below twice its entry. It now stays at 0.
  - **Neutral claims padded the floor on return boards (47).** Nine neutral outcomes carried one lucky position over the 10-outcome floor. The scorer writes `position_count`, and `RETURN_METRICS` boards apply the floor to it.
  - **A firm named in a Guide's post read as press coverage (46).** The claim page now says so plainly.
  - **Three lines in the README and CHANGELOG had gone stale.**
- **How it was verified.** Live, against the local Docker Postgres, real Polygon and Hugging Face keys, the real `CLERK_WEBHOOK_SECRET` and the local Next dev server. `npx inngest-cli` is still blocked, so worker functions ran through their real handlers in the local harness. Experiments that needed ledger rows ran in throwaway databases. Pages behind sign-in were checked through an uncommitted stub, reverted before the last commit.
  - **Migrations:** the exact paste blocks, each sent as a single query, ran on a copy of the pre-0012 database: every preflight and check said OK, a second paste of either migration failed whole, and the preflights said STOP on a migrated copy, on a copy without 0011's journal row, and for 0013 on a pre-0012 copy. `main` at `80f5ac9`, run against that copy, created a Clerk entity, reviewed, extracted and superseded through the real model, submitted, noted, paper-traded, mirrored, marked out, scored, aggregated and audited with no trigger refusal; its new claim took `recorded_at` from the default and its root was labelled version 1.
  - **45, audit:** all 188 old claims kept a null `recorded_at`. Approve, reject and the extractor's supersede pass through the real code, and three attempts to write `recorded_at` were refused. A backdated claim recorded yesterday was in yesterday's root, a claim dated yesterday but recorded today was not, the root recomputed from a fresh read, a re-run changed nothing, and a review after the root left it the same.
  - **46, review guards:** through the real model, a Guide's post naming Morgan Stanley was stored as `wall_street_rating`, held and credited to the firm, while the Guide's own NVDA call went active. Approving a rating with no firm returned BAD_REQUEST and its button is off. Cancel leaves a claim pending and confirming approves it.
  - **47, neutral claims:** through the real scorer, a Player with +200, +400 and a stored +1000 on a neutral claim averages 300 bps with a 75% hit rate, and an entity with only neutral outcomes has no return metrics. Nine neutrals and one long stay on the hit-rate board and off Avg Return and Sharpe.
  - **48 and 55, daily book:** 7 bars requests. Steps measured with today's regime missing: regime 163.0 s, each bars step 12.2–12.7 s, `compute-scores` 0.3 s; 251 s if they had shared one step. Two runs wrote 254 identical rows. On real bars, 111 of 114 one-claim books came within 1 bp of the stored outcome. The other three are shorts that reached −100%, where the book stops by design; the stored outcomes are −90%, −157% and −165%. A Calmar of 1.8×10^23 was skipped and the run finished for all 21 entities.
  - **49, broker:** through the real router and the real `broker-sync` cron, with only the SDK object stood in for: two accounts stored with the credentials kept, and the Player pending; an empty account and an untracked stock left them pending; an AAPL buy on the second account verified them; a repeat imported nothing; a quiet day kept the badge; a failed sync withdrew it; relinking and syncing restored it; a disconnect reset both flags. 13 new tests, 9 of them on the database, cover the same rules, and all four Settings states and the landing copy were read in the browser. Nothing has run against SnapTrade.
  - **50, nav:** Explore returns 404, the mobile bar is Dashboard, Leaderboard, My Claims and Paper Portfolio, and the API docs show the key and MCP sections above the Swagger reference. They tell readers to ask an admin and name no address, by the maintainer's choice.
  - **51, profile:** six signed webhook tests against the running server, including a late `user.created` that undoes nothing, an avatar URL too long for its column, and a `user.updated` for an entity that never arrived. Bio and tags saved in Settings show on the profile, and your own profile shows "Edit profile" in place of Follow and Mirror.
  - **52, chips:** gone, and the board still lists entities.
  - **53, paper fills:** the form read "Fills at $331.90, last close 2026-11-03", the fill and the close confirmed it, and the open position showed its last close and date.
  - **54, agents:** the live MCP suite passes 13 of 13, with one real `submit_claim` and `add_note` landing on the agent and not the minter. A key with no agent, or bound to a human, cannot write. An agent's key cannot reach the claims of the admin who minted it.
  - **56, mirrors:** through the real model, a Guide's post made a mirror trade and a follower notification. A held claim approved within 48 h traded; one dated 49 h ago made no trade, and one dated 47 h ago did. A post from 90 days ago, first stored today, made neither a trade nor a notice. A neutral call traded nothing, a backfill sent no event, and the approve event reached a stand-in Inngest API with the claim's id as its event id.
  - **57, feeds:** a real local RSS feed read nothing while off; switched on through the admin procedure it became an event, a claim from the real model and a mirror trade; a second ingest added nothing.
  - A full pipeline run on the final code (feed capture, real extraction, review, approval, backfill, markout, scoring, aggregates, audit) made 18 function runs with no errors and no trigger refusal.
  - `pnpm check` and `pnpm lint` (0 errors, 11 warnings, one fewer than after wave 4) pass, every suite passes with keys, and the whole CI job, reproduced in a fresh clone under `env -i` with no `.env.local` and empty Clerk keys, passes. Its build step fetches Google Fonts and timed out on this machine's network, so the local run passed `NODE_OPTIONS=--network-family-autoselection-attempt-timeout=5000`; nothing in the repo changed for it.
- **Not fixed.**
  - Packages 21, 22 and 25 wait for their keys (`digest-placeholder-recipient`, `snaptrade-secret-plaintext`, `sentry-inert`, and what remains of `broker-sync-error-sticky`).
  - Package 49 has never run against SnapTrade. Its parsing of accounts and activity is unchanged and untested live, so a sandbox account should go through it before the keys go to production. A sync error that outlasts a run's retries still stops syncing until the Player reconnects; that is package 22.
  - `api-docs-nav-for-all` stays open: API Docs publishes no address, so a non-admin has no way to ask for a key.
  - `feed-first-read-dates-old-posts`, new: a feed's first read stores every post it still lists, and claims from old posts are dated and scored from the day they are stored. Mirrors and notices skip them, and `/admin/guides` warns about it, but what the first read should do is a product choice, and it cannot be undone once a feed is on.
  - Claims stored before 0012 with an earlier date stay in no root, and older roots stay version 1 (`merkle-audit-gaps`). Claims backdated between the paste and the deploy are in no root either, because the deployed code still windows on `created_at`.
  - A backfilled claim held for review and approved within 48 h of its post is the one way a backfill can reach a mirror.
  - Calmar on a book of a few sessions is legal but very large; Provisional on the profile is the only caution.
  - Any `claims:write` key minted earlier cannot write until it is replaced with one bound to an agent. The admin key page cannot mint one yet (package 60).
  - Not checked with a real Clerk session: the review page, the profile form and `/admin/guides` were checked through a local stub and api tests, and `user.updated` through signed payloads, not a real delivery.
- **Before merge.** Paste 0012 and then 0013 into Supabase; the PR gives each preflight, migration, journal row and check. Both can be pasted while today's code is deployed.
- **After deploy.** Subscribe the Clerk endpoint to `user.updated`, and send one `markouts/completed` from the Inngest dashboard: the Sharpe and Avg Return boards stay empty until a scoring run writes `position_count`, and it also brings in the new Player metrics.

---

## 2026-11-04 — Remediation Waves 3 and 4: Append-Only Ledger, Claim Pages, Sample Floor, Public Pages

Waves 3 and 4 of [REMEDIATION_PLAN.md](REMEDIATION_PLAN.md): packages 28–44, one commit each, with migrations 0010 and 0011, in one PR under the pairs rule. Packages 21, 22 and 25 stay out: `RESEND_API_KEY`, `DIGEST_FROM_EMAIL`, `SNAPTRADE_CLIENT_ID`, `SNAPTRADE_CONSUMER_KEY` and `NEXT_PUBLIC_SENTRY_DSN` were still empty or missing on 2026-11-04. The pair closes 19 [KNOWN_ISSUES.md](KNOWN_ISSUES.md) entries and narrows 4 more; the register goes from 65 open issues (0 high, 18 medium, 47 low) to 46 (0 high, 11 medium, 35 low). Every package was re-verified against `6a0839b` before it changed.

- **Problem, in short.** Nothing in the database stopped a ledger row being rewritten or deleted. Consensus and influence moved only on days a claim matured, so expired calls kept counting. A failed extraction stayed failed, and a later ingest step could strand posts it had stored. Markout priced every due claim in one invocation. `db:seed` had no guard. Claims had no page, so nobody could trace one to its source, notes could not be read or written in the app, and notifications led nowhere. MCP tools returned less than they promised. Mirror portfolios bought on neutral calls and never closed. The extractor dropped GOOG calls and invented tags without a word, and undated feed items came back as new events every day. One lucky call could top a leaderboard. Ticker pages and Learn were behind sign-in while leaderboard and profile data answered anyone through tRPC, and the site said AI scored calls, which it does not.
- **Found while verifying, and fixed in the same packages:**
  - **The regime lookup no longer fitted its step (31).** Package 2's queue, which runs calls 12.5 s apart, took it to 26 serial calls: 313 s measured, over the 300 s function limit, so `market-regime-snapshot` could not finish in one invocation. Each 30-day return now reads both closes from one range request: 14 calls, 163 s, with the same closes to the cent. It also no longer fails outright when the latest session's bar is not yet published.
  - **A daily cron alone would have kept expired figures (29).** The consensus loop skipped instruments with no live claims and the aggregate wrote only Guides with events, so neither would ever have replaced an old row. Both now write a zero row, and readers treat it as no signal.
  - **`captured_at` is the wrong date for a retried claim (30).** It is the feed's publish date, so using it would backdate live claims. Claims are dated by `events.created_at`, when Deepmint stored the post, which is the date the first attempt would have used.
  - **A step retry could open a mirrored trade twice (37).** The planned `claim_id` index became a unique key on claim and portfolio, which also serves the lookup by claim.
- **How it was verified.** Live, against the local Docker Postgres with 0010 and 0011 applied, the real Polygon and Hugging Face keys and the local Next dev server. `npx inngest-cli` is still blocked, so worker functions ran through their real handlers in a local harness, as in waves 1 and 2. Experiments that needed to change ledger rows ran in throwaway databases. Pages behind sign-in were checked through an uncommitted middleware tweak, and signed-in behaviour (notes, the notification bell) through an uncommitted session stub, each reverted after its check.
  - **Migrations:** the exact paste blocks, each sent as a single query, ran on a copy of the pre-0010 database: every preflight and check said OK, a second paste of 0010 failed whole, and the preflight said STOP on a copy without 0009's journal row. `main` at `6a0839b`, run against that copy, reviewed, noted, mirrored, paper-traded, extracted, marked out and scored with no trigger refusal.
  - **28, triggers:** 20 forbidden statements were refused, and approve, reject and supersede through the real code still work. A full pipeline run (feed capture, real extraction, review, backfill, markout, scoring, aggregates, audit) made 14 function runs with no errors and no trigger refusal.
  - **29, daily refresh:** cron and event together left one row per instrument per date; GOOGL, with no live claims, got a zero row and reads "No live claims"; a Guide whose events aged out dropped to 0 on the profile and off the list.
  - **30, re-drive:** with real Hugging Face calls, a post that failed on a bad key got its claim in round 1, dated as stored; one that never recovered went through all three rounds; an item too long to store did not stop the next, whose event reached extraction even though the following adapter then failed; a backfill failed, was re-driven, and did nothing on a third send.
  - **31, step budgets:** 7 due claims ran as 7 steps, the longest 12.7 s; a primary model made to hang fell through to the real fallback in 125 s.
  - **32, seed:** a seed on an empty database, a re-run that wrote nothing, a fake Supabase host refused before connecting, a failure injected at the last insert leaving nothing behind, and `db:seed:instruments` twice leaving 7 rows.
  - **33, claim pages:** an extracted claim shows its 1,024-character post only as its quote, with no `rawText` in the page or its payload; pending and rejected claims return 404 signed out.
  - **34, MCP:** the live suite passes 8 of 8 locally, with scope cases that mint and delete their own keys, and a real `submit_claim` stored its tags. The read-only calls on www are left to the maintainer, because sessions never touch production.
  - **35, search:** `/` opens the box, and `/` typed in it stays text.
  - **36, backfill-prices:** on a throwaway database, an invalid key and no key changed nothing, and the real key kept AAPL and deactivated a made-up ticker.
  - **37, mirrors:** a neutral claim made no trade; a long claim sent twice made one, and markout closed it at the outcome's $348.22; two shortfalls gave one notice and a third after a close gave a second; 5 mirrors and 5 manual portfolios fit and both sixth attempts were refused.
  - **38, extractor:** a GOOG post stored a GOOGL claim, and a claim on a deactivated or missing instrument was rejected with a logged reason. A "within 60 days" post came back from the model at 90 days and was held for review by the evidence gate.
  - **39, feed dates:** two ingest runs over a real feed with an undated and a badly dated item stored 2 events and 2 claims, and the second run added nothing.
  - **40, notes:** a note on the stub user's claim appeared at once; another user's claim shows no form.
  - **41, notifications:** each type links correctly, and following one closes the dropdown, marks it read and opens the claim; a Guide with no user gets no row.
  - **42, sample floor:** through the real scorer, six entities with 12 to 20 outcomes ranked with n shown; entities with 7 or fewer were off every board and read "Provisional (7 of 10)".
  - **43, public pages:** all 12 moved reads answer 401 signed out, also when a Bearer key is sent to `/api/trpc`, and a new api test refuses them with no database, so CI covers it. Ticker, Learn and claim pages render signed out with no refused call, the top-bar search works there, and the leaderboard redirects to sign-in. REST v1 and MCP answer with a key and refuse without one, and the live web suite passes 58 of 58.
  - **44, copy:** a search of the web app finds "AI" only in the Explore stub, which package 50 removes, and in comments about AI agents.
  - `pnpm check` and `pnpm lint` (0 errors, 12 warnings, as after wave 2) pass, every suite passes with keys, and the whole CI job, reproduced in a fresh clone under `env -i` with no `.env.local` and empty Clerk keys, passes.
- **Not fixed.**
  - Packages 21, 22 and 25 wait for their keys (`digest-placeholder-recipient`, `snaptrade-secret-plaintext`, `broker-sync-error-sticky`, `sentry-inert`).
  - An outage longer than the 21 hours of retry rounds still needs an operator: failed events are listed in the run's `failedEventIds`, and re-running it is safe.
  - Claims inserted after their date, retried extractions included, are in no audit root until package 45 (`merkle-audit-gaps`).
  - Mirrored trades opened before this change have no claim and stay open. Mirroring a Guide still logs nothing until package 56.
  - Horizon boards stay empty locally: nobody has 10 outcomes at one horizon yet.
  - `claims.list` stays public because ticker pages need it, as the maintainer asked, so its `entityId` filter still reads one entity's claims signed out. Claim pages are public too, so this reveals no claim that is otherwise hidden.
  - Not checked with a real Clerk session: notes, the notification bell and the signed-in reads were checked through a local stub and api tests.
- **Before merge.** Paste 0010 and then 0011 into Supabase; the PR gives each preflight, migration, journal row and check. Both can be pasted while today's code is deployed.
- **After deploy.** Send one `markouts/completed` from the Inngest dashboard: the leaderboards are empty until a scoring run writes the new `outcome_count` rows.

---

## 2026-11-02 — Remediation Wave 2: Ledger Keys, Public Reads, Paper Shorts

Wave 2 of [REMEDIATION_PLAN.md](REMEDIATION_PLAN.md): eight of its eleven packages (17–20, 23, 24, 26 and 27), one commit each, with migration 0009. Packages 21 (digest recipients), 22 (broker sync) and 25 (Sentry) are left out: their live tests need Resend, SnapTrade sandbox and Sentry keys that were not available. The wave closes 11 [KNOWN_ISSUES.md](KNOWN_ISSUES.md) entries and narrows 5 more; the register goes from 76 open issues (0 high, 20 medium, 56 low) to 65 (0 high, 18 medium, 47 low). Every package was re-verified against `a90abfa` before it changed; no package's approach did.

- **Problem, in short.** The ledger's uniqueness rules (one outcome per claim and horizon, one event per post, one instrument per ticker) lived only in schema comments, and overlapping scoring, consensus or influence runs could write duplicate rows. Public entity reads returned whole rows, Clerk and SnapTrade ids included, to signed-out callers, and `claims.detail` showed pending and rejected claims to anyone with the id. Paper shorts added their proceeds to cash and their value to equity (a flat $1,000 short showed +2.00%) and needed no cash. Ticker pages showed the same global top lists on all seven tickers and failed outright when Polygon did. Cross-source dedupe let a pending or rejected copy of a call block a later verified one. The Clerk webhook verified a re-serialised body, and the two sign-up paths named and slugged users differently. The "New claim from followed" switch controlled nothing, and Learn described formulas the code does not use.
- **How it was verified.** Live, against the local Docker Postgres with 0009 applied, the real Polygon and Hugging Face keys, the real `CLERK_WEBHOOK_SECRET` and the local Next dev server. Worker functions ran through their real handlers in wave 1's local harness (`npx inngest-cli` is still blocked). Pages behind sign-in were checked signed out through an uncommitted middleware tweak, reverted after each check.
  - **17, ledger keys:** two markout runs started together both priced the same due claims, and one outcome per claim was written; two scoring rounds plus consensus and influence left no duplicate rows; the migration's guard stops it when a ledger key is already duplicated.
  - **18, public reads:** a new signed-out test (`apps/web/__tests__/api-trpc/public-reads.test.ts`) fails on the old code and passes now. The dev server's profile payload carried one copy of the owner's Clerk id, in React's dev-only debug info; a local production build serves `/player/<slug>` with none in its HTML or RSC payload.
  - **19, paper shorts:** a flat 10-share AAPL short shows 0 bps; a 100,000-share short is rejected; a cold valuation of five positions in two tickers took 12.8 s (about 50 s before).
  - **20, ticker pages:** the NVDA and AAPL lists differ and match SQL (NVDA's best Guide 67%, n=3); the AAPL header reads "Last close · 2026-10-26"; with an invalid Polygon key the page renders and says "Price unavailable".
  - **23, dedupe:** through the real extractor, a verified AMZN post went active and rejected its pending copy, and a verified GOOGL post whose earlier copy an admin had rejected went to review.
  - **24, webhook and identity:** a payload whose bytes change when re-serialised, signed with the real secret, gets 200 (400 on the old code); "J.P. Morgan" becomes `j-p-morgan` on both sign-up paths.
  - **26, new-claim notifications:** a follower with the switch on was notified of a fresh claim, one with it off was not, and a 3-day-old claim notified nobody.
  - **27, Learn:** each corrected passage was checked against the code it describes.
  - `pnpm check`, `pnpm lint` (0 errors, 12 warnings, as after wave 1) and `pnpm test` pass, and the whole CI job, reproduced in a fresh clone under `env -i` with no `.env.local` and empty Clerk keys, passes.
- **Not fixed.**
  - Packages 21, 22 and 25 wait for their keys: the digest still goes to a placeholder address (`digest-placeholder-recipient`), SnapTrade secrets are stored in plain text and a broker sync error sticks (`snaptrade-secret-plaintext`, `broker-sync-error-sticky`), and Sentry is still inert (`sentry-inert`).
  - Ledger rows are unique but not yet append-only; the triggers are package 28 (`uniqueness-invariants-comment-only`).
  - Mirrored portfolios never close positions, so Signal Simulate still prices every ticker a mirror has ever traded, and its worker keeps its own buying-power code (package 37).
  - Paper trades fill at the latest close, which during market hours is the previous session's (`current-price-is-previous-close`, package 53).
  - Notifications still link nowhere, and some are written for Guides, who have no user (`notifications-dead-ends`, package 41).
  - README's "Main limitations" still lists two problems wave 1 fixed: claim cards without results and an empty "Most Influential" tab.
- **Before merge.** Paste 0009 into Supabase (PostgreSQL 15 or later; run the duplicate preflight first). The PR gives the SQL, the journal row and a check.
- **Delivery from wave 3.** On 2026-11-02 the maintainer chose to ship the remaining waves in pairs, one PR each: 3+4, 5+6, 7+8 and 9+10, so four PRs instead of eight. Each pair's PR carries both waves' migrations, pasted in order before it merges, and packages 21, 22 and 25 join the first of them once their keys exist. [REMEDIATION_PLAN.md](REMEDIATION_PLAN.md) has the rules.

---

## 2026-10-26 — Remediation Wave 1: Correctness, Data Integrity, Tooling

Wave 1 of [REMEDIATION_PLAN.md](REMEDIATION_PLAN.md): packages 1–16, one commit each, no migration and no product decision. It closes 22 [KNOWN_ISSUES.md](KNOWN_ISSUES.md) entries and narrows 11 more; the register goes from 98 open issues (0 high, 26 medium, 72 low) to 76 (0 high, 20 medium, 56 low). Every package was re-verified against `c86b730` before it changed: line numbers had moved, but no package's approach did.

- **Problem, in short.** Market-hours crons were on fixed UTC times that slip an hour in winter (from 2026-11-02). The Polygon throttle was not a queue, and a keyless deploy could write dev prices into the ledger. The tRPC routers' Inngest clients missed the integration's prefixed keys, and production bundled a stale compiled `inngest.js`. Several scoring and consensus rules were wrong or unenforced. Claim cards, the "Most Influential" tab, PWA assets, the admin gate and firm attribution each had user-visible defects, and lint, CI and turbo did not check what they claimed to.
- **Found while verifying, and fixed in the same packages:**
  - `consensus-signal` threw on every run. It bound a JS `Date` inside raw SQL, and drizzle's postgres-js driver leaves date parameters to its own column mappers, so the driver failed (`ERR_INVALID_ARG_TYPE`), as markout did until 0.8.0. Consensus was never computed; locally only the seed's 2026-04-01 rows existed, and production likely has none. Package 5's window, computed in SQL, removes the bound date.
  - `influence-track` failed the same way on every claim whose author follows anyone, so no influence event was ever recorded; the aggregate's top-instruments query had the same fault. Fixed by package 6.
  - Claim timelines never loaded. tRPC's `useInfiniteQuery` adds `direction: "forward"` to the input, which failed `claims.list`'s own `direction` enum, so profiles, ticker pages and My Claims always showed "No claims yet." Package 10 renames the unused filter to `claimDirection`.
- **How it was verified.** Live, against the local Docker Postgres, the real Polygon and Hugging Face keys, and the local Next dev server. The Inngest dev server download (`npx inngest-cli`) was blocked in this session, so worker functions ran through their real handlers in a local harness that memoises `step.run` results and follows `step.sendEvent`. Test data was a set of `zz-w1-*` entities and claims in the local database. A real markout of 110 claims (23 minutes of throttled Polygon calls) produced their outcomes. Visual checks of pages behind sign-in used an uncommitted middleware tweak, because this session could not sign in to Clerk.
  1. Crons: the SDK's registration config carries `TZ=America/New_York` crons, and their next fire times move from 20:30/21:00/21:30/22:00/12:00 UTC this week to 21:30/22:00/22:30/23:00/13:00 UTC from 2026-11-02.
  2. Polygon: two lookups started together hit the network 12.5 s apart; `getLatestCloses(['AAPL','aapl','MSFT'])` made 2 requests, and a repeat returned from memory in under 50 ms; a keyless extraction of a rating dated 2026-10-20 stored a null entry instead of 22500.
  3. Inngest: a new test imports a router with only the prefixed keys set and sees them mapped (it fails with the import removed); `next build` bundles the mapping in a chunk the tRPC, Inngest and MCP routes all load; `/api/inngest` serves 16 functions from source.
  4. Scoring order: a test Player's outcomes came back in row order with a −9.62% loss first (max drawdown 0.0962); in exit order it is 0.0988, and two runs store identical values.
  5. Consensus: `active_claims` matched a SQL count of live claims for all 6 instruments; two NVDA ratings extracted by the real model ($240, $195) gave average 21750 cents and dispersion 1034 bps through REST v1, tRPC and the ticker page.
  6. Influence: one event for a followed Guide's active claim, none for its pending or rejected claims or a followed Player's; the Guide branch found a follower's claim 20 h later; repeats recorded nothing; with two invalid legacy-style rows added, the aggregate still counted only the 2 valid events and wrote no Player row.
  7. Targets: a Guide with an 8.7% and a 0.43% target went from coverage 1.0 to 0.5.
  8. EIV: a Guide scored at EIV 0 shows "No Edge" on its profile.
  9. Leaderboard: the v1 suite passes 13/13 (8 new cases), max drawdown and Brier rank ascending, `12m` returns 400, v1 matches tRPC, and `npx @redocly/cli lint` reports the served spec valid.
  10. Claim cards: a 1-day NVDA claim marked out on real Polygon shows ✗ −0.29%; a claim exiting today shows "Awaiting result"; api caller tests check `claims.list` and `social.feed` against SQL.
  11. Most Influential: the chip and the dashboard's Trending Influencers list the same Guide with 2 events.
  12. Profile actions: Follow while signed out now toasts the server's error.
  13. Admin: 20 role lookups for one user made one Clerk `getUser` call (counted with a temporary log, since removed).
  14. PWA: production returns 404 for `/manifest.json` and `/offline` today; a local production build serves both signed out, activates the service worker with `/offline` precached, and shows it when the server is down.
  15. Resolver: a new database suite (a Clerk user holding a firm's slug gets a separate Guide at `-2`, names are capped, long slugs keep their suffix) fails 4 of 5 cases on the old code.
  16. Tooling: `pnpm -r check` and `pnpm lint` pass; root `pnpm test` force-executes every test task and passes `TEST_API_KEY` through; the whole CI job, reproduced in a fresh clone under `env -i` with no `.env.local` and empty Clerk keys, passes.
- **Not fixed.**
  - The Polygon queue is per serverless instance (`polygon-throttle-not-serialized`, now low; D23, package 77). `getLatestClose` and `getLatestCloses` have no callers yet (packages 19, 20 and 37).
  - An instrument whose live claims have all expired keeps its last stored consensus row until another run writes one; daily refresh is package 29.
  - Not checked in a browser, for want of a Clerk session: your own profile hides Follow and Mirror; a mirrored profile reads "Mirroring"; a signed-in non-admin gets 404 on `/admin/*` while the admin keeps access.
  - Lint passes with 12 warnings (unused variables, `console`, and `@next/next/no-assign-module-variable` on the Learn module page). The OpenAPI spec has no `license`; Redocly warns about it.
  - Whether production ever lacked an unprefixed `INNGEST_EVENT_KEY` is unknown (listing Vercel env names was blocked in this session); the mapping is safe either way.
- **Deadline.** Package 1 must be deployed before Monday 2026-11-02, when US daylight time has ended; if the wave slips, its commit can be cherry-picked alone.

---

## 2026-10-06 — Next-Close Entry Prices; Holiday-Safe Markout

Fixes the high-severity `self-logged-claim-lookahead` and the medium `markout-holiday-exit-never-priced`, and most of `fallback-prices-in-ledger`, from [KNOWN_ISSUES.md](KNOWN_ISSUES.md). The design was agreed with the maintainer: next close for all undated claims, with existing claims keeping their stored prices.

- **Problem.**
  - `claims.submit` stored `getCurrentPrice()`, which is always the previous session's close, while the claim was timed at submission. A Player could log a 1-day call at 15:00 ET and be credited with the move they had just watched. The target-hit window leaked the same way.
  - Live-ingested Guide claims without a rating date used the same price.
  - A failed entry lookup left a claim that never scored.
  - An exit on a market holiday was retried for ever.
- **Fix.**
  - Pure, unit-tested rules in [markout.ts](../packages/scoring/src/markout.ts):
    - `firstCloseDateAtOrAfter` (US Eastern, DST-aware, weekends skipped);
    - `computeMarkoutFromBars`: entry is the first bar on or after that date, the exit is the first bar on or after entry + horizon, the target window starts after entry, and a session counts only from 16:30 ET on its date.
  - [markoutClaim.ts](../apps/worker/functions/markoutClaim.ts) fetches one bar range per claim.
  - `claims.submit` and live extraction store `entry_price_cents = null`. Dated paths (rating date, backfill) are unchanged.
  - Claims stored before this change keep their stored prices, and keep the `created_at + horizon` exit.
  - Mirroring retries instead of opening a paper trade at no price. Claim cards say "Entry: first close after claim" (the price itself is on the outcome; the claim row stays null).
- **Verified live** with real Polygon data and the local database:
  - The same AAPL long, made 2025-09-16 at 15:00 ET with a 7-day horizon. Under the old rule it was entered at $236.70 (the previous close) and scored **+7.49%**. Under the new rule it was entered at $238.15, Polygon's official close for that day, and scored **+6.84%**.
  - A 1-day claim made on 2025-11-26, whose exit fell on Thanksgiving, rolled to the next session and scored +0.47%. The old code would have retried it for ever.
  - The real `claims.submit` stored a null entry in **9 ms**. It previously waited on a 12.5 s throttled lookup.
  - 19 new unit tests (scoring: 106 in all). An adversarial review found that undated claims could cost a Polygon call before their exit existed; markout now skips the fetch until the exit session has closed (`markoutDueDate`).
- **Not fixed.**
  - On early-close days (13:00 ET), a claim made between 13:00 and 16:00 ET is entered at that day's 13:00 close. That close is before the claim, but such days are rare.
  - Paper trades and the ticker page still use the previous close (`current-price-is-previous-close`).
  - Claim cards still don't show outcomes (`claim-outcomes-not-shown`).

---

## 2026-10-06 — Stored Daily Market Regime; No Made-Up Index Values

Fixes the high-severity `regime-lookup-on-interactive-pages` and the medium `index-fallback-fabricates-values` from [KNOWN_ISSUES.md](KNOWN_ISSUES.md). Design agreed with the maintainer: store a daily regime rather than cache it.

- **Problem.** Every leaderboard view, and every MCP `get_current_regime` call, recomputed the market regime with ~25 throttled Polygon calls. Measured on the local app: `regime.current` took **177 s**. The Upstash cache would only have helped after the first visitor each hour.
- **Fix.**
  - New table `market_regimes` (migration 0008): one row per weekday, with returns in basis points and `defaulted_fields` naming any indicator that was unavailable. A day where all three are unavailable is refused rather than stored.
  - New job `market-regime-snapshot` (weekdays 21:30 UTC) writes the row. Scoring reuses the same day's row through `ensureRegimeSnapshot`.
  - [regime.ts](../packages/api/routers/regime.ts), `leaderboard.bestInCurrentConditions` and MCP read the latest row through [marketRegime.ts](../packages/api/lib/marketRegime.ts), and never call Polygon. Before the first row exists they return nothing, not a default.
  - The leaderboard badge now says "as of {date}", plus "partial data" when an indicator was defaulted.
- **Discovery: the Polygon plan has no index data.** `I:VIX` and `I:SPX` both return 403 NOT_AUTHORIZED, probed directly. With a key configured, `getIndexSnapshot` silently returned the dev constants (VIX 18, SPX 5300), and the S&P leg fell back to its default too. So the "live" regime had never seen real VIX or S&P data.
  - It now throws instead.
  - The S&P 500 30-day return is measured on SPY, which the plan covers.
  - VIX is recorded as defaulted in every snapshot.
  - Without a key, all three indicators are marked defaulted, so a keyless environment never stores a snapshot.
- **Verified live** on the local app and Docker database with the real Polygon key:
  - The snapshot job took 163 s in the background and stored `bull`: SPY +0.60% (60 bps), dispersion 2.08% (208 bps), VIX defaulted.
  - Afterwards `regime.current` took **0.39 s** and `bestInCurrentConditions` **0.27 s**, both with data. With no snapshot both answered in under 0.5 s with nothing.
  - The real scoring job ran in 0.1 s on the stored regime and tagged today's EIV rows `bull`.
  - New unit tests cover the basis-point conversion both ways.
- **Not fixed.** Sector dispersion came out at 5.16% in an earlier run and 2.08% in this one, from the same dates. This fits `polygon-throttle-not-serialized`: paired calls exceed the 5-per-minute plan, so some ETF legs can be rate-limited and dropped silently. The regime filter chips are still empty (`leaderboard-regime-filter-empty`).
- **Migration 0008 must be applied to Supabase before this deploys.** Until the first weekday run at 21:30 UTC (or a manual run of `market-regime-snapshot` from the Inngest dashboard), the leaderboard shows no regime.

---

## 2026-10-06 — MCP Server Reachable at `/api/mcp`

Fixes the high-severity `mcp-unreachable-basepath` from [KNOWN_ISSUES.md](KNOWN_ISSUES.md).

- **Cause.** [route.ts](../apps/web/app/api/mcp/route.ts) called `createMcpHandler` with no config. mcp-handler 1.1.0 derives its endpoint as `${basePath}/mcp` with `basePath` defaulting to `""`, so it answered only at `/mcp`. Every request that passed the API-key check got 404, and no agent tool had ever worked in production.
- **Fix.** Pass `{ basePath: "/api" }` as the third argument.
- **Verified live** against the local web app and Docker database, with a test key created only in the local database:
  - Without the fix, `tools/list` returned 404. With it, `tools/list` returned 200 listing all 7 tools, and a `get_leaderboard` tool call returned data. No key still returns 401.
  - The repo's integration suites (`apps/web`, MCP plus REST v1) passed 18/18. The authenticated MCP test could never pass before. The suite's default `TEST_ENTITY_SLUG` (`demo-guide`) exists in no seed, so it needs a real slug.
- **Not fixed.** MCP write tools still act as the admin who created the key (`mcp-acts-as-admin`), and the tools return less than they promise (`mcp-tool-contract-gaps`).

---

## 2026-10-05 — Docs Coherence Audit

The tracked docs had drifted from the code. The README's setup could not work as written, `docs/NEXT_SESSION_PROMPT.md` named a model pin the code no longer has, `SPRINT_LOG.md` still gave Qwen as the default, and the README promised Facebook and X sign-in. This pass rewrote the docs against the code at `cd63901` (= `origin/main`, after PRs #6–#9). No application code changed: only Markdown docs and `.env.example`.

### How the audit was done
1. **Code map.** Six readers each mapped one area (product, server interfaces, workers, ingestion, scoring and data model, infrastructure) and cited `path:line` for every fact. A seventh, critic pass spot-checked them and corrected their errors (e.g. the S&P expansion is 50 tickers, not ~43; the Polygon throttle does not queue concurrent calls).
2. **Findings.** The seven reports raised 198 raw incoherences, many of them duplicates. They were merged into 109 distinct issues, and each issue went to a verifier told to refute it from the code, rewrite it where it overstated, and re-judge severity. **None was refuted: 31 were confirmed as stated and 78 rewritten. Final severities: 3 high, 30 medium, 76 low.**
3. **Facts sheet.** One shared sheet of verified facts (claim lifecycle, schedules, interfaces, env vars, setup, operations) fixed the wording every doc writer had to follow, so the docs agree with each other as well as with the code. Facts the code cannot show (production keys, the Clerk instance, the Supabase migration procedure) came from the maintainer.

Baseline measured with no `.env.local`: scoring 87, shared 16, api 5, ingestion 56 passed + 6 skipped (live LLM), web 18 skipped; `pnpm check` passes in all 7 packages.

### Docs rewritten or created
- **[README.md](../README.md), rewritten** for new users first, then developers. Its setup failed as written: `cp .env.example .env` creates a root `.env` that no tool reads, `.env.example` pointed `DATABASE_URL` at port 5432 while compose publishes 5433, and it ran `db:generate` (only needed after a schema edit) as a setup step. It also listed "Cache: Redis 7", which no code uses (all Redis access is Upstash REST).
- **[docs/KNOWN_ISSUES.md](KNOWN_ISSUES.md), new.** The register of the verified issues, with evidence: 103 open (3 high, 29 medium, 71 low). The other 7 of the 109 were docs drift fixed by this pass and are listed there under "Fixed by this docs update". The 103rd, `markout-holiday-exit-never-priced` (a claim whose end date is a market holiday never gets an outcome), was found by the final cross-document review and verified against the code. Remove an entry when its fix merges, citing the PR.
- **[docs/EXTERNAL_KEYS.md](EXTERNAL_KEYS.md), rewritten** to cover every env var the code reads. It claimed Upstash would stop every price lookup hitting Polygon (only regime indicators are cached; prices never are), that `X-RateLimit-*` headers prove Upstash works (they are sent either way), and that Sentry is disabled until the DSN is set (nothing loads the Sentry configs, so the DSN alone does nothing).
- **[docs/CHANGELOG.md](CHANGELOG.md), brought up to date.** It stopped at [0.7.0] (2026-04-14), so nothing after that (May–October) was recorded.
- **[docs/NEXT_SESSION_PROMPT.md](NEXT_SESSION_PROMPT.md), rewritten.** It said extraction was pinned to `openai/gpt-oss-120b:cerebras` and listed `LLM_MODEL(+FALLBACK)` as configured. The code now defaults to `:fastest` models, and both variables were deleted from Vercel and `.env.local` today.
- **[SPRINT_LOG.md](../SPRINT_LOG.md), rewritten** as an index of all phases. It covered only Sprints 1–2.
- **[.env.example](../.env.example), updated** to list every variable the code reads, with the file to copy it to. It used port 5432, omitted variables the code reads (`INGEST_POLYGON_NEWS`, `NEXT_PUBLIC_APP_URL`, `CLOUDFLARE_R2_PUBLIC_URL`, `INNGEST_DEV`) and did not say that some listed ones are read by nothing (`REDIS_URL`, `SENTRY_AUTH_TOKEN`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL` / `_UP_URL`).

### Most important verified code issues (none fixed here)
Full list with evidence: [KNOWN_ISSUES.md](KNOWN_ISSUES.md).
- **Self-logged claims can bank a move the user already saw (high).** [`claims.submit`](../packages/api/routers/claims.ts) records [`getCurrentPrice()`](../packages/shared/src/polygon.ts), which is the previous session's close, and markout exits at the close on `created_at + horizon`. A 1D claim submitted at 15:00 ET spans two sessions, most of the first already visible. The outcomes are append-only.
- **MCP answers 404 at its own route (high).** [route.ts](../apps/web/app/api/mcp/route.ts) calls `createMcpHandler` with no config, and mcp-handler@1.1.0 then serves only `/mcp`. Every authenticated request to `/api/mcp` gets 404; only the 401 auth gate works. The smoke tests logged below under 2026-05-05 checked only the 401.
- **The leaderboard page waits about 2.5–3 minutes (high).** `regime.current` and `leaderboard.bestInCurrentConditions` each run `getRegimeIndicators`: ~25 Polygon calls behind the 12.5 s throttle, cached for 1 h only with Upstash (last recorded as unset in production). `httpBatchLink` batches them with `leaderboard.top`, so the whole table shows skeleton rows until both finish.
- **Leaderboards have no minimum sample.** Every board sorts `value DESC` with no outcome-count gate, so 1 correct call out of 1 shows 100% hit rate above long records. The regime chips and "Most Influential" always come back empty: only `eiv` rows carry a regime tag, and `influence_events_30d` lives in `influence_scores`, not `scores`.
- **Mirroring a Guide never logs a trade.** Only `claims.submit` emits `claims/created`; ingested, backfilled and admin-approved claims emit nothing. Guides are created only by ingestion or the seed, never by sign-up, so a `Mirror: <Guide>` portfolio stays empty.
- **Consensus refreshes only on days a claim matures.** Consensus and the influence aggregate run on `scoring/completed`, which follows `markouts/completed`, which [markout.ts](../apps/worker/functions/markout.ts) sends only when it writes an outcome (backfill likewise). New claims do not move consensus until then, and the UI shows no as-of date.
- **Production bundles a stale compiled Inngest client.** `apps/worker/inngest.js` (committed 2026-04-02) sits beside `inngest.ts`, and Next's webpack resolves `.js` first, so production loads the old file without the `INNGEST_WORKFLOW_` key mapping while `tsx` scripts load the `.ts`. It works today only because `/api/inngest` imports `inngest-env.ts` first. A future change to `inngest.ts` would silently not ship.
- **A failed entry-price lookup leaves a claim that never scores.** [extractor.ts](../packages/ingestion/src/extractor.ts) and the backfill's entry-price resolver swallow the error and insert `entry_price_cents` null. Markout skips the claim on every run, counting it only in its "skipped" total; nothing repairs it or names it.

### Could not verify
- Production env vars could not be re-listed (Vercel CLI token expired; the connector lacks env-list permission). The docs give `docs/EXTERNAL_KEYS.md`'s 2026-07-02 status as "last recorded".
- If production has only the `INNGEST_WORKFLOW_`-prefixed Inngest keys, the API routers' own clients (`claims.ts`, `social.ts`, `instruments.ts`) may never see a key, depending on module load order: `claims/created` and `social/followed` sends would fail silently, and admin instrument creates would throw after inserting. An unprefixed `INNGEST_EVENT_KEY` in Vercel would settle it.

### Scope notes
- The gitignored local specs (`CLAUDE.md`, `AGENTS.md`, `architecture.md`, `build_spec.md`, `data_model.md`, `prompts.md`) were deliberately out of scope: not read, not edited. Tracked code comments still cite them (e.g. `build_spec §2.x` in seven `packages/scoring/src` files, `CLAUDE.md §6` in `packages/api/lib/snaptrade.ts`), and a clone cannot follow those references.
- Earlier entries in this log are left as written, superseded statements included (the `:cerebras` default, the demo-adapter fallback, `INNGEST_API_KEY`). The only change is that repo links in the 2026-05-05 entries now resolve from `docs/`. The newest entry on a topic wins.
- The five entries headed 2026-05-05 were committed on 2026-06-26 (four) and 2026-07-02 (the E2E smoke test); their headings are unchanged.
- **Instrument scope (maintainer decision).** Mag-7 only is deliberate until the core product has matured; expansion is planned for after that. The docs describe the Sprint 6 S&P tooling as dormant groundwork, and the KNOWN_ISSUES entries it would trigger as latent until then.

---

## 2026-10-05 — Backfill: Active Claims Only, Retries That Recover

Two bugs in the [backfill worker](../apps/worker/functions/backfill.ts), both reproduced live on `main` by running the real handler against local Postgres, the HF LLM and Polygon, with an Inngest-like memoise-and-retry step runner:

- **Pending claims were scored.** Backfill matured every claim of a post, so `pending_review` claims earned outcomes, and `score.ts` (which joins outcomes on entity only) counted them. On `main` one vague post's 4 pending claims all got outcomes. Backfill now matures only `active` claims. Claims held for review are matured by the daily markout once approved.
- **A retried extraction lost the post.** One step inserted the event and extracted. When extraction threw, the retry found the event it had just inserted and returned early, so the post kept 0 claims. Insert and extraction are now separate steps, so a retry re-runs only the extraction.

An adversarial review then found that the split introduced new failure modes, now fixed:
- A post whose extraction fails on every attempt would have failed the whole run. It is now skipped and listed in `failedEventIds`.
- The extra step per post pushed large archives toward Inngest's 1,000-steps-per-run limit. Posts naming no Mag-7 instrument now skip the extract step.
- The ingest step has a new ID, so a run in flight at deploy does not replay the old step's result shape.
- The active and pending counts are read from the table, so they stay exact across retries.

Verified live: a post failing once recovered all 7 claims, each with an outcome. A vague post kept 4 `pending_review` claims with 0 outcomes. A post failing every attempt was skipped while the run finished.
With #8's all-or-nothing claim insert, a retried extraction now recovers the whole post, not just the claims written before a failure.

**Defence in depth: only active claims' outcomes count anywhere.** `score.ts`, the daily digest's "resolved outcomes" and the landing page's outcome count (`entities.stats`) now join outcomes to `active` claims only. Production had outcomes on active claims only (checked 2026-10-05), so no published history changes. Live on local data with 4 outcomes left on pending claims by the old backfill: `main`'s scoring gave that firm 6 score rows and a perfect hit rate of 1.000 from claims nobody had approved; the new code gives it none, and the landing count drops from 22 to 18.

### Not fixed
- A post whose extraction exhausts its retries is skipped. Re-sending the archive also skips it, because its event exists. Recovering it needs a manual `processExtraction` call.

---

## 2026-10-05 — Claim Inserts: Integer Confidence, All-or-Nothing Writes

Two defects in `processExtraction`'s write path ([extractor.ts](../packages/ingestion/src/extractor.ts)):

- **A fractional confidence crashed the insert.** `confidence_score` was clamped to 0-100 but never rounded, and `claims.confidence` is an integer column, so a model answering `0.85` or `72.5` failed the whole insert ("invalid input syntax for type integer"). The new `parseConfidenceScore` rounds and clamps, and reads values in (0, 1] as fractions (0.85 → 85), mirroring how `extraction_confidence` is rescaled.
- **A post's claims are written all-or-nothing.** They used to be inserted one at a time with no transaction. A failure partway through left the earlier claims in place, and on retry the existing-claims guard skipped the event, so the rest were lost. Every claim is now resolved first and written in one multi-row insert. Cross-source dedupe gains an in-batch check, because its query cannot see claims from the same post before they are written.

Verified live on local Postgres: a two-row insert with one bad row wrote neither. A real extraction mixing a dated rating (backdated `created_at`) and an undated call (database default) inserted both correctly. On the backfill lane, a retry recovers the whole post only together with [#7](https://github.com/nmasamba/deepmint/pull/7)'s separate extraction step.

---

## 2026-10-05 — Extractor Integrity: Truncation, Stated Horizons, Verified Quotes

Whatever extraction writes as `active` becomes a permanent published score, so
three silent failure modes in [extractor.ts](../packages/ingestion/src/extractor.ts)
now fail loudly or fall back to review.

- **Truncation no longer reads as "no claims".** `LLM_MAX_OUTPUT_TOKENS` 1024 → 4096 (19% of real posts overflowed 1024; none at 4096). `callExtractionLLM` now throws on `finish_reason: "length"`, empty content, unparseable JSON or a missing `claims` array, so the fallback model and then Inngest retries handle it. A seven-call Mag-7 post measured 2,842 output tokens with the new prompt and truncates at 1024 under both old and new prompts; it is now a live test. Only the Mag-7 pre-filter returns a genuine empty result.
- **[extract.ts](../apps/worker/functions/extract.ts) isolates failures per event.** Once a step's retries are spent, the failure is logged and returned in `failedEventIds`, and the loop continues. Without this, one post that fails every time (e.g. >4096 tokens) would stop the rest of the day's batch.
- **Horizons are no longer invented.** The prompt asks for the author's exact horizon words or null (`horizon_stated`), kept only if found verbatim in the source. `isExplicitHorizon` accepts only a whole phrase naming the same grid duration ("within 90 days", "12-month price target"). Vague ("near term", "long term"), ranged ("next 3-5 years"), calendar-dated ("by 2028"), approximate ("4 weeks", "a quarter") and bare spelled-out units ("one day" means *someday*, "a year" is often a rate) are never explicit.
- **Every claim carries a verifiable quote.** `source_excerpt` is stored only if `verifyVerbatim` finds it in the input after decoding HTML entities (`&#8220;`) and collapsing whitespace, on token boundaries (so "$30" does not verify inside "$300", nor "3 months" inside "13 months"). NUL entities are never decoded (Postgres text rejects them).
- **Routing.** `active` only if confidence ≥ 0.8, attribution passes, a verified quote exists, and the horizon words *inside that quote* explicitly name `horizon_days`. Otherwise `pending_review`, with both fields stored and shown in the [admin review queue](../apps/web/app/(app)/admin/review/page.tsx). `claims.pendingReview` already selects every claim column.
- **Migration [0007_cool_mercury.sql](../packages/db/drizzle/0007_cool_mercury.sql):** `claims.horizon_stated`, `claims.source_excerpt`, both `text`, nullable, no default, no row updates. Applied locally; **must be applied to Supabase before the PR merges.**
- **Models are no longer pinned to a provider.** The fallback `meta-llama/Llama-3.3-70B-Instruct:groq` returned 404 because Groq stopped serving that model on the HF router. Both defaults now use the router's `:fastest` policy (`openai/gpt-oss-120b:fastest`, `meta-llama/Llama-3.3-70B-Instruct:fastest`), so the router picks a live provider at request time and a provider dropping a model fails over without a config change. Benchmarked through the real `extractClaims` path with the fallback disabled: primary 17/18 (median 0.67s; the one miss was a quote that failed verification, so it failed closed), fallback 18/18 (median 3.9s). With a broken primary, the fallback returned all 7 claims. **`LLM_MODEL` and `LLM_MODEL_FALLBACK` should be deleted** from `.env.local` and Vercel: an explicit value overrides the default, and a pinned provider disables the failover. They remain as emergency overrides; an empty `LLM_MODEL` now also means "use the default".
- **Which model answered is visible.** The router names the provider it picked in an `x-inference-provider` header. `extractClaims` and `processExtraction` now return `model`, e.g. `openai/gpt-oss-120b:fastest (cerebras)`. Every extraction logs `[extractor] Answered by …`, and the extract worker's per-event log line and step output in the Inngest dashboard include it.

### Known limits / follow-ups
- Headroom: seven calls with quotes use ~70% of 4096. A post with ~10+ calls can still overflow. It now fails loudly per event instead of vanishing.
- A model that drops words from a phrase it is told to copy ("12 months" out of "6 to 12 months", "over the past 12 months") can still pass if the shortened words sit inside the quote.
- Pre-existing, out of scope: backfill matures and scores `pending_review` claims (no status filter in [backfill.ts](../apps/worker/functions/backfill.ts) or the `score.ts` join), and a retried backfill step skips extraction. Cross-source dedupe can also keep an unevidenced pending copy over a later evidenced one.

---

## 2026-08-03 — Rating Attribution Lane + Scoring Fairness Fixes

Set out to wire external keys (Tier 1 Upstash), pivoted to "start scraping analyst
ratings", and ended up finding that the scoring engine made the product's core
thesis mathematically impossible. Schema migration `0006` is applied to Supabase
and local; all code below is verified but **the ingestion lanes are parked** —
see Blocked.

### Rating attribution (§1)

Claims are now credited to the **firm that issued** a rating, not the publication
that carried it — otherwise the leaderboard ranks Yahoo Finance. `events.entity_id`
keeps provenance (the carrier); `claims.entity_id` is the resolved issuer via the
existing `resolveOrCreateGuide`.

- **Migration [0006_cultured_junta.sql](../packages/db/drizzle/0006_cultured_junta.sql)** — `claims.source_kind` / `rating_grade` / `rating_action` / `analyst_name`, `events.publisher`. All nullable, **no defaults**, so existing rows are untouched (invariant #1). Single ledger, discriminated by `source_kind`: separating Wall Street ratings into their own table would force `markout`/`score`/`consensus`/`/api/v1`/MCP to union two sources and would break the one-leaderboard thesis.
- **[polygonNews.ts](../packages/ingestion/src/sources/polygonNews.ts)** — new adapter on the existing Polygon key. `capturedAt` comes from the article's own publish time, never `now()`: the demo adapter's wall-clock `capturedAt` made every content hash unique and defeated dedupe entirely.
- **[extractor.ts](../packages/ingestion/src/extractor.ts)** — attribution fields, a publication denylist (`isValidAnalystFirm`) so a publication can never mint a Guide, `parseRatingDate` (rejects calendar-overflow dates like `2026-02-31`), backdating to the rating date with EOD entry pricing, and **cross-publication dedupe** on `(entity, instrument, direction, horizon, date)` — without it one upgrade reported by three outlets counted three times.
- **Demo adapter fallback REMOVED** ([ingest.ts](../apps/worker/functions/ingest.ts)) — an unconfigured environment now no-ops instead of writing fabricated claims into an append-only ledger.
- `polygonRateLimit` exported from [polygon.ts](../packages/shared/src/polygon.ts): news and prices share one account quota and must share one limiter (separate limiters caused the observed 429s).

### Source evaluation — both lanes parked

- **Free per-ticker RSS: dead.** 237 unique articles across Yahoo/Nasdaq/Seeking Alpha → **45 sent to the LLM → 0 claims**. RSS carries teasers, not articles (median body: Yahoo 140 chars, Nasdaq 110, **Seeking Alpha 0 — title only**). Only 3 of 237 named both a firm and a rating.
- **Polygon news: works, but yields nothing usable.** 8.8% of articles carry firm+rating signal vs RSS's 1.3%, but a live run over 210 articles produced **0 attributed ratings** — only editorial headlines ("Should You Buy Apple Stock Before July 30?" → `AAPL short, conf 0.9`). The attribution gate correctly routed all of them to `pending_review`. Parked behind `INGEST_POLYGON_NEWS=1` so a deploy can't silently enable it.
- **Finnhub: blocked, and not by money.** `/stock/upgrade-downgrade` is the only firm-attributed endpoint and is **premium**. More seriously, their ToS bars redistributing data *or derived results* to third parties, bars business use on personal plans, and requires deleting stored data when a subscription ends — which directly contradicts invariant #1. No engineering workaround.
- **Best remaining option: Benzinga via Massive/Polygon** ($99/mo, stable `benzinga_firm_id`, split-adjusted targets, history to 2011). Every provider's cheap tier is individual-use-only, so this is a commercial conversation, not a config flag.

### Scoring fairness (§2) — partially fixed

Adversarial review asked whether ingesting ratings at scale would produce a *fair*
board. It would not, and the cause is pre-existing:

- **`targetPrecision` had three defects**, one severe and live today: `Math.abs` on *both* the target move and the actual move meant a long from 100 with a 120 target closing at 80 — a 20% loss on a call for a 20% gain — scored a **perfect 1.000**. Now a signed ratio, returns `null` (not 0) when no target was published, and excludes trivially small targets.
- **`confidenceMultiplier`** ([consensus.ts](../packages/scoring/src/consensus.ts)) — was `0.5 + c/200` applied only when non-null, so *stating* any confidence was a penalty and saying nothing was the maximum. Now centred on 1.0, range [0.75, 1.25], **clamped** (`claims.confidence` has no CHECK constraint and is writable via tRPC/MCP: confidence 10000 bought 50.75× under the old form).
- **Read layer** — `deletedAt` was filtered in **zero** queries (soft-deleted entities ranked publicly); `leaderboard.top` had no horizon default so entities appeared up to 7× each; `ticker.topGuides`/`topPlayers` had no `asOfDate` filter so one guide appeared once per scoring date; `addScore` now rejects non-finite values (`NaN.toFixed(6)` is the string `'NaN'`, which Postgres accepts and orders **greater than all numerics** — one degenerate entity would have taken rank #1 everywhere).
- **`bestInCurrentConditions` had never returned a row.** It filtered `regime_tag = currentRegime` against `eiv_overall`, which is written with `regimeTag` null; `NULL = 'bull'` is never true. Repointed at the regime-tagged `eiv` row.

**NOT fixed — the structural bias remains.** `computeRegimeAwareEIV` multiplies a
probability by a mean return whose units are "per horizon window", with no
normalisation. Reproduced against the real function: identical hit rate and sample
size, **EIV 9.9 at 1-year vs 0.8 at 30-day — a 12× gap from the measurement window
alone**. A firm at a ~58% hit rate on 1-year Mag-7 longs (worse than buy-and-hold)
outranks a *perfect* 36-call 30-day analyst. Design work is done (horizon-neutral,
benchmark-subtracted, empirical-Bayes shrunk — a lower confidence bound is wrong as
a ranking key because it rewards variance for cohorts above ~10) but deliberately
deferred: it needs an `instrument_baselines` table, a base-rate worker, and a
read-only dry run before anything writes.

Also noted: `regimePenalty` is permanently 0.4 (`regimeHistory` is passed as a
literal `[]`), and `checkAntiGaming` is **dead code** — never called, so there is no
minimum-sample gate for anyone.

### Corrections

- **`.env.local`'s `DATABASE_URL` points at local Docker (`localhost:5433`), not Supabase.** Earlier findings in this session labelled "production" were local dev data. Production is reachable only via the Vercel env var, which `vercel env pull` returns as `[SENSITIVE]`.
- Consequently "no Inngest cron has ever fired in production" is **unproven**. With production empty, every cron correctly no-ops, so "never ran" and "ran and did nothing" are indistinguishable from data. Only the Inngest dashboard can settle it.

### Production state (verified 2026-08-03)

Schema `0006` applied and confirmed. **Every table is empty** — `entities`, `claims`,
`events`, `outcomes`, `scores`, `audit_roots`, `api_keys` all 0.

This reframes Tier 1: `docs/EXTERNAL_KEYS.md` calls Upstash urgent because `/api/v1`
and the MCP write tools are an "unprotected write path", but with **0 api_keys**
every request 401s at `authenticateRequest` *before* `checkRateLimit` is reached —
and the limiter keys on the authenticated key id, so it cannot throttle
unauthenticated traffic either. Upstash matters **before the first `dm_live_` key is
issued**, not now.

### Blocked on dashboard configuration (both external, neither is code)

1. **Inngest** — endpoint healthy (`has_signing_key:true`, 15 functions, `mode:"cloud"`) but whether Inngest Cloud actually invokes the crons is unconfirmed.
2. **Clerk webhook** — the operator has signed in to production yet `entities = 0`. The route is deployed and reachable (`POST /api/webhooks/clerk` → `400 Missing svix headers`) and `/api/webhooks(.*)` is in `isPublicRoute`, so the failure is dashboard-side: either the endpoint is not registered in Clerk, or the account predates it. Note the route handles **only `user.created`** — an existing user never gets an entity retroactively, so this needs a webhook replay or a manual entity insert.

Verification: typecheck 8/8 · scoring 87 · ingestion 44 (incl. live LLM) · shared 16
· api 5 · web 18 skipped (needs `TEST_API_KEY`). All four modified read-layer queries
executed against a real database to prove the SQL is valid.

---

## 2026-05-05 — Full E2E Smoke Test + Inngest Production Wiring

Ran a full end-to-end smoke test across three dimensions (build+tests, live LLM
extraction, production endpoints). **All green after fixes.**

**Passing:** typecheck 8/8; scoring 84, shared 16, api 5, ingestion 34 (live LLM
incl. multi-claim), web 18 skipped; live extraction `openai/gpt-oss-120b:cerebras`
2/2 claims @ 842 ms; prod homepage 200, `/api/mcp` 401, `/api/v1/*` 401, openapi 200.

**Two production-only bugs the smoke test caught** (invisible to local tests +
typecheck — both about the Inngest endpoint the Vercel<>Inngest integration
depends on):
- **`/api/inngest` was Clerk-blocked (404)** → added `/api/inngest(.*)` to `isPublicRoute` in [middleware.ts](../apps/web/middleware.ts). Inngest Cloud authenticates via the signing key, not a Clerk session (same pattern as `/api/v1`, `/api/mcp`).
- **Signing key not detected (500 "no signing key found")** → the integration provisions `INNGEST_WORKFLOW_`-prefixed keys, and the env-var mapping ran *after* `inngest/next` was imported (ES imports are hoisted in source order). Moved the mapping into a dedicated side-effect module ([inngest-env.ts](../apps/web/app/api/inngest/inngest-env.ts)) imported first in the route.

**Result:** `GET /api/inngest` → 200 `{has_event_key:true, has_signing_key:true, function_count:15, mode:"cloud"}`. The background pipeline is wired for production; remaining human step is confirming the app is synced in the Inngest dashboard (the Vercel integration auto-syncs on deploy).

---

## 2026-05-05 — Inference Provider Benchmark + Model Switch

Investigated the slow/timing-out multi-claim extraction by benchmarking the HF
router across inference providers (harness: [bench-providers.ts](../packages/ingestion/scripts/bench-providers.ts)).

**Root cause:** the configured `Qwen/Qwen3-235B-A22B` is **deprecated** — Together
and Fireworks return `410 ... deprecated and no longer supported`; default/`fastest`
routes now fail with connection errors (the 120s+ timeouts).

**Benchmark (multi-claim prompt, fastest successful run, all extracted 2/2 claims):**

| Model : provider | Latency |
|---|---|
| `openai/gpt-oss-120b:cerebras` | **722 ms** |
| `meta-llama/Llama-3.3-70B-Instruct:groq` | 820 ms |
| `openai/gpt-oss-120b:groq` | 1,251 ms |
| `Qwen/Qwen3-32B:groq` | 2,352 ms |
| `Qwen/Qwen3-235B-A22B-Instruct-2507:together` | 2,906 ms |

Cerebras/Groq (custom silicon) are ~170–250× faster than the deprecated model's
timeout. Several combos were also deprecated/404 (Cerebras dropped Llama-3.3-70B
and Qwen3-32B), confirming provider churn is recurring.

**Decision:**
- Default model → `openai/gpt-oss-120b:cerebras` (winner); `DEFAULT_MODEL` in [extractor.ts](../packages/ingestion/src/extractor.ts) updated (the old default was the now-dead model).
- Added a **fallback model** (`LLM_MODEL_FALLBACK`, default `meta-llama/Llama-3.3-70B-Instruct:groq`): `extractClaims` tries the primary, then the fallback on error, so a single deprecation can't break the pipeline.
- `.env.local` / `.env.example` updated. **Vercel: update `LLM_MODEL` and add `LLM_MODEL_FALLBACK`** or prod keeps using the deprecated model.

Result: the full live ingestion suite (34 tests) now passes in **3.5s** (was ~12 min with 3 timeouts).

---

## 2026-05-05 — MCP Server for AI Agents (§3)

Expose Deepmint to AI agents over MCP (streamable HTTP), reusing the existing
tRPC routers and dm_live_ API-key auth. Verified: typecheck 8/8, production
build registers `ƒ /api/mcp`, and a runtime smoke test against `next start`
returns 401 for unauthenticated/invalid keys (auth gate works, Clerk bypass
works, mcp-handler runs).

- **`/api/mcp` route** ([route.ts](../apps/web/app/api/mcp/route.ts)) via `mcp-handler` (`createMcpHandler` + `withMcpAuth`). Read tools — `get_current_regime`, `get_consensus`, `get_leaderboard`, `get_entity_track_record`, `search_instruments` — call the tRPC routers through a new `createCaller` (single source of truth). Write tools — `submit_claim`, `add_note` — let an agent participate as a first-class entity (scored/audited like a human); they require the `claims:write` scope + an owning entity.
- **tRPC server-side caller**: added `createCallerFactory` ([trpc.ts](../packages/api/trpc.ts)) and `createCaller` ([root.ts](../packages/api/root.ts)), exported from the package.
- **Auth reuse**: `authenticateRequest` now accepts the `claims:write` scope and returns the key's `createdBy` (owning entity). `VALID_SCOPES` (apiKeys router) gained `claims:write` so admins can mint agent keys. Transport-level gate requires a valid key with `consensus:read`; per-tool checks gate writes.
- **Middleware**: added `/api/mcp(.*)` to `isPublicRoute` ([middleware.ts](../apps/web/middleware.ts)) so Clerk session auth doesn't block the API-key-authenticated endpoint (parallel to `/api/v1`). *(Caught by the runtime smoke test.)*
- Invariant #9 respected — only aggregated data is exposed; no raw influence events. Live MCP integration test added (skips without `TEST_API_KEY`, like the v1 suite).

**Note:** local Next dev (Turbopack) does not load the root `.env.local`, so Clerk runs keyless and a newly-added route may 404 until a production build; the route is correct in `next build` (what Vercel runs). Agent keys must be minted with an owning entity for write tools.

---

## 2026-05-05 — LLM Hardening (§1) + Data Flywheel (§2)

Two workstreams off the back of the post-audit roadmap. All packages typecheck
clean (8/8); ingestion deterministic tests 16, scoring 84, shared 16, api 5;
the live HF extractor suite passes 29/29 when the model is responsive.

### §1 — LLM extraction robustness ([extractor.ts](../packages/ingestion/src/extractor.ts))
- **JSON mode** (`response_format: json_object`) with graceful fallback to `stripJsonFences` for models that reject the param — guarantees parseable output.
- **Timeout 120s + maxRetries 2** at client and per-call level (SDK default was 10 min); **`max_tokens: 1024`** bounds generation latency.
- **`mentionsMag7()` pre-filter** skips the LLM call entirely for off-topic text (major volume/cost cut). Deterministic unit tests for the filter + fence stripping.
- Fixed fake `DEFAULT_MODEL` → `Qwen/Qwen3-235B-A22B`; **extraction idempotency** so worker retries don't duplicate append-only claims.

### §2 — Data-flywheel scrape + historical backfill
- **`resolveOrCreateGuide`** ([resolver.ts](../packages/ingestion/src/sources/resolver.ts)): the missing source-handle → Guide-entity resolver (keyed on sourceUrl, then slug; ingested Guides have `clerkUserId` null, `isVerified` false).
- **`RssSourceAdapter`** ([rss.ts](../packages/ingestion/src/sources/rss.ts)): first real `SourceAdapter` (fetch-based, Vercel-safe), runs the Mag-7 pre-filter before emitting captures. `ingest.ts` `getSourceAdapters()` now builds adapters from allowlisted Guides with a `sourceUrl`, falling back to the demo adapter.
- **`computeMarkoutForClaim`** ([markoutClaim.ts](../apps/worker/functions/markoutClaim.ts)): extracted the per-claim outcome math from `markout.ts` (incl. the short-sign P&L convention) for reuse; `markout.ts` now calls it.
- **`processExtraction` backfill support**: optional `{ createdAt, entryPriceResolver }` — inserts claims with their TRUE historical date (insert-only, no UPDATE → append-only preserved) and the EOD entry price as of that date.
- **`backfillFunction`** ([backfill.ts](../apps/worker/functions/backfill.ts)): event-triggered (`backfill/requested`) worker — resolve → insert historical events (hash-deduped) → extract with historical createdAt + EOD price → mature claims against historical prices (outcomes deduped on claimId+horizon, no notifications) → trigger scoring. Registered in the worker; operator trigger via `pnpm --filter @deepmint/worker backfill <archive.json>`.

**Prod blockers for §2 (flagged, not code):** `INNGEST_API_KEY` is still unset (DEVLOG risk #8) — new Inngest functions run in local dev but won't execute in prod until Inngest Cloud signing keys + the deployed `/api/inngest` endpoint are registered. Real browser scraping (Playwright) cannot run on Vercel serverless — RSS-over-fetch is fine; richer scraping must run on dedicated infra. `POLYGON_API_KEY` is required for meaningful backfill (it is set).

---

## 2026-05-05 — Logic-Error Audit

Multi-agent audit (find → adversarial-verify) of the scoring, ingestion, worker,
API-router, and shared layers. 33 candidate findings → 25 confirmed logic errors
fixed; 3 low-severity items deferred as calibration/design decisions. All
packages typecheck clean; scoring suite expanded 79→84 (new regression tests);
shared (16) and api (5) pass; ingestion's live-LLM multi-claim tests are flaky
(HuggingFace latency) but the parsing fix is now covered by a deterministic unit
test.

### High severity
- **Anti-gaming leverage bypass** (`packages/scoring/src/anti-gaming.ts`): removed the `declaredMaxLeverage > 0` guard that let a trader who declared zero leverage but used margin escape the undisclosed-leverage penalty.
- **Short-direction P&L sign** (`apps/worker/functions/markout.ts`): `returnBps` now stores position P&L (negated for shorts), so a profitable short is a positive return. Fixes wrong-signed `avg_return_bps`, Sharpe/Calmar/CVaR (consumed in `score.ts`), notification copy, and `ClaimCard` colouring for all short claims.
- **Markdown fence parsing** (`packages/ingestion/src/extractor.ts`): extracted `stripJsonFences()` — trims first and accepts bare ```` ``` ```` fences + trailing newlines, fixing silent total loss of extracted claims on common LLM output.
- **Leaderboard type filter after LIMIT** (`leaderboard.ts` `top`/`bestInCurrentConditions`/`byTicker` + `api/v1/leaderboard/route.ts`): entityType pushed into SQL `WHERE` before `LIMIT`; `byTicker` now pins to the latest as-of-date + `all` horizon.
- **Merkle audit window** (`apps/worker/functions/audit.ts`): audits the completed prior UTC day, not the in-progress day — no more permanently-dropped 22:00–24:00 UTC claims.
- **Broker duplicate trades** (`broker-sync.ts` + `broker.ts` `syncTrades`): natural-key existence check before insert + narrower sync window, so re-syncs no longer duplicate verified `player_trades`.

### Medium severity
- **EIV** (`eiv.ts`): fallback now uses overall `totalClaims` as the sample size (the 0.4× shrinkage path was dead); removed `Math.abs(avgReturn)` so a net-negative return pulls EIV to 0 instead of rewarding it.
- **Polygon regime dates** (`polygon.ts`): sector-ETF and S&P 30d returns snap to completed trading days (`tradingDayOnOrBefore`), fixing weekend/holiday/intraday null legs that silently reverted to defaults.
- **Rank-change diff** (`score.ts`): compares against the most recent prior scoring date, not a literal 24h ago (which was usually absent on Mondays/holidays).
- **Signal-sim short cash** (`signal-simulate.ts`): open shorts now reserve notional instead of inflating buying power.
- **Influence lag** (`influence-track.ts`): player-branch lag uses the claim's stored `createdAt`, not wall-clock `now()`.
- **Instruments pagination** (`instruments.ts`): composite `(bucketRank, id)` keyset cursor aligned with the ORDER BY.
- **Regime history** (`regime.ts`): orders by frequency so the dedup keeps the most-common regime per date.
- **SnapTrade quantity** (`snaptrade.ts`): `Math.abs` on signed `units` — sells no longer stored with negative quantity.
- **Influence reads** (`influence.ts`): `myInfluencers` returns the latest (not peak) score per guide; `topInfluencers` resolves instrument UUIDs to tickers.
- **Follower counter** (`social.ts`): invalidate the Redis key on follow/unfollow instead of blindly incr/decr-ing a possibly-unseeded key.
- **Paper P&L** (`paper.ts`): fetch each open position's price once so unrealized P&L and equity stay consistent.
- **Extractor validation** (`extractor.ts`): `target_price` must be finite > 0; `confidence`/`extraction_confidence` clamped to scale.

### Low severity
- **Consensus tie** (`consensus.ts`): an exact bullish/bearish tie now resolves to neutral instead of defaulting to bullish.

### Deferred (calibration / design — not clear logic errors)
- Consensus `convictionStrength` 3-way Herfindahl reports a 50/50 directional split as ~0.31 conviction (matches build_spec + seed; changing it is a product decision).
- `detectRegime` `rotation` threshold (0.15) vs decimal sector-dispersion scale (~0.01–0.04) — `rotation` rarely fires from live data; recalibration needs market data and would break existing threshold tests.
- `influence-aggregate` 30-day window is non-deterministic only at the sub-second boundary on same-day re-runs (UTC-clean; negligible).

---

## 2026-04-14 — Sprint 7 Complete

### Status
- **Sprint 1–6**: Complete
- **Sprint 7**: Complete (Hardening + Mobile PWA)

### What was built
Sprint 7 addresses all known follow-ups from Sprint 6 DEVLOG and adds mobile PWA support. Two parts: hardening/follow-ups (7.1–7.5) and mobile PWA (7.6–7.8).

#### 7.1 generateKey() Unit Test + API Test Infra
- Extracted `generateKey()` from `packages/api/routers/apiKeys.ts` into `packages/api/lib/generateKey.ts` — now importable for testing.
- New vitest config at `packages/api/vitest.config.ts` (same pattern as other packages).
- 5 tests: format validation (`dm_live_<32 hex>`), hash length (64 hex), prefix extraction (first 16 chars), deterministic SHA-256 verification, uniqueness across calls.

#### 7.2 Live Regime Data from Polygon.io
- Added 5 new functions to `packages/shared/src/polygon.ts`:
  - `getIndexSnapshot(ticker)` — fetches current VIX/SPX value via Massive SDK `getIndicesSnapshot` with fallback to `getIndicesOpenClose`
  - `getIndexClose(ticker, date)` — historical index close
  - `getSectorETFReturns30d()` — computes 30-day returns for 11 sector ETFs (XLF, XLK, XLE, XLV, XLI, XLC, XLY, XLP, XLU, XLRE, XLB)
  - `getRegimeIndicators()` — convenience wrapper combining all above; Redis cached (1hr TTL)
  - `stddev()` — standard deviation helper for sector dispersion
- Updated `apps/worker/functions/score.ts` (lines 30-36) — replaced hardcoded `detectRegime({vixLevel: 18, ...})` with `getRegimeIndicators()` + try/catch fallback.
- Updated `packages/api/routers/regime.ts` — `current` procedure now returns live indicator values.
- Dev fallback values preserved for when `POLYGON_API_KEY` is unset.
- **Risk note**: Polygon starter plan may not support index tickers (`I:VIX`, `I:SPX`). The error handling gracefully falls back to defaults.

#### 7.3 Notification Triggers
- **Outcome matured**: Added to `apps/worker/functions/markout.ts`. After each outcome insert, calls `createNotification()` with type `"outcome_matured"`, including return bps, direction correctness, and ticker. Uses non-blocking `.catch()` to avoid failing the markout on notification errors. Added `entityId` to `pendingClaims` select.
- **Rank change**: Added to `apps/worker/functions/score.ts`. After the main scoring loop, compares today's vs yesterday's `eiv_overall` ranks. Entities whose rank changes by 3+ positions get notified. Skips when no previous-day data exists (first scoring run). Also non-blocking.
- Both triggers use the existing `createNotification` utility from `packages/db/queries/createNotification.ts`, which already respects `notificationPreferences` (the `outcomeMature` and `rankChange` preference columns were added in Sprint 5).

#### 7.4 B2B REST API Integration Tests
- New vitest config at `apps/web/vitest.config.ts` with `__tests__/**/*.test.ts` include pattern.
- 3 test files, 15 tests total:
  - `entities-scores.test.ts`: 200 happy path, 401 (no token), 401 (invalid token), 404 (unknown slug), rate limit headers
  - `instruments-consensus.test.ts`: 200 (AAPL), 401, 404 (unknown ticker), case insensitivity, rate limit headers
  - `leaderboard.test.ts`: 200 with metric, 401, 400 (missing metric), optional params, rate limit headers
- All tests gated with `describe.skipIf(!API_KEY)` — gracefully skip when `TEST_API_KEY` env var is absent.
- Requires a running dev server at `TEST_BASE_URL` (default `http://localhost:3000`).

#### 7.5 API Documentation Page
- New page at `apps/web/app/(app)/docs/api/page.tsx` — Client Component rendering OpenAPI 3.1 spec via `swagger-ui-react` (dynamically imported with `next/dynamic`, SSR disabled).
- Dark theme CSS overrides in `apps/web/app/globals.css` scoped to `.swagger-wrapper` — backgrounds, text, inputs, buttons, scheme container all themed to match Deepmint's dark palette.
- Added type declarations at `apps/web/types/swagger-ui-react.d.ts` (swagger-ui-react ships no types).
- "API Docs" nav link added to sidebar (lucide `FileText` icon).

#### 7.6 Mobile Navigation Overhaul
- New `apps/web/components/layout/MobileNav.tsx` — Sheet (shadcn/ui) sliding from the left, containing all 9 nav items + admin section. Each link closes the sheet on click.
- `Topbar.tsx` — added hamburger `Menu` icon button (visible `md:hidden`), manages sheet open/close state. Now accepts `isAdmin` prop.
- `apps/web/app/(app)/layout.tsx` — passes `isAdmin` to `<Topbar isAdmin={isAdmin} />`.
- Bottom nav in `Sidebar.tsx` reduced from 5 to 4 items (removed Paper Portfolio from bottom nav — accessible via hamburger).

#### 7.7 Responsive Audit
- **Dashboard**: Sidebar content (watchlist, trending influencers) now uses `order-first lg:order-none` — visible at top of page on mobile, right column on desktop.
- **Leaderboard**: Metric filter buttons and regime filter buttons wrapped in `overflow-x-auto` containers with `whitespace-nowrap`. Uses negative margin bleed (`-mx-4 px-4`) for edge-to-edge scrolling on mobile.
- Other pages (ticker, profiles, paper portfolio, settings) already had adequate responsive patterns (flex-col/row transitions, max-width constraints, overflow-x-auto tables).

#### 7.8 PWA Manifest + Service Worker
- `apps/web/public/manifest.json` — standalone display, dark theme (#080C14), 192px + 512px icons (maskable).
- PWA icons generated from `apple-touch-icon.png` via macOS `sips`.
- Root layout metadata updated with `manifest`, `themeColor`, and `appleWebApp` fields.
- `@serwist/next` integration:
  - Service worker source at `apps/web/app/sw.ts` (excluded from main tsconfig, compiled separately by serwist).
  - `next.config.ts` wrapped with `withSerwist()`.
  - Disabled in development (`process.env.NODE_ENV === "development"`).
  - Uses serwist's `defaultCache` runtime caching strategies.
  - Offline fallback page at `/offline` — shows "You're offline" with retry button.

### Tests & verification
- `pnpm check` — **8/8 packages pass** (0 errors)
- `pnpm test` — **118 passed, 15 skipped** (API integration tests skip without `TEST_API_KEY`)
  - `@deepmint/scoring`: 79
  - `@deepmint/shared`: 16
  - `@deepmint/ingestion`: 18 (6 live LLM extraction tests, 7.8–23.7s each)
  - `@deepmint/api`: 5 (generateKey tests)
  - `@deepmint/web`: 15 skipped (require `TEST_API_KEY` + running server)

### New files created
```
packages/api/lib/generateKey.ts           — extracted key generation function
packages/api/vitest.config.ts             — vitest config for api package
packages/api/__tests__/generateKey.test.ts — 5 generateKey unit tests

apps/web/vitest.config.ts                 — vitest config for web package
apps/web/__tests__/api-v1/helpers.ts      — shared test helpers (fetchApi, authHeaders)
apps/web/__tests__/api-v1/entities-scores.test.ts
apps/web/__tests__/api-v1/instruments-consensus.test.ts
apps/web/__tests__/api-v1/leaderboard.test.ts

apps/web/app/(app)/docs/api/page.tsx      — Swagger UI API docs page
apps/web/types/swagger-ui-react.d.ts      — type declarations for swagger-ui-react

apps/web/components/layout/MobileNav.tsx  — mobile nav sheet component
apps/web/app/(app)/offline/page.tsx       — offline fallback page

apps/web/public/manifest.json             — PWA manifest
apps/web/public/icon-192.png              — PWA icon 192x192
apps/web/public/icon-512.png              — PWA icon 512x512
apps/web/app/sw.ts                        — service worker source
```

### Files modified
```
packages/api/routers/apiKeys.ts           — imports generateKey from lib
packages/api/package.json                 — added vitest + test script
packages/shared/src/polygon.ts            — 5 new index/regime functions
packages/api/routers/regime.ts            — live regime indicators
apps/worker/functions/score.ts            — live regime + rank change notifications
apps/worker/functions/markout.ts          — outcome matured notifications
apps/web/package.json                     — added vitest, swagger-ui-react, serwist
apps/web/app/globals.css                  — Swagger UI dark theme overrides
apps/web/app/layout.tsx                   — PWA manifest + apple web app metadata
apps/web/app/(app)/layout.tsx             — pass isAdmin to Topbar
apps/web/components/layout/Sidebar.tsx    — API Docs nav item, bottom nav reduced to 4
apps/web/components/layout/Topbar.tsx     — hamburger menu, accepts isAdmin prop
apps/web/app/(app)/dashboard/page.tsx     — sidebar order-first on mobile
apps/web/app/(app)/leaderboard/page.tsx   — scrollable filter buttons
apps/web/next.config.ts                   — serwist wrapper
apps/web/tsconfig.json                    — exclude sw.ts from main check
docs/CHANGELOG.md                         — Sprint 7 entry
docs/DEVLOG.md                            — this entry
```

### Known follow-ups
- To run B2B API integration tests live: create a test API key, set `TEST_API_KEY` in `.env.local`, start dev server, run `pnpm --filter @deepmint/web test`.
- Swagger UI has React 19 peer dep warnings (react-inspector, react-copy-to-clipboard, react-debounce-input). Functional, but may need updates when those libraries release React 19 support.
- Service worker offline caching will be most effective after a production build (`pnpm build`). In development, serwist is disabled to avoid interfering with HMR.
- Sector ETF 30-day returns call `getEODPrice` sequentially per ETF with rate limiting (12.5s between requests). For 11 ETFs, worst case is ~2.5 minutes. Redis cache (1hr TTL) mitigates this — only the first call in each hour window pays the cost.

---

## 2026-04-09 — Sprint 6 Complete

### Status
- **Sprint 1–5**: Complete
- **Sprint 6**: Complete (B2B API, Proof-of-Skin, Instrument Expansion)

### What was built
Sprint 6 closes out the "Post-Launch Prompts" with the three remaining features — the B2B monetization layer, the broker-verified trust signal, and instrument universe expansion beyond Mag 7.

#### 6.1 Expand Beyond Mag 7
- New `ticker_requests` table lets authenticated users submit tickers they want tracked; admins approve/reject from `/admin/instruments` User Requests tab.
- `packages/db/seed/sp500-top50.ts` provides ~50 curated tickers (JPM, V, LLY, UNH, AVGO, XOM …) with sector/industry/marketCapBucket metadata.
- `instruments` router gained admin CRUD + batch seed procedures. `adminBatchCreate` is idempotent — it skips tickers already in the table and emits `instruments/batch-added` with only the newly-created ids.
- `backfill-prices` Inngest worker listens for that event and validates each ticker against Polygon.io (365-day daily bars). Instruments Polygon can't serve are immediately deactivated, so the consensus worker (which only queries `isActive = true`) never starts quoting stale-data tickers.
- `adminProcedure` now performs a real admin check against Clerk `privateMetadata.role === "admin"` — previously a placeholder. (Originally shipped against `publicMetadata`; moved to `privateMetadata` the same day — see "Post-sprint hardening" below.)
- Sidebar renders a dedicated admin section (conditionally) with links to Review, Instruments, and API Keys.

#### 6.2 Proof-of-Skin (SnapTrade broker verification)
- **Read-only by design.** The SnapTrade wrapper in `packages/api/lib/snaptrade.ts` only exposes `registerUser`, `getLoginLink`, `listAccounts`, `getAccountActivities`, `deleteUser`. No trade-placement method exists, so the "no auto-execution" invariant is enforced at the import surface.
- SnapTrade `userId`/`userSecret` credentials are stored in `brokerLinks.metadata` (jsonb) rather than dedicated columns — avoids another migration and keeps the schema generic across broker providers.
- `broker` router has five procedures. `disconnect` does not delete `playerTrades` — historical verified trades remain in the record forever, matching the append-only spirit of the platform even though `playerTrades` is not strictly append-only.
- `broker-sync` daily cron fetches activities since `lastSyncAt`, maps BUY/SELL actions to `playerTrades` with `isVerified=true`, stores entry price in integer cents, and staggers calls with `step.sleep("rate-limit", "1s")` to respect SnapTrade throttles.
- `BrokerVerification` component handles the OAuth round-trip by reading `snaptrade_success=true` from the URL after the user returns from the broker login page.
- The 1.5x consensus multiplier for verified Players required no code changes — `consensus-signal.ts` was already gated on `brokerLinkStatus === "verified"`, so flipping an entity's status immediately changes its weight on the next signal rebuild.
- Graceful degradation: if `SNAPTRADE_CLIENT_ID` / `SNAPTRADE_CONSUMER_KEY` are missing, `getSnapTradeClient()` returns `null`, the UI shows "not configured", and `broker-sync` exits with `{ skipped: 0, reason: "snaptrade-not-configured" }` instead of crashing.

#### 6.3 B2B Scoring REST API
- Brand-new `/api/v1/` surface using Next.js App Router route handlers — deliberately separate from the tRPC internal API. External clients speak plain REST with JSON envelopes; internal clients stay on tRPC.
- Keys use a `dm_live_<32 hex>` format. Only the SHA-256 hash plus a 16-char prefix are persisted; the plaintext is returned exactly once at creation time and must be stored by the caller. Admin list/revoke operations never touch plaintext.
- Rate limiting is per API key via Upstash sliding window (default 60 req/min, configurable per key). Responses include `X-RateLimit-Limit`, `-Remaining`, `-Reset` headers; 429s include the same headers so clients can back off cleanly.
- All responses follow a `{ data, meta: { requestId, timestamp } }` / `{ error: { code, message }, meta }` envelope. CORS is open on `/api/v1/*` since B2B consumers will hit this from browser-side dashboards.
- Three endpoints ship in 6.3: entity scores, instrument consensus, and leaderboard. `openapi.json` serves a full OpenAPI 3.1 document so Swagger / Redoc / client generators work without extra setup.
- Admin UI `/admin/api-keys` lets admins create (with scope + rate-limit selection), list, and revoke keys. On create, the plaintext is shown once in an amber warning banner with copy-to-clipboard; the prefix is used as the list identifier afterwards.

### Architectural notes
- The worker package now depends on `@deepmint/api` solely to import `@deepmint/api/lib/snaptrade`. This is a one-way dependency — `@deepmint/api` does not import from worker — so no circularity.
- `packages/api/package.json` uses a subpath export (`./lib/snaptrade`) so the worker pulls only the SDK wrapper without dragging in tRPC router code.
- All Sprint 6 schema changes landed in a single migration (`0005_colorful_nemesis.sql`) by editing the schema files first and then running `drizzle-kit generate` once.
- No changes to the existing consensus/scoring workers were required. Both already respected `isActive` filtering and `brokerLinkStatus === "verified"` weighting, so they picked up the new instruments and verified players automatically.

### Tests & verification
- `pnpm check` (turbo typecheck across all 9 packages) — ✅ green across the board after fixing:
  - Inngest v4 API change: triggers go inside the config block as `triggers: [...]`, not as a second positional arg.
  - `FAILED_PRECONDITION` → `PRECONDITION_FAILED` (correct tRPC error code).
  - Added `@deepmint/api` to worker deps and `@upstash/ratelimit` + `@upstash/redis` to web.
- `pnpm test` — **113/113 passing** after switching the LLM extraction model to `google/gemma-4-31B-it:fastest` and bumping extractor test timeouts to 180s.
  - `@deepmint/shared`: 16 ✅
  - `@deepmint/scoring`: 79 ✅
  - `@deepmint/ingestion`: 18 ✅ (6 live-LLM extractor tests between 7.8–25.8s each)
- Live end-to-end verification of the B2B API via `curl`:
  - `GET /api/v1/openapi.json` (public) → 200 + spec
  - No/invalid/malformed auth → 401 with proper JSON error envelopes and codes
  - Valid key → 200 on leaderboard, consensus (AAPL bullish, conviction 0.3478), 404 on unknown entity slug
  - `X-RateLimit-Limit` / `-Remaining` / `-Reset` headers present on all responses
- Bugs caught during live verification and fixed before shipping:
  1. Clerk middleware was gating `/api/v1/*` with session auth — added `/api/v1(.*)` to `isPublicRoute`.
  2. Consensus endpoint was leaking `instrument.id` (internal UUID) — added explicit `publicInstrument` projection.
  3. Migration `0005_colorful_nemesis.sql` wasn't applied to dev DB — ran `drizzle-kit migrate` cleanly.
- Unit test coverage for SnapTrade OAuth flow and Upstash rate limit is deferred to follow-up work — requires provisioning `SNAPTRADE_*` and live `UPSTASH_*` env vars.

### LLM model change (post-Sprint 6)
- Switched default extraction model from `Qwen/Qwen3-235B-A22B` to `google/gemma-4-31B-it:fastest` via the HuggingFace router (`https://router.huggingface.co/v1`). The `:fastest` suffix tells the router to dispatch to whichever upstream provider is currently serving the model with the lowest latency, eliminating the cold-start timeouts that were flaking the AAPL extraction test.
- No other code changes — client construction (OpenAI SDK pointed at the HF router), auth (`HF_API_KEY`), and extraction flow are identical. `LLM_MODEL` env var still overrides the default.
- Performance: extractor suite runs in ~102s wall time (was 170s+ with frequent 60s timeouts). Individual calls now 7.8–25.8s vs 18–60s+ on Qwen.

### Post-sprint hardening (same day)

#### Admin role → `privateMetadata` (security)
- Original implementation stored the admin flag in Clerk `publicMetadata.role`, which is readable from any client via `useUser()` and ends up in the JS bundle. Not acceptable for an admin gate.
- Refactored to `privateMetadata.role` (server-only). Two-tier lookup handles both possible Clerk setups:
  1. **Fast path** — read `sessionClaims.metadata.role` (requires the Clerk session token customization `{ "metadata": "{{user.private_metadata}}" }` — configured in Clerk Dashboard → Sessions → Customize session token).
  2. **Fallback** — if the claim is absent, call `clerkClient().users.getUser(userId)` and read `privateMetadata.role` directly from the backend API. Adds one Clerk API call per admin page load but works regardless of session-token config.
- `apps/web/components/layout/Sidebar.tsx` no longer imports `useUser` — it accepts `isAdmin: boolean` as a prop resolved server-side in `apps/web/app/(app)/layout.tsx` (converted to an `async` server component). Result: the string `"admin"` never appears in the client JS bundle.
- Same two-tier check is applied in `apps/web/app/api/trpc/[trpc]/route.ts` so tRPC `adminProcedure` stays consistent with the UI gating.

#### Clerk sign-in UI fixes
- **Google logo rendered as a white box.** The blanket `socialButtonsProviderIcon` element override with `filter: brightness(0) invert(1)` was whitening Google's multicolor G into an empty box inside the white button border. Fix: scoped the filter to `socialButtonsProviderIcon__apple` (Clerk's per-provider modifier key). Apple's monochrome logo still flips to white; Google/Facebook/X pass through unfiltered.
- **"Last used" pill was dark-on-dark.** Clerk's `badge` element key did not target this particular element and the appearance API override had no effect. Clerk's docs don't enumerate the key, and both the preview browser and Chrome-extension bridge were unavailable for DOM inspection. Went with a scoped global CSS rule in `apps/web/app/globals.css` targeting `.cl-rootBox [class*="cl-badge"]` and `[class*="cl-internal"][class*="badge" i]` with `color: var(--color-text-primary) !important`. Minimal, robust, and survives Clerk internal class renames as long as `badge` stays in the class string.

### Known follow-ups
- Add integration tests for the 3 REST endpoints (happy path + 401/403/429/404).
- Add a unit test for `generateKey()` ensuring SHA-256 hash stability and prefix extraction.
- Wire up a lightweight API docs page under `/docs/api` that renders the `openapi.json` spec via a client-side Swagger/Redoc component.
- Seed an initial admin user by setting `privateMetadata.role = "admin"` in Clerk for the development account (Dashboard → Users → select user → Metadata → **Private metadata** tab).

### ⚠️ Sprint 7 prerequisite — SnapTrade credentials
Sprint 6 shipped the Proof-of-Skin broker verification flow against `packages/api/lib/snaptrade.ts`, but no live credentials have been provisioned yet. **Before any Sprint 7 work that touches the broker flow (integration tests, live sync verification, UI polish):**
- Register a SnapTrade client at <https://snaptrade.com> and obtain a `CLIENT_ID` / `CONSUMER_KEY`.
- Set `SNAPTRADE_CLIENT_ID` and `SNAPTRADE_CONSUMER_KEY` in `.env.local` (and in Vercel env for preview / prod).
- Smoke-test: sign in → Settings → "Verify Broker" → complete the OAuth round-trip → confirm `brokerLinks.status` flips to `verified` and a `syncTrades` run inserts at least one `playerTrades` row.
- Update `docs/DEVLOG.md` with any quirks discovered during the live round-trip.
- Until credentials are set, the wrapper will continue to return `null` from `getSnapTradeClient()` and the UI will show "Broker verification is not configured on this deployment." — this is the intended graceful-degradation path, not a bug.

---

## 2026-04-08 — Sprint 5 Complete

### Status
- **Sprint 1**: Complete
- **Sprint 2**: Complete
- **Sprint 3**: Complete
- **Sprint 4**: Complete (including post-sprint branding overhaul)
- **Sprint 5**: Complete

### What was built
Sprint 5 (Post-MVP Features) delivers four major features building on the MVP foundation.

Features completed:
- **5.1 Follow-Signal Simulate** — Users can mirror any Guide/Player's future claims as auto-logged paper trades with side-by-side performance comparison
- **5.2 Regime-Aware Leaderboards** — Current market regime detection (bull/bear/high_vol/low_vol/rotation) with leaderboard filtering and "Best in Current Conditions" featured section
- **5.3 Shadow Order Book** — Influence detection scoring function, real-time + nightly aggregation workers, influence API (aggregated only — raw events private), Guide profile influence tab, dashboard trending widget
- **5.4 Notification System** — In-app notifications (bell icon with polling), new_follower and signal_trade_logged triggers, preference toggles per notification type

### UX Fixes (post-implementation)
- **Auth redirect loop** — Middleware now checks `userId` and redirects authenticated users from `/` → `/dashboard`. Previously, signing in would return to the landing page with no visible change.
- **Sticky landing navbar** — Created `LandingNavbar` component (sticky, backdrop-blur). Logo removed from HeroSection to avoid duplication. Navbar has Sign In + Get Started CTAs.
- **Clickable logos** — Sidebar logo wrapped in `<Link href="/dashboard">`. Topbar shows logo on mobile (where sidebar is hidden).
- **Clerk social buttons invisible** — Apple logo was black-on-dark. Fixed with `filter: brightness(0) invert(1)` on provider icons. Added explicit `backgroundColor`, `border`, and `color` to `socialButtonsBlockButton` elements. Added `headerTitle` and `headerSubtitle` color overrides.

### Key Decisions
- **Signal-simulate reuses paper portfolios** — No parallel trade system. Signal-simulate portfolios are standard `paperPortfolios` rows linked via a `signal_simulate_portfolios` join table. All existing P&L logic from `packages/api/routers/paper.ts` is reused.
- **Regime detection uses placeholder data** — `detectRegime()` from `packages/scoring/src/regime.ts` works with configurable VIX/S&P thresholds. Sprint 5 uses placeholder indicators (VIX=18, S&P return=1%). Live data integration deferred to Sprint 6.
- **Influence privacy enforced at router level** — The `influence` router only queries the aggregated `influence_scores` table. Raw `influence_events` are never exposed. No procedure leaks individual event data. This is a critical invariant (AGENTS.md §10.9).
- **Notifications use polling, not SSE** — `NotificationBell` polls `unreadCount` every 30 seconds via `refetchInterval`. Avoids SSE/WebSocket complexity. Can upgrade to Supabase Realtime in Sprint 6 as a drop-in enhancement.
- **createNotification is a shared utility** — Called directly by workers rather than via event pipeline. Checks `notification_preferences` before inserting. Simple and debuggable.
- **Inngest events emitted from tRPC routers** — `claims/created` (from claims.submit) and `social/followed` (from social.follow) are emitted non-blocking (`.catch(() => {})`) to avoid failing user actions when Inngest is unavailable.

### Tests
- **95 tests passing** (79 scoring + 16 shared)
- 8 new influence detection tests (happy path, wrong instrument, no follow, before guide, lag exceeded, direction match/mismatch, multiple claims, empty arrays)
- Ingestion tests require HF_API_KEY (not counted in CI-safe total)

### Sprint 6+ Available
1. B2B Scoring API (public REST at /api/v1/)
2. Proof-of-Skin (SnapTrade read-only broker verification)
3. Expand Beyond Mag 7 (S&P 500 top 50 → full S&P → Russell 1000)
4. Live regime data (VIX/S&P from Polygon.io replacing placeholders)
5. Supabase Realtime upgrade for notifications
6. Outcome matured + rank change notification triggers

---

## 2026-04-07 — Sprint 4 Complete + Landing Page & Branding Overhaul

### Status
- **Sprint 1**: Complete
- **Sprint 2**: Complete
- **Sprint 3**: Complete
- **Sprint 4**: Complete (including post-sprint branding overhaul)
- **Sprint 5**: Not started

### What was built
Sprint 4 (Social + Polish) delivers social features, paper trading, education, and production readiness. All 8 prompts completed (4.1–4.8). Post-sprint work overhauled the landing page, branding, and design system.

Prompts completed:
- 4.1 Social Router (follow, unfollow, feed, follower counts with Redis)
- 4.2 Watchlist Router (add/remove instruments, sidebar widget)
- 4.3 Ticker Page (full redesign with consensus breakdown, donut chart, top entities, conviction meter)
- 4.4 Paper Portfolio (create portfolios, add/close trades, P&L tracking, equity curve)
- 4.5 Email Digest Worker (Inngest cron, Resend integration, email preferences)
- 4.6 Education Track (5 learning modules with quizzes, localStorage progress)
- 4.7 Landing Page + Polish (hero, how-it-works, social proof, 404/error pages, OG meta tags)
- 4.8 Deployment (CI pipeline, Vercel config, Sentry integration)

Post-sprint:
- **Logo integration** — Transparent-background PNGs generated from source logo via sharp pixel manipulation (luminance + saturation thresholding). Deployed across hero, sidebar, footer, auth pages, 404 page.
- **Landing page rewrite** — Messaging overhauled three times:
  1. Initial: generic "provably good" track record messaging
  2. AI-heavy: overemphasised web scraping and AI agents
  3. Final: balanced — AI-powered ranking + clear Guide/Player dual CTAs
- **New ChoosePath component** — Side-by-side cards for Guide ("I'm an Analyst") and Player ("I'm a Trader") with dedicated sign-up flows
- **Design system palette shift** — Accent from teal `#2DD4BF` → mint-green `#34D399` to match logo; backgrounds deepened to `#080C14`
- **Hero layout** — Left-aligned with compact logo (brand mark style, not centred splash)
- **Favicon suite** — favicon.ico, 16px, 32px, apple-touch-icon
- **SEO metadata** — Updated all OG/Twitter card titles and descriptions

### Key decisions
- **Social feed** uses tRPC infinite query matching ClaimsTimeline data shape for component reuse
- **Watchlist** extends the social router rather than creating a separate router — keeps related social features grouped
- **Ticker page** uses SSR for initial data (consensus, price) + client-side tRPC for top entities
- **Paper portfolio cash** calculated from trade history (not stored) to avoid state sync issues
- **Education modules** are pure client-side with localStorage — no backend needed for MVP
- **Landing page** outside `(app)` layout (no sidebar) for clean public presentation
- **Entity stats** added to entity router for live counters on landing page
- **Logo transparency** — Sharp pixel manipulation (not external tools) to remove logo background; luminance < 65 + saturation range < 25 = transparent, with gradual alpha fade for anti-aliasing
- **Accent colour shift** — Teal → mint-green was a deliberate move to match the logo's green glow centre, making the entire palette feel cohesive
- **Left-aligned hero** — Moved away from centred logo layout (felt dated) to modern left-aligned brand mark + headline

### New files created
```
packages/api/routers/social.ts       — 11 endpoints (follow + watchlist + email prefs)
packages/api/routers/ticker.ts       — overview endpoint
packages/api/routers/paper.ts        — 6 endpoints (portfolio + trades)
packages/db/schema/emailPreferences.ts — email digest settings

apps/worker/functions/digest.ts       — daily email digest

apps/web/components/FollowButton.tsx
apps/web/components/WatchButton.tsx
apps/web/components/dashboard/SocialFeed.tsx
apps/web/components/dashboard/WatchlistSidebar.tsx
apps/web/components/ticker/ConsensusBreakdown.tsx
apps/web/components/ticker/TopEntitiesPanel.tsx
apps/web/components/paper/PortfolioList.tsx
apps/web/components/paper/PortfolioDetail.tsx
apps/web/components/paper/NewTradeForm.tsx
apps/web/components/paper/EquityCurve.tsx
apps/web/components/learn/ModuleCard.tsx
apps/web/components/learn/ModuleContent.tsx
apps/web/components/landing/HeroSection.tsx
apps/web/components/landing/HowItWorks.tsx
apps/web/components/landing/SocialProof.tsx
apps/web/components/landing/Footer.tsx
apps/web/components/landing/ChoosePath.tsx  — NEW (post-sprint)
apps/web/lib/learnModules.ts
apps/web/hooks/useLearnProgress.ts
apps/web/app/(app)/learn/[moduleId]/page.tsx
apps/web/app/(app)/ticker/[symbol]/TickerClientSection.tsx
apps/web/app/not-found.tsx
apps/web/app/error.tsx
apps/web/app/global-error.tsx
apps/web/sentry.client.config.ts
apps/web/sentry.server.config.ts
apps/web/sentry.edge.config.ts
.github/workflows/ci.yml
vercel.json
```

### Assets created
```
apps/web/public/logo-hero.png         — 400w transparent PNG (~47KB)
apps/web/public/logo-sidebar.png      — 280w transparent PNG (~25KB)
apps/web/public/favicon.ico           — 32x32
apps/web/public/favicon-16.png        — 16x16
apps/web/public/favicon-32.png        — 32x32
apps/web/public/apple-touch-icon.png  — 180x180
```

### Test results
```
pnpm --filter @deepmint/scoring test  — 71 passed
pnpm --filter @deepmint/shared test   — 16 passed
Total: 87 passing (scoring + shared)
```

### Env vars needed for Sprint 4
| Variable | Status | Notes |
|----------|--------|-------|
| `RESEND_API_KEY` | Not set | Needed for email digest worker |
| `NEXT_PUBLIC_SENTRY_DSN` | Not set | Needed for Sentry error tracking |
| `SENTRY_AUTH_TOKEN` | Not set | Needed for Sentry source maps |

### Schema changes
- Migration 0002: `email_preferences` table

### Design system changes (globals.css)
| Token | Before | After |
|-------|--------|-------|
| `--color-bg-primary` | `#0A0F1A` | `#080C14` |
| `--color-bg-secondary` | `#111827` | `#0D1219` |
| `--color-bg-tertiary` | `#1A2332` | `#151C28` |
| `--color-accent` | `#2DD4BF` | `#34D399` |
| `--color-accent-hover` | `#14B8A6` | `#2BBF88` |
| `--color-border` | `#1E293B` | `#1A2233` |

### What's next
Sprint 5+ features available (prompts.md):
1. **Follow-Signal Simulate** — Mirror Guide/Player signals as paper trades
2. **Regime-Aware Leaderboards** — Filter by market regime (bull/bear/high_vol)
3. **B2B Scoring API** — REST API at `/api/v1/` with API key auth
4. **Notification System** — In-app notifications via SSE, bell icon with unread count
5. **Shadow Order Book** — Influence graph tracking who moves retail liquidity
6. **Proof-of-Skin** — SnapTrade read-only broker verification
7. **Expand Beyond Mag 7** — S&P 500 top 50 → full S&P → Russell 1000

---

## 2026-04-04 — Sprint 3 Complete

### Status
- **Sprint 1**: Complete
- **Sprint 2**: Complete
- **Sprint 3**: Complete
- **Sprint 4**: Not started

### What was built
Sprint 3 (Scoring Engine) delivers the full scoring pipeline: market data integration, markout computation, entity scoring, leaderboards, consensus signals, and regime-aware EIV. All scoring formulas implemented as pure functions with comprehensive tests.

Prompts completed: 3.1 (Market Data), 3.2 (Markout Worker), 3.3 (Scoring Functions + Worker), 3.4 (Leaderboard), 3.5 (Leaderboard UI), 3.6 (Profile Tabs), 3.7 (Consensus Signals), 3.8 (Continuous Brier), 3.9 (Regime-Aware EIV).

### Key decisions
- **Massive.com SDK** — Polygon.io rebranded to Massive.com in Oct 2025. Using `@massive.com/client-js` v10.5.0. API endpoints at `api.massive.com` (old `api.polygon.io` still works). Env var stays `POLYGON_API_KEY`.
- **Rate limiting** — Simple delay queue (12.5s between requests) for Massive starter plan (5 req/min).
- **Regime detection simplified** — Using placeholder VIX/S&P values until live macro data integration. Regime detection is functional with real inputs.
- **Score upsert strategy** — Delete old + insert new for entity+date combination (not true upsert, simpler and avoids complex unique constraints).
- **vitest env loading** — Added `vitest.config.ts` to all test packages to load `.env.local` from monorepo root. Previously, live API tests (LLM extraction) were silently skipped because env vars weren't available.

### Test results
```
pnpm check  — 8/8 packages, 0 errors
pnpm build  — clean (web + worker, 7 functions registered)
pnpm test   — 105 passed (71 scoring + 16 shared + 18 ingestion)
  - 71 scoring tests (player, guide, anti-gaming, consensus, regime, EIV)
  - 6 live LLM extraction tests against HuggingFace Inference
  - 11 Merkle tree tests
  - 6 content hasher tests
  - 6 demo source adapter tests
  - 5 Polygon price fallback tests
```

### Env vars required for Sprint 3
| Variable | Status | Notes |
|----------|--------|-------|
| `POLYGON_API_KEY` | Set | Massive.com (formerly Polygon.io) — added 2026-04-04 |
| `UPSTASH_REDIS_REST_URL` | Not set | Optional — cache bypassed gracefully |
| `UPSTASH_REDIS_REST_TOKEN` | Not set | Optional |

### Schema changes
- Added `brier_slices` JSONB column to `outcomes` table via Drizzle migration (`0001_supreme_eternity.sql`)

### What's next
Sprint 4: Notifications + Error Tracking — Resend email, Sentry integration, and polish.

---

## 2026-04-03 — Post-Sprint 2: Env Var Remediation + Clerk Webhooks

### What was done
- Audited all env vars in `.env.local` — identified 13 empty keys, triaged by priority
- Installed **ngrok** via Homebrew for local webhook tunnelling
- Started ngrok tunnel: `https://uncourteously-augmentable-hyman.ngrok-free.dev` → `localhost:3000`
- Configured **Clerk webhook** endpoint at `/api/webhooks/clerk` with signing secret
- Set `CLERK_WEBHOOK_SECRET` in `.env.local` — entity auto-creation on sign-up now works
- Verified tunnel end-to-end: ngrok → Next.js dev server → webhook route returns correctly

### Dev environment setup note
ngrok free-tier URLs are ephemeral — they change on restart. After restarting ngrok:
1. Run `ngrok http 3000`
2. Copy the new `https://...ngrok-free.dev` URL
3. Update the webhook endpoint URL in Clerk Dashboard → Webhooks

### Created documentation
- `docs/CHANGELOG.md` — structured changelog (Keep a Changelog format)
- `docs/DEVLOG.md` — development log with status, decisions, env var tracking, issue log

---

## 2026-04-02 — Sprint 2 Complete

### Status
- **Sprint 1**: Complete
- **Sprint 2**: Complete
- **Sprint 3**: Not started
- **Sprint 4**: Not started

### What was built
Sprint 2 (Claims Ledger + Ingestion Pipeline) delivers the core product loop: users can submit immutable predictions, view them on timelines, and an ingestion pipeline captures external analyst content for LLM-powered extraction.

Prompts completed: 2.1 (Claims Router), 2.2 (Submission UI), 2.3 (Timeline), 2.4 (Hashing + Snapshots), 2.5 (LLM Extraction), 2.6 (Ingestion Worker), 2.7 (Merkle Audit).

### Key decisions
- **HuggingFace Inference over Anthropic Claude** — LLM extraction uses open models (Qwen/Qwen3-235B-A22B) through HuggingFace's OpenAI-compatible router. Model is configurable via `LLM_MODEL` env var.
- **Rate limiting graceful degradation** — When `UPSTASH_REDIS_REST_URL` is not set, claim submission skips rate limiting instead of crashing. Allows local dev without Upstash.
- **Drizzle operator re-exports** — Added `eq`, `desc`, `and`, etc. re-exports from `@deepmint/db` to avoid duplicate `drizzle-orm` instance issues in the pnpm workspace. All packages should import operators from `@deepmint/db`, not directly from `drizzle-orm`.
- **Inngest v4 API** — Worker functions use the 2-argument `createFunction` pattern with triggers in the options object (not the v3 3-argument pattern).

### Test results
```
pnpm check  — 8/8 packages, 0 errors
pnpm build  — clean (web + worker)
pnpm test   — 34 passed (16 shared + 18 ingestion)
  - 5 live LLM extraction tests against HuggingFace Inference
  - 11 Merkle tree tests
  - 6 content hasher tests
  - 6 demo source adapter tests
  - 5 Polygon price fallback tests
  - 1 missing API key error test
```

### Bugs fixed
1. `drizzle-orm` duplicate instances — 7 files consolidated to import from `@deepmint/db`
2. Inngest v4 API mismatch — 3 worker functions rewritten
3. Inngest Date serialization — `step.run()` deserializes Dates as strings
4. Worker tsconfig — rootDir and declaration emit issues
5. R2 env var naming — code vs .env.local mismatch
6. SubmitClaimForm tag types — `string[]` → `RationaleTag[]`

### Env vars required for Sprint 2
| Variable | Status | Notes |
|----------|--------|-------|
| `DATABASE_URL` | Set | Local Docker Postgres |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Set | Clerk dashboard |
| `CLERK_SECRET_KEY` | Set | Clerk dashboard |
| `CLERK_WEBHOOK_SECRET` | Set | Configured 2026-04-03 via ngrok + Clerk Dashboard |
| `HF_API_KEY` | Set | HuggingFace token with Inference API |
| `LLM_MODEL` | Set | Defaults to `Qwen/Qwen3-235B-A22B` |
| `UPSTASH_REDIS_REST_URL` | Not set | Optional — rate limiting degrades gracefully |
| `UPSTASH_REDIS_REST_TOKEN` | Not set | Optional |
| `POLYGON_API_KEY` | Not set | Dev fallback prices used |
| `CLOUDFLARE_R2_*` | Not set | Snapshot storage not needed for core flow |

### Open issues

| # | Issue | Priority | Notes |
|---|-------|----------|-------|
| 1 | ~~`CLERK_WEBHOOK_SECRET` not configured~~ | ~~High~~ | **Resolved 2026-04-03.** Configured via ngrok tunnel + Clerk Dashboard webhook endpoint. |
| 2 | `UPSTASH_REDIS_REST_URL` not configured | **High** | Rate limiting on claim submission is disabled. Works in dev (graceful degradation) but must be set before production. Free tier at https://console.upstash.com. |
| 3 | `UPSTASH_REDIS_REST_TOKEN` not configured | **High** | Same as above — paired with REST_URL. |
| 4 | `POLYGON_API_KEY` not configured | Medium | Using hardcoded dev fallback prices for Mag 7. Needed for Sprint 3 (live markout scoring). Free tier at https://polygon.io. |
| 5 | `CLOUDFLARE_R2_ACCOUNT_ID` not configured | Medium | Snapshot storage for ingestion pipeline. Not blocking core claim flow. |
| 6 | `CLOUDFLARE_R2_ACCESS_KEY_ID` not configured | Medium | Same as above. |
| 7 | `CLOUDFLARE_R2_SECRET_ACCESS_KEY` not configured | Medium | Same as above. |
| 8 | `INNGEST_API_KEY` not configured | Low | Inngest dev server runs locally without a key. Needed for cloud deployment. |
| 9 | `RESEND_API_KEY` not configured | Low | Sprint 4 (email notifications). |
| 10 | `SNAPTRADE_CLIENT_ID` not configured | Low | Sprint 5+ (broker verification). |
| 11 | `SNAPTRADE_CONSUMER_KEY` not configured | Low | Sprint 5+. |
| 12 | `SENTRY_AUTH_TOKEN` not configured | Low | Sprint 4 (error tracking). |
| 13 | `NEXT_PUBLIC_SENTRY_DSN` not configured | Low | Sprint 4. |

### What's next
Sprint 3: Scoring Engine — markout calculations, accuracy scores, leaderboards, consensus signals, and Earned Influence Value (EIV).

**Before Sprint 3**: Issues #1–3 should ideally be resolved. Issue #4 (`POLYGON_API_KEY`) will be needed for live price scoring.

---

## 2026-03-28 — Sprint 1 Complete

### Status
- **Sprint 1**: Complete

### What was built
Monorepo foundation: Drizzle schema (15 tables), tRPC routers (entities, instruments), Clerk auth with webhook-based entity creation, Next.js frontend shell with sidebar/topbar/profiles, database seeding with Mag 7 instruments and demo entities.

### Env vars required for Sprint 1
| Variable | Status | Notes |
|----------|--------|-------|
| `DATABASE_URL` | Set | Local Docker Postgres |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Set | |
| `CLERK_SECRET_KEY` | Set | |
