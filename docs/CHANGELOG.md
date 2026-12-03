# Changelog

All notable changes to Deepmint are recorded here, newest first.
Format follows [Keep a Changelog](https://keepachangelog.com/). Versions are not tagged in git: from 0.8.0 on, each entry names the commits or pull requests it covers (`git log --first-parent origin/main`). Reasoning and verification notes live in [DEVLOG.md](DEVLOG.md).

Entries before 0.8.0 are kept as history. Where one was wrong about the code at the time, it now carries a dated *Correction* note; a wrong count, time or name was fixed in place. [0.10.1] lists every such fix.

---

## [Unreleased]

### Added
- **`getLatestClose` and `getLatestCloses`** in `@deepmint/shared`: the latest close with its session date, memoised for 5 minutes per process, shared by concurrent callers, de-duplicated across tickers and cached in Upstash when configured. Meant for pages and valuations; ledger writers keep the uncached `getCurrentPrice` and `getEODPrice`. No caller uses them yet (`price-lookups-uncached-serial` stays open).
- **Stored daily market regime.** A new `market_regimes` table (migration 0008) holds one snapshot per weekday, written by the new `market-regime-snapshot` job at 17:30 US Eastern (16 Inngest functions in total). Scoring reuses that day's snapshot. Each snapshot records its indicators in basis points and lists any that were unavailable in `defaulted_fields`; a day where all three are unavailable is not stored.
- **Followers hear about new claims.** The "New claim from followed" switch in Settings saved a preference for a notification nothing sent. A new Inngest function, `notify-followers-new-claim` (17 in total), runs on `claims/created` and notifies each follower of the author, respecting that switch. It skips claims that are not active or are more than 2 days old, so later backfilled or approved claims do not flood followers. Checked live through the real handler: a follower was notified of a fresh MSFT claim, a follower with the switch off was not, and a 3-day-old claim notified nobody. Part of `notifications-dead-ends`.
- **Each claim has a page.** `/claims/[id]` shows how a claim was recorded, its source link, publisher and dates, the analyst and rating, the stated horizon, the verified quote, the post's content hash, and the outcome's entry, exit, return and target result. `claims.detail` and `claims.list` carry each claim's source from `events`, but never `raw_text`. A claim that is not active is still visible only to its owner and admins. Claim cards gain a source chip ("via Yahoo Finance", "Guide's feed", "Self-logged") that links to the page. Checked live: an extracted claim shows its 1,024-character post only as its quote, with no `rawText` in the page or its payload; a pending and a rejected claim return 404 signed out; a bad id returns 404. Part of `claim-provenance-not-visible`.
- **Claim notes have a home.** The claim page lists a claim's notes, and its owner can add one there; until now only MCP could write them and nothing showed them. Notes are the correction mechanism for append-only claims, and the form says a note is permanent. Checked in the browser with a local session stub: a note on the stub user's claim appeared at once and the card's count went to 1, and another user's claim shows no form. Closes `claim-notes-no-ui`.
- **`dailyBookReturns`** in `@deepmint/scoring`: a Player's claims as one daily mark-to-market book (D5 option 1). Each claim is held from its entry close to its exit close as markout prices it, marked on its entry price so its daily moves compound to its outcome's return, shorts included. A session's return is the average move of the positions open over it, and a session with none open is cash. A short at twice its entry has lost everything and stays at 0.
- **Profiles can be edited, and follow Clerk.** Settings has a Profile section for the bio and style tags, and your own profile links to it with "Edit profile". The Clerk webhook handles `user.updated`: Clerk owns name and avatar (D8 option 1), so they sync to the entity, and the slug never changes. It creates the entity if `user.created` never arrived, and an avatar URL too long for its column keeps the old avatar instead of failing the delivery. `entity.update` takes only `bio` and `styleTags`. The endpoint must subscribe to `user.updated` in the Clerk dashboard. Narrows `profile-edit-and-clerk-sync` to account deletion.
- **Admins switch Guide feeds on at `/admin/guides`.** The daily ingest reads a Guide's RSS or Atom feed only with `is_allowlisted` and a `source_url`, which until now took a SQL `UPDATE` (D14 option 1). The page lists every Guide with its feed, and `entity.adminGuides` and `entity.adminSetFeed` set the URL and the switch, admins only. A feed needs an http or https URL, and no two entities may share one, because the URL also identifies a Guide to the backfill resolver. Closes `rss-lane-cannot-be-enabled`.
- **The admin key page mints agent keys with an expiry.** It offered only the three read scopes and sent no expiry, so a key for the MCP write tools needed a hand-made tRPC call, and every key it made never expired (D12). It now offers `claims:write`; ticking it asks which agent the key writes as, a new one by name or an existing one, which gives that agent a fresh key. An expiry select offers Never, 30 days, 90 days or 1 year. The list shows the agent each key acts as, its expiry, and Expired once it has passed; a `claims:write` key minted before agents existed reads "No agent (cannot write)". `apiKeys.list` returns each key's agent name and slug. Closes `api-key-ui-scopes`.
- **Claims can be checked against the audit roots.** The nightly Merkle roots were stored and read by nothing, and no proof was ever made (D20 option 1). Each claim page now has an Audit proof: the claim's day, its root and the path from the claim to it. The browser checks it with WebCrypto: the leaf's exact text must name the claim shown, with its direction, horizon and date, hash to the leaf, and fold up the path to the published root. `/audit` lists every root for signed-in users, as the maintainer chose under D2, and claim pages link to it only for them. `claims.auditProof` rebuilds the root from the ledger and gives a proof only against a root that rebuilds exactly; otherwise the page says the claim is awaiting its root, is in none (and why), or that its root cannot be rebuilt. A rebuilt root is kept per server instance, since roots never change. Version 1 roots, built by created date in an order the ledger may not keep for rows stored together, are rebuilt by trying each order of those rows, within a bound. The audit worker and the API share one window and leaf builder, `packages/api/lib/auditWindow.ts`, and `@deepmint/shared` gains `getMerkleProof`, `verifyMerkleProof` and the leaf payload functions. The roots are not anchored outside the database. Closes `claim-provenance-not-visible` and `merkle-audit-gaps`.
- **Deleting an account anonymises it.** Nothing ever set `entities.deleted_at`, a few reads checked it and most did not, and deleting a Clerk account left the profile, claims and rankings in place (D18 option 1). The Clerk webhook now handles `user.deleted`, and admins have a Delete account action on a user's or an agent's profile (`entity.adminDelete`); it leaves Clerk alone, and ingested Guides cannot be deleted that way. Both run `anonymiseEntity` (`@deepmint/db/queries/anonymiseEntity`), one transaction: the name becomes "Deleted user", the slug `deleted-<id>` (suffixed if someone else holds it), bio, avatar, style tags and feed are blanked, the API keys it acts through are revoked (keys an admin minted for agents or partners stay), its broker links are disconnected with their stored credentials wiped and their imported trades deleted, and its own mirrors stop. The SnapTrade user is removed there too when SnapTrade is configured, as Disconnect does; its id stays on the row until that succeeds. Claims, outcomes and scores stay, and the record stays ranked on the leaderboard, ticker pages and the influence board, so a bad record cannot be erased by leaving. The Clerk user id is kept, so a `user.updated` delivered after `user.deleted` puts no name back, even one that read the row just before; a `user.deleted` for a user with no entity yet leaves a deleted placeholder, so a late `user.created` creates nobody. A deleted account's requests and pages act as signed out, its agent cannot write through MCP or be given a new key, and it gets no digest or notification; search leaves it out, nobody can follow or mirror it, and its profile shows that it was deleted. The Clerk endpoint must subscribe to `user.deleted`. Closes `soft-delete-half-implemented` and `profile-edit-and-clerk-sync`.
- **Admins can approve Guides.** Nothing could make anyone a Guide: every account was a Player, and an analyst already ingested as a Guide ended up with two unlinked entities (D16 option 2). A new `guide_applications` table (migration 0014) holds one open application per user. `guides.submitApplication` and `guides.myApplication` let a Player apply, optionally naming the ingested Guide that is them, and see the decision; tRPC reserves the name "apply" on a router, hence the longer names. The review page lists Guide applications, and an admin may leave a note when rejecting one; an admin's own application is left to another admin. An admin approves one in place, which makes the user's own entity a Guide with the claims it has, or links it, when it names an unowned ingested Guide (`packages/api/lib/guideLink.ts`): the user's Clerk id moves to the Guide, so they sign in as it, with Clerk's name and avatar, and their portfolios, mirrors, watchlist, follows, notifications, settings and broker link move with them; a mirror they ran of that Guide stops rather than mirror its own owner. Their claims so far are append-only and stay on their old Player profile, which keeps their name and has no account. The resolver keeps sending ratings by name to a linked Guide, and still never to an account that only shares a firm's name. A Guide that holds firms' Wall Street ratings is a firm's record, so it cannot be named or linked. Deleting the account, from either record, anonymises the linked Guide and the old Player record together and blanks the application's text. A broker link that moves to a Guide stays open as `linked-guide-keeps-broker-link`, latent while SnapTrade is not configured. Users get the form with package 65. Part of `guide-signup-path-missing`.
- **Users can apply to be Guides.** "Sign Up as a Guide" led to a plain sign-up that made a Player, with no way to ask for more (D16). The landing page's Guide card now reads **Apply as a Guide**: it signs the visitor up and lands them on Settings, which has a Become a Guide section. A Player writes who they are and what they publish, where their calls appear, and, if Deepmint already lists them, their Guide profile's address; Settings then shows the application as waiting, or the note an admin left when rejecting it, with a way to apply again. A Guide sees a link to their profile, and an AI agent cannot apply. Closes `guide-signup-path-missing`.
- **The paper equity curve has a history.** The chart plotted only Start and Now, since no history was stored, though Learn promised a way to track performance (D19 option 2). A new `paper-equity-snapshot` job (18 Inngest functions) runs at 07:00 US Eastern, Tuesday to Saturday, and values the session that closed the day before: by then its closes are final, and the evening Polygon jobs are done. It values every paper portfolio at those closes, through `valuePortfolio`, with one `getLatestCloses` over the tickers held open anywhere: at most 7 throttled calls, 75 s measured with all seven. One row per portfolio per session goes into `paper_equity_snapshots` (migration 0015), so a rerun or a holiday run writes nothing new. A close that cannot be fetched makes the run retry, and its last attempt skips only the portfolios holding that ticker rather than value them wrongly; without `POLYGON_API_KEY` nothing is written. `paper.equityHistory` feeds the chart: the start, each day's close, then now. Closes `equity-curve-placeholder`.

### Fixed
- **Production deploys sync Inngest.** The Vercel integration's sync calls the deployment's `*.vercel.app` URL, which Deployment Protection redirects to a Vercel login, so no deploy ever registered its functions: Inngest kept running an old list, and jobs and triggers added since (the 17:30 market regime, the 18:30 consensus run) did not run in production until a sync by hand on 2026-11-25. A new GitHub workflow, `Inngest sync`, sends the sync to `https://www.deepmint.ai/api/inngest` whenever Vercel reports a successful production deployment, and can be run by hand.
- **MCP server answers at `/api/mcp`.** `createMcpHandler` had no `basePath`, so mcp-handler served only `/mcp` and every authenticated request returned 404; no agent tool had ever worked. It now passes `basePath: "/api"`. Closes `mcp-unreachable-basepath`.
- **The leaderboard no longer waits about 3 minutes.** `regime.current`, `leaderboard.bestInCurrentConditions` and MCP `get_current_regime` read the latest stored snapshot instead of making ~25 throttled Polygon calls on every view (measured locally: 177 s before, under 0.5 s after). With no snapshot yet they return nothing rather than a default. Closes `regime-lookup-on-interactive-pages`.
- **No made-up index values.** With a key configured, `getIndexSnapshot` threw no error and returned the dev constants (VIX 18, SPX 5300) when the index endpoints failed, and the current plan has no index data at all (both return 403). It now throws, the regime records VIX as defaulted, and the S&P 500 30-day return is measured on SPY, which the plan covers. The "yesterday" fallback also snaps to a trading day. Closes `index-fallback-fabricates-values`.
- **Claims are scored from the first close after they are made.** Self-logged claims were stored with `getCurrentPrice()`, which is the previous session's close, so a Player could log a call after seeing much of the day's move and be credited with it (a 1-day claim leaked about half its window). Claims without a dated price (self-logged, and live-ingested Guide claims without a rating date) are now stored with no entry price. Markout enters them at the close of the first trading session after `created_at`, records it on the outcome, starts the target-hit window the day after entry, and measures the horizon from the entry date. Claims stored before this change keep their prices (append-only). Closes `self-logged-claim-lookahead`.
- **Holiday exits.** An exit date on a market holiday had no bar, so the claim was retried on the same date for ever. Exits now roll to the next session with a bar. Closes `markout-holiday-exit-never-priced`.
- **A failed entry lookup no longer stops a claim from scoring.** Extraction and backfill store null when the lookup fails, and markout now prices that entry like any other undated claim. Without a Polygon key, markout writes no outcomes rather than scoring against dev prices. `fallback-prices-in-ledger` is reduced to the keyless-deploy risk for dated and backfilled claims (now low).
- **Market-hours jobs run on US Eastern time.** Ingest (16:30), markout (17:00), the market-regime snapshot (17:30), broker sync (18:00) and the daily digest (08:00) now use `TZ=America/New_York` crons instead of fixed UTC times. From 2026-11-02 (EST) the UTC crons would have started ingest at 15:30 ET, before the close, and run markout at 16:00 ET, before a session's bar counts as final (16:30 ET), so outcomes exiting that day would have landed a trading day late. The Merkle audit stays at 22:00 UTC, because it covers a UTC day. Closes `cron-times-assume-edt`.
- **No dev prices in the ledger.** Without `POLYGON_API_KEY`, `getEODPrice` returned fixed dev prices, so a rating-dated or backfilled claim could store one as its entry price, permanently. It now throws; the claim is stored with no entry, which markout prices at the first close after `created_at` (checked live: a keyless extraction of a rating dated 2026-10-20 stored a null entry, not 22500). Closes `fallback-prices-in-ledger`.
- **The Polygon throttle is a queue.** `polygonRateLimit` recorded the request time after sleeping, so calls started together computed the same wait and fired together (every `Promise.all` pair in the regime code sent two requests at once). Each caller now reserves its slot before sleeping, so they run 12.5 s apart. The queue is still per process, so `polygon-throttle-not-serialized` is reduced to overlapping serverless instances (now low).
- **Every Inngest client gets the integration's keys.** The Vercel integration supplies `INNGEST_WORKFLOW_`-prefixed keys, and only `/api/inngest` and the worker client mapped them. The claims, social and instruments routers build their own clients when they load, so without an unprefixed `INNGEST_EVENT_KEY` their `claims/created` and `social/followed` sends failed silently and admin instrument creation threw after inserting. The mapping now lives in `packages/api/lib/inngestEnv.ts`, which `packages/api/trpc.ts` imports on its first line, so it runs before any router's client exists; the worker client and `/api/inngest` import the same module. Closes `trpc-inngest-prefixed-keys`.
- **The worker ships from source.** Compiled leftovers from 2026-04-02 (`apps/worker/inngest.js`, its map and declaration files, and `functions/ingest.js.map`) are deleted and gitignored. Webpack resolves `.js` before `.ts`, so production bundled the stale `inngest.js` instead of `inngest.ts`. The worker's tsconfig no longer emits and now type-checks `scripts/`. Closes `stale-worker-build-artifacts`.
- **Worker scripts.** `pnpm --filter @deepmint/worker dev` starts the Inngest dev server against the app (`npx inngest-cli@latest dev -u http://localhost:3000/api/inngest`). The `build` and `start` scripts, which built files nothing ran and started a file the build never emitted, are removed. Closes `worker-scripts-broken`.
- **Player drawdown, Calmar and consistency follow the order claims exit.** The scorer read each Player's outcomes with no `ORDER BY` and treated them as a time series, so these metrics depended on physical row order and could change between runs with no new data. Outcomes are now ordered by `created_at + horizon_days`, then claim id. Checked live: a test Player's six outcomes came back with a −9.62% loss first, giving max drawdown 0.0962; in exit order it is 0.0988, and two runs now store identical values. Closes `score-outcomes-unordered`.
- **Consensus runs, and counts only live claims.** `consensus-signal` bound a JS `Date` inside raw SQL; drizzle's postgres-js driver leaves date parameters to its own column mappers, so the driver threw on every run and no consensus was ever computed (the same failure markout had until 0.8.0). Its window is now computed in SQL: active claims whose `created_at + horizon_days` is still in the future, replacing the last 90 days, which counted expired calls at full weight and dropped live 180- and 365-day claims. `computeConsensusSignal` also skips expired claims as a backstop, and `active_claims` is the number of claims the signal counted. Closes `consensus-includes-expired-claims`.
- **Average price target and target dispersion.** The consensus worker now writes `avg_target_price_cents` and `target_dispersion_bps` (the population standard deviation of the live targets, in basis points of their mean; null with fewer than two targets), so the ticker page's Avg Target and Target Dispersion panels and REST v1 return them. Checked live with two extracted NVDA ratings ($240 and $195): average 21750 cents, dispersion 1034 bps.
- **Influence tracking runs, on Guides' active claims only.** `influence-track` bound a JS `Date` inside raw SQL, so it threw on every claim whose author follows anyone, and no influence event was ever recorded (the aggregate's top-instruments query had the same fault). Both branches now go through `detectInfluenceEvents` and skip pairs already recorded. A Player's claim looks back 48 hours from its own `created_at` (not from when the worker ran) at active claims by Guides it follows; following a Player records nothing. The dormant Guide branch looks forward 48 hours at its Player followers' active claims. A claim held for review or rejected records nothing. `influence-aggregate` counts only events on active claims credited to live Guides. Closes `influence-pipeline-flaws`.
- **Price targets must be at least 1% from entry to count.** `targetPrecision` skipped near-entry targets only when the caller passed a floor, and the scorer never did, so a 1-cent target on a $100 stock scored 1.000 on any move its way; `targetCoverage` counted such targets too. `TARGET_MIN_MOVE_FRAC` (0.01) is now the default, and `isUsableTarget` decides both metrics. Checked live: a test Guide with one 8.7% target and one 0.43% target now has coverage 0.5 (was 1.0) and precision 0.2175 from the usable target alone. Closes `target-precision-floor-inactive`.
- **EIV 0 reads "No Edge".** The profile copied the EIV bands and showed "No data yet" for a scored entity at EIV 0. The bands and `eivLabel` now live in `@deepmint/shared` and the profile uses them; "No data yet" means no EIV score. The unused `formatEIVWithContext` is deleted. Part of `dead-scoring-code`.
- **Lower-is-better boards rank best first.** `leaderboard.top`, and through it MCP, sorted every metric descending, so `calibration_brier` and `max_drawdown` listed the worst first. Metrics in `LOWER_IS_BETTER_METRICS` (`@deepmint/shared`) now sort ascending. Part of `leaderboard-no-minimum-sample`, which stays open for the sample gate.
- **REST `/api/v1/leaderboard` returns the same board as the web and MCP.** The route had its own query: no `horizon` default (so `hit_rate` listed an entity up to 7 times), a latest-date probe that ignored the horizon, and no soft-delete filter. It now validates `horizon` (default `all`) and `regimeTag` against the scorer's values, answering 400 otherwise (`12m` used to return an empty 200), and returns `leaderboard.top`'s rows through the tRPC caller in the existing v1 shape; `asOfDate` is null on an empty board. Closes `v1-leaderboard-missing-fixes`.
- **The OpenAPI spec matches the API.** The `horizon` enum is the scorer's (`all` by default; `12m` removed, `1y` added), each operation names its required scope in `x-required-scope` and documents a 403, the consensus instrument includes `assetClass`, nullable fields use OpenAPI 3.1 type arrays, and the contact URL is `https://www.deepmint.ai`. `npx @redocly/cli lint` reports the served spec valid. Closes `openapi-spec-drift`.
- **Metadata base URL.** Without `NEXT_PUBLIC_APP_URL`, `metadataBase` now falls back to `https://www.deepmint.ai` instead of `https://deepmint.app`, which does not resolve. With the OpenAPI contact URL, part of `domain-mismatch`.
- **Claim timelines load.** Profiles, ticker pages and My Claims always showed "No claims yet.": tRPC's `useInfiniteQuery` adds `direction: "forward"` to the input, which failed `claims.list`'s own `direction` filter (long, short or neutral), so every request returned 400. The filter, which no caller used, is renamed `claimDirection`.
- **Claim cards show each claim's result.** `claims.list` and `social.feed` now add each claim's outcomes and notes count (two queries per page, in `packages/api/lib/claimEnrichment.ts`), plus its exit date under the markout rules and whether that session has closed. A card shows correct or incorrect with the return; a claim whose exit has closed but has no outcome yet shows "Awaiting result" instead of "Matured"; a running one shows when it matures. Checked live: a 1-day NVDA claim marked out on real Polygon shows ✗ −0.29%. Closes `claim-outcomes-not-shown`.
- **"Most Influential" lists influencers.** The leaderboard chip asked `leaderboard.top` for `influence_events_30d`, which lives in `influence_scores`, not `scores`, so the tab was always empty. It now reads `influence.topInfluencers`, the procedure behind the dashboard's Trending Influencers, which gains an `entityType` filter, each entity's type and a soft-delete filter. Trending Influencers links each entity by its type. Closes `most-influential-tab-empty`.
- The leaderboard's empty state no longer says "AI will rank analysts": scoring is fixed formulas. Part of `ai-scoring-copy-misleading`.
- **Your own profile has no Follow or Mirror buttons.** Profile pages now pass `hideFollow` when the profile is the signed-in user's own; the server rejected both actions there. Follow, Unfollow and Mirror Signals show the server's error in a toast instead of failing silently, and Mirror Signals reads "Mirroring" (and opens Signal Simulate) when a mirror of that entity is active. Closes `follow-mirror-own-profile`.
- **The admin check makes at most one Clerk call per user per minute.** For every signed-in user whose session token carried no admin claim (every non-admin), the tRPC context and the `(app)` layout each called `users.getUser`, once per request and once per page render; past the development instance's 100 requests per 10 seconds, admins silently lost admin access. `resolveIsAdmin` (`apps/web/lib/adminRole.ts`) now trusts the `metadata` session claim whenever it is present, otherwise looks the user up once and caches the role for 60 seconds per instance (concurrent lookups share one call), reuses the user the self-heal fetched, and logs failures. Checked live against the Clerk development instance: 20 lookups for one user made one `getUser` call. Closes `clerk-getuser-per-request`.
- **Admin pages are admins only.** A new `app/(app)/admin/layout.tsx` returns 404 for non-admins, and the review, instruments and API-key pages show a failed query's error instead of a false "No claims pending review", "No instruments yet" or "No API keys yet". Closes `admin-pages-not-gated`.
- **The PWA works for signed-out visitors.** The middleware matcher let `.json` through, so `/manifest.json` hit `auth.protect()` and returned 404 (the manifest link sends no cookies), and `/offline` was never precached. Both are public routes now; the offline page moved out of the signed-in `(app)` group; and Serwist precaches `/offline` with a revision per build (the commit SHA on Vercel). Checked on a local production build: signed out, both return 200, the service worker activates with `/offline` precached, and with the server stopped a navigation shows the offline page. Closes `pwa-assets-behind-auth`.
- **A firm's ratings never land on a signed-up user.** `resolveOrCreateGuide` fell back to matching any entity by slug, so a user who signed up as, say, "Goldman Sachs" before that firm had a Guide would have been credited with its ratings. A slug now matches only an ingested Guide (type `guide`, no Clerk user); when the slug is someone else's, the resolver tries `-2` to `-6`, inserting with `ON CONFLICT DO NOTHING`. Closes `guide-resolver-matches-user-slug`.
- **Long firm names and oversized targets no longer lose a post's claims.** Guide display names are capped at the column's 100 characters (a 101–200-character firm used to fail and fall back to the carrier). A target whose cents overflow the integer column becomes null (`parseTargetPrice`) instead of failing the post's single claims insert and leaving orphan firm Guides. In the Polygon news lane, a publisher that cannot be resolved skips its article instead of aborting the run. Closes `firm-guide-resolution-edge-cases`.
- **`pnpm lint` works.** It ran `next lint` in a web app with no ESLint config or dependency. `tooling/eslint/base.js` is now an ESLint 9 flat config (eslint:recommended and typescript-eslint's recommended rules), and `apps/web/eslint.config.mjs` extends it with the Next.js and React hooks plugins; the web `lint` script is `eslint .`. The one rule the existing code breaks (`@next/next/no-assign-module-variable`) is a warning, so no other source file changed: 0 errors, 12 warnings. Closes `lint-broken`.
- **CI checks the whole monorepo.** It now type-checks every package with its own `tsc` (`pnpm -r check`, which now includes `packages/ingestion/scripts`; the one error it exposed, a `.ts` import extension in `bench-providers.ts`, is fixed), lints, and runs the `api` tests alongside the existing tests and web build. Closes `ci-coverage-narrow`.
- **Turbo passes env through and never replays tests.** `turbo.json` uses `envMode: "loose"`, so variables exported in the shell (`TEST_API_KEY=… pnpm test`) reach the tasks; `test` is not cached, because live tests must hit live services on every run; and both `.env.local` files are global cache inputs for the other tasks. Closes `turbo-env-undeclared`.
- **One row per ledger key.** Migration 0009 adds the unique keys the schema comments only described: one outcome per claim and horizon, one event per content hash, one instrument per ticker, one score per entity, metric, horizon, regime and date (nulls count as values), one consensus signal per instrument and day, and one influence score per Guide and day. Markout and backfill insert outcomes, and ingest and backfill insert events, with `ON CONFLICT DO NOTHING`; markout counts a lost race as skipped and sends no notification. Admin instrument creation dedupes by ticker. Scoring, consensus and influence aggregation replace a day's rows in one transaction and run one at a time. Checked live: two markout runs started together both priced the same due claims, and only one outcome per claim was written. Part of `uniqueness-invariants-comment-only`, which stays open for the append-only triggers.
- **Public entity reads return only public columns.** `entity.bySlug` and `entity.search` returned whole `entities` rows to signed-out callers, including `clerk_user_id`, `snaptrade_user_id`, `is_allowlisted` and `deleted_at`. They now select `publicEntityColumns` (`@deepmint/db/queries/publicEntity`), and the Guide and Player profile pages pass only those columns to the client header. `entity.search` escapes `%` and `_`, which used to list every entity for `q=%`. Checked live with a new signed-out test (`apps/web/__tests__/api-trpc/public-reads.test.ts`), which fails on the old code. Closes `entity-endpoints-leak-private-fields`.
- **`claims.detail` hides claims that are not active.** It returned a pending or rejected claim, with its outcomes and notes, to anyone with its id. Such a claim is now visible only to its owner and admins; everyone else gets 404. Closes `claims-detail-any-status`.
- **Open shorts no longer inflate paper equity.** Opening a short added its proceeds to cash, and valuation then added price × quantity for every open trade, so each open short overstated equity by twice its value (a flat $1,000 short on $100,000 showed +2.00%). Paper and Signal Simulate now use one collateral model (`packages/api/lib/paperAccounting.ts`, pure and unit-tested): opening either side sets aside entry × quantity, and a short is worth that collateral plus its P&L. Closed trades keep the same realized P&L and cash. Checked live: a flat 10-share AAPL short shows 0 bps. Closes `paper-short-equity-overstated`.
- **Paper shorts need cash.** `addTrade` checked cash only for buys, so a sell opened a short of any size and its proceeds funded more buys. Both sides now need the cash, the button reads "Sell short", and `createPortfolio` always starts at $100,000 (it accepted any balance). Checked live: a 100,000-share short is rejected as insufficient funds. Signal Simulate's worker keeps its own sizing for now. Closes `paper-short-cash-bypass`.
- **Paper valuations make one price lookup per ticker.** `portfolioPerformance` and the Signal Simulate comparison looked up one uncached, throttled price per open position, one after another (about 50 s for five). They now call `getLatestCloses` once over the distinct open tickers, and `addTrade` and `closeTrade` use `getLatestClose`, so all of them share the 5-minute cache. Checked live: a cold valuation of five positions in two tickers took 12.8 s. Part of `price-lookups-uncached-serial`.
- **Ticker pages rank people on that ticker.** Top Guides and Top Players were the same global EIV and Sharpe lists on all seven pages. They now come from `topByInstrument` (`packages/api/lib/topByInstrument.ts`): hit rate over the outcomes of each entity's active claims on that instrument, listing only entities with at least `MIN_TICKER_SAMPLE` (3) outcomes there and showing the sample size. `leaderboard.byTicker`, which ignored its ticker, uses it too. Checked live: NVDA lists three Guides (best 67%, n=3) and no Players; AAPL lists one Guide and one Player. Closes `ticker-top-lists-global`.
- **Ticker pages degrade instead of failing.** `ticker.overview` no longer makes a price lookup and claim-stats query the client ignored, so a view costs no Polygon request beyond the header's cached close. The panels show skeletons while loading and an error message on failure instead of "No data yet.". The header reads the cached latest close, labelled "Last close · {date}", and shows "Price unavailable" when Polygon fails rather than the error page. Checked live with an invalid Polygon key: the page renders with "Price unavailable". Closes `ticker-page-dead-fragile-wiring`; part of `price-lookups-uncached-serial` and `current-price-is-previous-close`.
- **A weaker copy of a call no longer blocks a better one.** Cross-source dedupe skipped any later copy of a call (same entity, instrument, direction, horizon and UTC date) whatever the earlier copy's status, so a pending or rejected copy kept a later, verified one from ever scoring. The pure `dedupeAction` now decides by status: an active copy always wins; a claim that would go active replaces pending copies, which are rejected in the same transaction as the insert (`pending_review` → `rejected`, the transition admin review already makes); and when an admin has already rejected a copy, the new one goes to review instead of straight to active. A held claim that repeats a pending or rejected copy is still skipped. The extract worker reports `pendingCopiesSuperseded`. Checked live with the Hugging Face extractor: a verified AMZN post went active and rejected its pending copy, and a verified GOOGL post whose earlier copy was rejected went to review. Closes `cross-source-dedupe-ignores-status`.
- **The Clerk webhook verifies the bytes Svix signed.** It verified `JSON.stringify(await req.json())`, so a payload whose bytes change when re-serialised (an escaped `/`, `1.0`) failed with 400 "Invalid signature". It now verifies `await req.text()`. Checked live with a new test (`apps/web/__tests__/webhooks/clerk.test.ts`) that signs such a payload with the real `CLERK_WEBHOOK_SECRET`: 200 now, 400 on the old code. Closes `clerk-webhook-fragile`.
- **One identity rule for every sign-up path.** The webhook named a user from first and last name, then "User"; the tRPC self-heal also tried the username. Both now use `clerkDisplayName` from `@deepmint/shared`. Players were slugged by the shared `slugify` (which deleted punctuation) and Guides by the resolver's own (which turned it into hyphens), in one slug namespace. The resolver's algorithm is now the only `slugify`, in `@deepmint/shared`, with a fallback argument (`"guide"` for Guides, so their slugs are unchanged; `"user"` for Players): "J.P. Morgan" is `j-p-morgan` on both paths. Existing slugs are not changed. Closes `identity-derivation-inconsistent`; part of `dead-and-duplicated-shared-code`.
- **The ledger is append-only in the database.** Migration 0010 adds triggers that refuse every `UPDATE`, `DELETE` and `TRUNCATE` on `events`, `notes` and `outcomes`, and on `claims` everything but the review decision: `pending_review` to `active` or `rejected`, with no other column changed (whole rows are compared, so columns added later are covered). The two code paths that change a claim, admin review and the extractor's supersede, write only that transition. A deliberate correction disables one trigger inside a transaction; the README shows how. Checked live on a throwaway database: 20 forbidden statements refused, approve, reject and supersede through the real code still work. Closes `uniqueness-invariants-comment-only`.
- **Consensus and influence refresh every day.** They ran only after scoring, so on days when no claim matured nothing moved, and an expired claim kept counting in the last stored signal. `consensus-signal` and `influence-aggregate` now also run at 18:30 US Eastern. An instrument with no live claims gets a row with zero counts, and a Guide whose 30-day window has emptied gets a zero row, so old figures stop being the latest. The ticker page and dashboard grid show the signal's as-of date and treat a zero row as no signal; the Most Influential list skips zero rows. Checked live through the real handlers: cron and event together left one row per instrument per date, GOOGL (no live claims) got a zero row, and a Guide whose events aged out dropped to 0 on its profile and off the list. Closes `aggregates-refresh-only-after-markout`.
- **Failed extractions are retried.** `extract-claims` retries posts that failed in three rounds, after 1, 4 and 16 hours. Claims are now dated when the post was stored, so a retry keeps the entry the first attempt would have had: markout enters them at the first close after that date. `ingest-sources` catches a failure per capture and sends `ingestion/completed` after each adapter, so a later failure cannot strand events it already stored (later runs skip them by hash). Re-sending a backfill now re-drives posts whose events exist, and leaves claims that already have an outcome alone. An outage longer than the rounds still needs an operator: failed events are listed in the run's `failedEventIds`, and re-running it is safe. Checked live with real Hugging Face calls: a post that failed on a bad key got its claim in round 1, dated as stored; one that never recovered went through all three rounds; an item that could not be stored did not stop the next, whose event still reached extraction after the following adapter failed; and a backfill failed, was re-driven, and did nothing on a third send. Closes `extraction-failures-never-retried`.
- **Long Inngest steps fit their budget.** `/api/inngest` sets `maxDuration = 300`. Markout prices each claim in its own step instead of all of them in one, oldest first, at most 500 per run (Inngest allows 1,000 steps), so about 24 due claims no longer fill a 300 s invocation. The extractor's SDK retries drop from 2 to 0: a hung primary model used to take 3 × 120 s and kill the step before the fallback ran, and it now costs one 120 s attempt, with Inngest's step retries for transient errors. The regime lookup needed the same care: since the Polygon queue its 26 calls run 12.5 s apart, 313 s measured, so `market-regime-snapshot` could not finish in one invocation. Each 30-day return now reads both closes from one range request, 14 calls in all. Checked live: 7 due claims ran as 7 steps, the longest 12.7 s; a primary model made to hang fell through to the real fallback in 125 s; the regime snapshot took 163 s, with the same closes as the single-day lookups. Closes `inngest-route-no-maxduration`.
- **`db:seed` cannot reach production by accident.** It refuses, before connecting, any `DATABASE_URL` host that is not local unless `SEED_ALLOW_REMOTE` names it exactly, including a host passed as a `?host=` parameter. It stops without writing if the Mag-7 instruments or the seeded slugs exist, and runs in one transaction. New `db:seed:instruments` adds only the missing Mag-7 rows and can be run again. Checked locally: a seed on an empty database, a re-run that wrote nothing, a fake Supabase host refused, a failure injected at the last insert leaving nothing behind, and `db:seed:instruments` twice leaving 7 rows. Closes `db-seed-unsafe`.
- **MCP tools do what they say.** `get_entity_track_record` returned only the profile; it now returns the profile, latest scores and active claims with their outcomes, with `limit` and `cursor`. Each tool checks its own scope, the one the matching REST route needs (`consensus:read`, `leaderboard:read`, `scores:read`, `claims:write`; `search_instruments` needs only a valid key). Opening a session no longer needs `consensus:read`, so a `claims:write`-only key works. `submit_claim` takes `rationaleTags`. Ticker tools accept only the Mag 7. Checked against the local server with a key minted in the local database: the live MCP suite passes 8 of 8, and a real `submit_claim` stored its tags. The same read-only calls against www are left to the maintainer. Closes `mcp-tool-contract-gaps`.
- **The search box's `/` hint works.** Pressing `/` opens the top-bar instrument search, unless the cursor is in a field. Checked in the browser: `/` opens it, `/` typed in the box stays text, and Escape closes it. Closes `search-slash-hint`.
- **`backfill-prices` deactivates an instrument only on real evidence.** Any lookup error counted as "no data", so a 429 or 5xx switched off a valid ticker and the function's retries never fired, and without a key every new instrument was deactivated. Errors now retry the step and then leave the instrument as it was; only a good answer with no bars deactivates, and each case is logged. Without `POLYGON_API_KEY` the check is skipped. Checked live on a throwaway database: an invalid key and no key changed nothing, and the real key kept AAPL and deactivated a made-up ticker. Closes `backfill-prices-deactivates-on-error`.
- **Mirror portfolios follow the calls they copy.** Neutral claims were mirrored as buys, and mirrored trades never closed, so P&L drifted from the claims and after about 100 trades new signals were skipped silently. `signal-simulate` now skips neutral claims, stores the claim on each trade (`paper_trades.claim_id`, one trade per claim and portfolio, so a step retry cannot open it twice) and uses the shared paper accounting. Markout closes a claim's mirrored trades at the outcome's exit price, in the same transaction as the outcome. A mirror short of cash sends one notification, under the "Signal trade logged" switch, and no more until a trade closes. Mirrors no longer count toward the 5-portfolio cap and have their own cap of 5 active mirrors, and the create form shows why it failed. Comparisons price only open tickers, so closing also ends the lookups for every ticker a mirror ever traded. Mirrored trades opened before this change have no claim and stay open. Checked live through the real handlers: a neutral claim made no trade; a long claim sent twice made one, and markout closed it at the outcome's $348.22 with +$49.17 realized; two shortfalls gave one notice, and a third after a close gave a second; and 5 mirrors, 5 manual portfolios and both sixth attempts behaved. Closes `mirror-portfolio-behaviour` and `price-lookups-uncached-serial`.
- **The extractor says what it drops, and drops less.** `$` and spaces are trimmed from tickers and GOOG becomes GOOGL, so calls on GOOG reach the ledger. Off-grid horizons are still rejected, as D22 chose, and every rejection is logged with its reason, including a ticker with no instruments row and a deactivated instrument, which now receives no claims. Backfill reports invalid and duplicate counts. Extracted rationale tags keep only the 10 `RATIONALE_TAGS`, each once, and the prompt no longer offers all ten as an example; claim cards show older claims' stored tags the same way. The LLM client is built after the Mag-7 pre-filter, so skipped text needs no key. The rating enums and `SourceKind` come from the `@deepmint/db` enums, and `DEFAULT_MODEL` is exported. Checked live with real model calls on a throwaway database: a GOOG post stored a GOOGL claim, a TSLA claim with TSLA deactivated and a META claim with no META row were rejected with logged reasons. Closes `extractor-silent-drops`, `rationale-tags-vocabulary` and `extractor-client-before-prefilter`.
- **Undated feed items are stored once.** An RSS item with no date got `capturedAt = now()`, which is part of the content hash, so each run stored it as a new event and usually a new append-only claim; a malformed `pubDate` was stored as 1970-01-01. Items with a missing or unreadable date are now marked `undated`: the hash leaves the date out, and `captured_at` is when the item was first seen. The Polygon news lane follows the same rule. Dated items hash as before. Checked live: two ingest runs over a real feed with an undated and a badly dated item stored 2 events and 2 claims, dated at first capture, and the second run added nothing. Closes `rss-undated-items-reingested`.
- **Notifications lead somewhere.** Clicking one now opens what it is about: the claim (outcome and new-claim notices), the follower's profile, the leaderboard (rank changes) or Signal Simulate (mirror notices). New-follower notifications store the follower's slug and type; older ones have no link. `createNotification` skips entities with no user, so ingested Guides no longer collect notifications nobody can read. Checked in the browser with a local session stub: each type linked correctly, and following one closed the dropdown, marked it read and opened the claim. Closes `notifications-dead-ends`.
- **One lucky call no longer tops the board.** Leaderboards rank only entities with at least 10 scored outcomes (`MIN_RANKED_OUTCOMES`), per horizon on horizon boards, as D1 chose. `entity-scoring` now writes `outcome_count`, pooled and per horizon, and `z_significant`, the z-test flag it used to discard. `leaderboard.top` and `bestInCurrentConditions` apply the floor, so the web, REST v1 and MCP boards agree, and rank-change notifications use it too. `byTicker` keeps its own floor of 3. Every row shows n, REST rows gain `sampleSize` and `isSignificant`, and a significant hit rate gets a badge. Profiles below the floor say "Provisional (n of 10)". The unused `checkAntiGaming` (30 outcomes and 90 days, never called) is deleted. Boards are empty after deploy until the next scoring run writes these rows, so send one `markouts/completed`. Checked live through the real scorer: six entities with 12 to 20 outcomes ranked with n shown, and entities with 7 or fewer were off every board and read "Provisional (7 of 10)" on their profile. Closes `leaderboard-no-minimum-sample`.
- **The site says what the AI does.** Metadata, the landing page, Learn, Settings, the dashboard and the app manifest said AI grades, scores, ranks or benchmarks calls. Scoring, ranking and consensus are plain statistics, and the only model is the one that extracts claims, so under D3 the word now appears only for that, on the pages that already describe it. The landing page's "benchmarks you against Wall Street consensus" named a feature that does not exist and is replaced by what is scored; the paper portfolio page says paper trades do not affect scores; the digest is no longer "AI-generated". The Explore stub keeps its text until package 50 removes it. Closes `ai-scoring-copy-misleading`.
- **Ticker, Learn and claim pages are public; leaderboard and profile data needs an account.** Signed-out visitors can open `/ticker/*`, `/learn/*` and `/claims/*`, with a Learn-only nav and Sign in and Sign up links, and the Watch button becomes a sign-in link. The leaderboard and profiles stay behind sign-in, as D2 chose, and their data now does too: `leaderboard.*`, `entity.bySlug`, `entity.search`, `scores.*`, `influence.topInfluencers`, `influence.byGuide` and the `social` follower reads answer 401 signed out, through a new `memberProcedure`. REST v1 and MCP, which authenticate an API key rather than a user, keep access through a context flag only those routes set. `entity.stats`, `claims.list`, `claims.detail`, `ticker.overview`, `instruments.*`, `consensus.*` and `regime.*` stay public, because the public pages or their chrome call them, or they are market data. Checked live: all 12 moved reads answer 401 signed out, also with a Bearer key sent to `/api/trpc`; public pages make no refused calls; REST v1 and MCP answer with a key and refuse without one. Closes `signin-wall-vs-anonymous-trpc`.
- **The Merkle audit covers every claim, in full.** The nightly root hashed claims by `created_at`, so a rating dated days back, a backfilled claim or a retried extraction reached the ledger after its day was audited and was in no root, and the leaf left out target, entry price, confidence and rationale. New column `claims.recorded_at` (migration 0012) says when a row was stored, and each root now covers the claims recorded that UTC day, in an order that can be recomputed. Leaf version 2, stored on each root as `audit_roots.leaf_version`, hashes every column but the review status, as a JSON array, so free text cannot blur two fields. Older rows keep a null `recorded_at`, and their stored roots stay version 1. A re-run for a stored date now changes nothing instead of failing. Narrows `merkle-audit-gaps`.
- **Reviewed attribution.** A firm named in a Guide's own post moved the claim to the firm, which could go active with no review and kept `source_kind='analyst_feed'`. It is now stored as `wall_street_rating` and held. `claims.pendingReview` returns `holdReasons`, worked out from the stored claim, and the review page explains each hold. Approving a rating with no issuing firm returns BAD_REQUEST, because it would score the publication that carried it, and its Approve button is off. Approve and Reject both ask for confirmation, since a review is final. The claim page calls such a claim "A firm's rating, named in a Guide's post". The evidence helpers moved to `@deepmint/shared` (`claimEvidence.ts`) so the API can use them; the extractor re-exports them. Closes `firm-reattribution-all-lanes` and `carrier-entity-claims-approvable`.
- **Neutral claims take no position.** Markout stored the raw price move as a neutral claim's return, so market drift was credited or charged to the author's average return, EIV and every Player risk metric (D4 option 1). New neutral outcomes store `return_bps = 0`. Older ones keep their stored value, because outcomes are append-only, so the scorer and the ticker page's top lists leave out neutral claims by the claim's direction, and they count only toward hit rate. An entity with nothing but neutral outcomes gets no return metrics at all: a written 0 would rank it above anyone who lost money. Return boards apply the 10-outcome floor to a new `position_count`, so neutral claims cannot carry one lucky position over it. Claim cards and claim pages read "No position". Closes `neutral-claim-scoring`.
- **No empty regime boards.** The leaderboard's Bull, Bear, High Vol, Low Vol and Rotation chips filtered on a tag only `eiv` carries, so each one emptied the table and said no scores existed. They are removed (D6 option 1); they come back for EIV once two regimes have history. Closes `leaderboard-regime-filter-empty`.
- **Paper fills say which close they used.** Paper trades fill at the latest close, which during market hours is the previous session's (D9 option 1). `paper.addTrade` and `paper.closeTrade` now return `fillSessionDate`, a new `paper.lastClose` gives the close a trade would fill at, and `paper.portfolioPerformance` returns the closes it marks at. The trade form shows "Fills at $331.90, last close 2026-11-03" before you place it, each fill confirms the same, and open positions show their last close and its date. A new trade now also refreshes the portfolio's performance, which stayed stale until a reload. Closes `current-price-is-previous-close`.
- **MCP write tools act as an agent, not the admin.** `submit_claim` and `add_note` acted as the admin who minted the key, so every agent claim would have landed on the admin's own record (D12 option 1). A key now acts through `api_keys.entity_id` (migration 0013), which names a Player with `entities.is_agent`, shown as an "AI agent" badge on its profile and returned as `isAgent`. `apiKeys.create` takes `agentName` to create the agent, or `agentEntityId` to give one a new key, and refuses a `claims:write` key with neither. A key with no agent, or bound to anyone else, cannot write: any `claims:write` key minted earlier must be replaced. Read tools are unchanged. Closes `mcp-acts-as-admin`.
- **Player risk metrics mean what they say.** Sharpe, Calmar, drawdown, CVaR and consistency treated each claim's whole return as one day's, whatever its horizon, so three one-year claims of about +10% gave a Sharpe near 79 (D5 option 1). They now come from a daily mark-to-market book of the Player's claims, `dailyBookReturns`, built from one bars request per instrument, at most 7. Sharpe is net of a 4% risk-free rate (`RISK_FREE_ANNUAL`), drawdown compounds, and Calmar goes through `calmarRatio` on the book's yearly rate. A Player holding an instrument with no bars that run gets no risk metrics rather than a wrong book, and a value too big for `scores.value` is skipped, since one failed insert would stop the run for everyone. Scoring now runs as steps: the regime lookup (up to 163 s), one step per instrument (about 12.5 s), and the scoring itself, which makes no Polygon call. Closes `player-metrics-annualise-claim-returns`.
- **Mirroring a Guide works.** Only `claims.submit` sent `claims/created`, so a Guide's ingested claims and every approved claim reached no mirror, follower or influence check, and a mirrored Guide's portfolio never traded (D13 option 2). `extract-claims` now announces each post's active claims, once per retry round, and `claims.reviewClaim` announces a claim when it is approved. Each event carries the claim's id as its Inngest event id, so a repeat is dropped for 24 hours. `signal-simulate` copies only claims dated within 48 hours, so an old rating or a late approval makes no trade. It reads the post's own date too, as the follower notice now does, because the ledger dates an old post on a newly read feed the day it is stored. A backfill announces nothing, so it never mirrors. Closes `claims-created-only-self-logged`.
- **Verified means a real trade.** `broker.completeLink` called a Player verified once SnapTrade listed any account, even an empty one, kept only the first account, and nothing withdrew the badge (D7 option 1). It now stores every account and leaves the Player pending; Verified takes at least one imported trade in a tracked stock on any account, and a sync failure or a disconnect withdraws it, `broker_links.is_verified` included. The first sync reads back past the moment of linking, so trades from before it count. Both sync paths share `syncBrokerLink`, a retry that succeeds restores the link, and a link disconnected during a sync stays disconnected. Settings and the landing page now say exactly what linking earns: the badge and 1.5× consensus weight on claims, with no effect on scores or rank. A failed link offers Reconnect. Nothing here has run against SnapTrade: there are no sandbox keys yet, so it was tested with a stand-in for the SDK. Closes `broker-verified-means-any-account` and `broker-trades-never-scored`; narrows `broker-sync-error-sticky`.
- **The nav has no dead ends.** Explore, a stub that took a quarter of the mobile tab bar, is gone with its page (D10 option 1), and so is the sidebar's unused `entityType`, the only place the word "watcher" appeared. API Docs stays for every signed-in user and now explains keys, scopes and the MCP server (D11 option 2), though it names no address to ask at. Closes `explore-stub-in-nav` and `watcher-nav-type-dead`; narrows `api-docs-nav-for-all`.
- **EIV is regime-aware.** Scoring passed an empty regime history, so every EIV took a fixed 0.4 penalty and `eiv` always equalled `eiv_overall` (D6 option 1). Each outcome now counts in the regime of the latest market-regime snapshot on or before its entry date, tagged in memory at scoring time, since outcomes are append-only. A regime's record counts once it has 5 outcomes (`MIN_REGIME_OUTCOMES`); until then they count only toward the overall EIV. `computeOverallEIV` drops the penalty, so every `eiv_overall` rises 2.5-fold, before rounding and the cap at 100, and consensus, which weights claims by it, shifts too. `eiv` is written, with `regime_outcome_count`, only for an entity with enough outcomes in the current regime. When today's regime cannot be computed, scoring uses the latest stored one, and with none stored it writes no regime EIV rather than a made-up "bull". "Best in Current Conditions" reads only the latest scoring run, returns its date and shows the regime sample as n; it stays hidden until a run finds someone with 5 outcomes entered in the current regime and 10 in all. Outcomes entered before the first snapshot (2026-10-06) count only toward the overall EIV. Closes `eiv-not-regime-aware`.
- **Every surface covers the same stocks.** Ingestion, ticker pages and MCP's ticker tools took only the Mag 7, but claims, instrument search (and MCP's `search_instruments`) and the consensus job took any active instrument, and paper trades any instrument at all, even an inactive one. The dashboard's "Consensus — Mag 7" grid listed every active instrument in no set order. A new `COVERED_TICKERS` list in `@deepmint/shared`, the Mag 7, now decides for all four, with `isCoveredTicker` for single checks: `claims.submit` and `paper.addTrade` refuse an uncovered ticker, paper trades also need an active instrument, search lists only covered ones, `consensus-signal` skips the rest, and `consensus.mag7` returns them in list order. Ticker pages, ingestion and MCP keep reading `MAG7_TICKERS`, so widening coverage means changing them too. The unused `instruments.mag7`, which kept its own copy of the list, is gone. The admin API creates only equity and ETF instruments (`PRICEABLE_ASSET_CLASSES`), the two that pricing can serve, and the claims rate limit reads `CLAIM_RATE_LIMIT`. All of this is latent while only the Mag 7 exist. Closes `instrument-universe-inconsistent`, `consensus-mag7-returns-all-instruments` and `asset-class-unpriceable`; narrows `dead-and-duplicated-shared-code`.
- **One Verified badge.** Profile headers and the ticker page's Top Guides and Top Players showed Verified for `entities.is_verified` or a verified broker link, while the leaderboard, Settings, REST v1 and consensus read only the broker link, so a seeded Guide was Verified on some surfaces and not others (D7 option 1). Every surface now reads `broker_link_status = 'verified'` alone. Profile and ticker reads no longer select `is_verified`, so `entity.bySlug` and MCP's track record drop the field; agents read `brokerLinkStatus`. The seed stops setting it, and the schema marks the column unused, and says what `broker_links.is_verified` means since wave 5. Closes `two-verified-flags`.
- **A feed's first read no longer turns old posts into today's claims.** The RSS lane stored every Mag-7 item a feed still listed, and a claim from a three-month-old post was dated the day it was stored and scored from the next close. By the maintainer's choice (2026-11-10), a read now leaves out posts published more than 7 days earlier (`FEED_MAX_AGE_DAYS`); history is a backfill's job, which dates claims as published. Seven days covers the weekday ingest's weekend and holiday gaps. A post up to 7 days old is still dated the day it is stored, and an undated item, which cannot be judged, is still taken once, so a feed without dates, or a backfill that overlaps a feed's last 7 days, can still store a post as a claim dated the day it is stored; `/admin/guides` warns about both. Narrows `feed-first-read-dates-old-posts`.
- **The model benchmark measures the model you name.** `packages/ingestion/scripts/bench-providers.ts` left the fallback model on, so a dead model was reported `ok: true` with the fallback's answers. It also defaulted to a deprecated Qwen model, read the main checkout's `.env.local` by absolute path and described a different argument. The fallback is now off for a run, the default is `LLM_MODEL` or the extractor's `DEFAULT_MODEL`, and it reads its own checkout's `.env.local`. Checked live: the default model answers with 2 claims, and a made-up model reports `ok: false`, where the old script reported `ok: true`. Closes `bench-providers-stale`.
- **Local Redis works, and so does the Polygon cache.** Compose started a Redis nothing could reach, because the app speaks only Upstash's REST API. Compose now also runs `hiett/serverless-redis-http` (0.0.10) on port 8079, which gives that Redis the same API; it is used only when the two `UPSTASH_REDIS_REST_*` variables point at it. `@deepmint/shared` declares `@upstash/redis`, without which its cache was off outside the Next build. Inside it, every read missed: the client parses JSON on `get`, and `getCached` parsed the result again, which threw. The client is told not to parse. Since a hit now lasts, a regime lookup with no indicator available throws instead of returning defaults, which would have been cached for an hour and read back by every retry. Checked through the proxy: the 11th claim in an hour is refused, `X-RateLimit-Remaining` counts down, and a ticker page's close is read by another process in 26 ms with no Polygon call; with the variables unset everything is a no-op as before. Closes `redis-compose-unused`.
- **Each Inngest step is its own request.** Step budgets, such as one step per markout so that a long run is not bound by one invocation, assume it. But Inngest SDK 4 turns on checkpointing by default, which runs a run's steps back to back in one request until it sleeps, with no time limit, so together they shared the 300 s of `/api/inngest`: about 24 due markouts, or a long backfill, would have been cut off midway. Found while building package 77; by the maintainer's choice (2026-11-23) the worker's client now sets `checkpointing: false`. Every request now replays the code between steps, so `ingest-sources` reads its feed list in a step: read outside one, a feed switched off mid-run ended the run before its stored posts were sent for extraction, and later runs skip them. Checked by driving the real route as Inngest does: ingest's steps took one request together before and one each now, and a feed switched off mid-run loses no post.
- **Polygon jobs no longer overlap.** The client spaces Polygon calls within one process, so two jobs on two instances together passed the plan's 5 requests a minute (D23 option 1). Eight of the nine worker functions that call Polygon (ingest, markout, scoring, market regime, mirror trades, paper equity, backfill and the new-instrument check) now share one account-wide Inngest slot, `POLYGON_CONCURRENCY`, across every environment: one of their steps runs at a time, and a sleep holds no slot. Extraction is left out, because its steps hold a model call of up to four minutes and price at most one close per dated rating. Checked with real Polygon calls, six jobs started within about 30 seconds in separate processes: 43 calls, 17 of them refused with 429, the regime computed twice and stored with a defaulted sector dispersion, and three of four due markouts put off to the next day; through one slot, as Inngest holds it, 31 calls, 6 refused, the regime computed once with only VIX defaulted (the plan has no index data), a mirror trade waiting 143 s at most and the regime job 158 s, behind scoring's 163 s regime step. The 6 came from short steps in a row on separate instances, and put the same three markouts off. Pages call Polygon outside Inngest, and the slot stops overlap rather than bursts, so `polygon-throttle-not-serialized` is narrowed, not closed.

### Changed
- **Deploys need an Inngest sync.** A production deploy does not sync the app with Inngest. The market-regime job, added in October, had never stored a row in production; it stored its first on 2026-11-25, after a sync by hand. The README and EXTERNAL_KEYS now say to run `curl -sS -X PUT https://www.deepmint.ai/api/inngest --fail-with-body` after a deploy that changes the worker functions.
- The `confidenceMultiplier` comment no longer says the claim APIs can write an out-of-range confidence: every writer bounds it to 0–100, and the clamp is a backstop against direct SQL. Part of `stale-schema-and-scoring-comments`.
- The `scores` schema comment lists the metrics and horizons the scorer writes. Closes `stale-schema-and-scoring-comments`.
- Removed the unused `getBatchEODPrices`, which filled failed lookups with dev prices, and the Polygon client's private copy of `dollarsToCents`.
- Markout fetches one range of daily bars per claim instead of one or two calls, and skips the fetch until the exit session has closed. The pricing rules are pure, unit-tested functions in `packages/scoring/src/markout.ts`.
- `claims.submit` no longer waits on a throttled price lookup (measured locally: 9 ms).
- Claim cards for claims without a stored entry say "Entry: first close after claim"; the price used is recorded on the outcome. Signal Simulate mirroring retries instead of opening a paper trade at no price.
- **Learn describes the scoring Deepmint does.** It defined Sharpe as return above the risk-free rate (none is subtracted), implied Player Sharpe and drawdown come from a portfolio (they come from claim outcomes), said Guides "submit" confidence (the extractor reads it from their text), implied a Player's stated confidence is graded (it only scales the claim's consensus weight, 0.75–1.25×), and said paper trades fill "at the current market price". Each passage now states the formula the code uses, and the paper guide says trades fill at the latest close and that shorts need cash. Closes `learn-content-drift`; part of `current-price-is-previous-close`.
- **One word for a claim, one name for EIV.** Screens mixed "claim" and "prediction", often on one page ("Make a Prediction" opened "Submit a Claim"), and profiles called EIV "Earned Information Value" where the code and Learn say "Expected Information Value" (D17 option 1). The app now says "claim" throughout: the dashboard button is **New Claim**, as in the top bar, and the dashboard, My Claims, the social feed, notification and digest settings, the claim form, Learn, the landing page, the offline page, the site description and the digest email follow. Profiles say "Expected Information Value". The Learn module keeps its address, `/learn/why-predictions-need-horizons`, so links to it still work. Closes `terminology-inconsistent`.
- **No job that does nothing.** `leaderboard-refresh` ran after every scoring run, logged a line that claimed a cache would be refreshed, and did nothing; leaderboards read Postgres live. It is deleted (17 Inngest functions). The demo source adapter, which only its own test used, is deleted with that test. `ingest-sources` returns the number of captures it processed as `totalProcessed`, where it returned the number of adapters, and its docstring no longer promises a demo fallback. Closes `leaderboard-refresh-noop` and `worker-stale-docstrings`; part of `domain-mismatch`.
- **Files that should not be in the repo are gone.** `packages/db/run-migration.mjs`, which nothing referenced, migrated from the main checkout's path and exited 0 when a migration failed; it is deleted. `.claude/launch.json`, personal config that predates its ignore rule, is no longer tracked: copies stay on disk, but pulling this change deletes the tracked one, so copy it first. `deepmint_logo_full.png` (7 MB), its twin `apps/web/public/logo.png`, which every deploy shipped, and `docs/upcoming_features.png` were referenced by nothing and are deleted. `vercel.json` stays at the repo root: the register called it unused, but the Vercel dashboard (read on 2026-11-23) has no overrides, and production is built with that file's values, so the entry was wrong and the README now says where the commands come from. Closes `run-migration-script-unsafe`, `tracked-personal-files` and `root-vercel-json`.
- **Price targets that are reached count.** `outcomes.target_hit` was computed at every markout, but no score used it (D21 option 1). Guides now get `target_hit_rate`, the share of their usable targets the price reached by the claim's exit, beside `target_precision` and `target_coverage`; it shows on the profile's Stats tab and in REST v1's entity scores. Usable means what it means there, more than 1% from the entry, and a target already behind the entry for the claim's direction is left out, because markout calls it hit on the first bar. A Guide with no such target gets no row, not a 0. The MAE/MFE and continuous-Brier helpers, which only tests called, are deleted, and the schema marks `outcomes.brier_slices` unused. Closes `dead-scoring-code`.
- **No snapshot code that never ran.** Nothing called `captureSnapshot` or the R2 upload, so no source snapshot exists and the `CLOUDFLARE_R2_*` keys changed nothing (D25 option 1). `capture.ts` and `r2.ts` are deleted with the S3 SDK and Playwright (101 packages in the lockfile) and their `serverExternalPackages` entries. `events.snapshot_path` stays, marked unused: no code ever set it. Closes `r2-snapshot-capture-dead`; narrows `domain-mismatch` to the digest, which package 21 owns.
- **Ten API procedures that nothing called are gone.** Ten tRPC procedures had no caller in the app, REST v1 or MCP, and four of them answered signed-out callers: `entity.search`, `instruments.detail` and `.list`, `leaderboard.byTicker`, `consensus.history`, `scores.history`, `social.followers` and `.following`, `regime.history` and `influence.myInfluencers` (D24 option 1). They are deleted with the code only they used, which leaves 72 procedures. `instruments.requestTicker` and `instruments.adminCreate`, also uncalled, stay as groundwork for the expansion that follows the product's maturity; `ticker-requests-no-ui` covers them. Closes `unused-trpc-procedures`.
- **Unused shared code deleted.** Deleted: `errors.ts` and its six error classes, `centsToDollars`, `bpsToPercent`, `percentToBps`, `BPS_PER_PERCENT`, `CENTS_PER_DOLLAR`, `historicalCacheKey` with `TTL_HISTORICAL`, and the dropdown-menu, scroll-area, separator and tooltip components. The Signal Simulate comparison uses the shared `formatBps` instead of its own copy, and the ticker page's dispersion formatter, which prints no sign, is named `formatDispersion`. Closes `dead-and-duplicated-shared-code`.
- **Comments say the rule instead of citing a file a clone does not have.** Comments in `hasher.ts`, six scoring modules, `snaptrade.ts` and `globals.css` cited gitignored specs, and three more cited numbered invariants from one. Each now states its rule or formula, and the scoring and hashing ones name their test file. Influence detection's header no longer says the direction must match: it is recorded, not required. Comments only. Closes `gitignored-doc-references`.

### Migration
- `0008_fixed_valeria_richards.sql`: `CREATE TABLE market_regimes`. No existing rows are touched. Apply it to Supabase before this ships.
- `0009_ledger_unique_indexes.sql`: unique constraints on `outcomes`, `events`, `instruments`, `scores`, `consensus_signals` and `influence_scores`. It aborts if `outcomes`, `events` or `instruments` already holds a duplicate key, and deletes all but the most recently computed copy of duplicate derived rows (scores, consensus, influence). Needs PostgreSQL 15 or later (`NULLS NOT DISTINCT`). Apply it to Supabase before this ships.
- `0010_ledger_append_only_triggers.sql`: triggers on `events`, `notes`, `outcomes` and `claims`. No rows are touched, and today's code writes nothing they refuse. Apply it to Supabase before this ships.
- `0011_paper_trades_claim_id.sql`: adds the nullable `paper_trades.claim_id` with a unique key on claim and portfolio. No rows are touched, and today's code ignores the column. Apply it to Supabase after 0010, before this ships.
- `0012_claims_recorded_at_audit_leaf_version.sql`: adds the nullable `claims.recorded_at`, in two steps so existing rows keep a null, and `audit_roots.leaf_version` with default 1. No claim row is touched, and today's code writes nothing the triggers refuse: its inserts take the defaults, and its audit's roots are labelled version 1, which is what they are. Apply it to Supabase before this ships.
- `0013_agent_identity.sql`: adds `entities.is_agent` (default false) and the nullable `api_keys.entity_id` with its foreign key. No ledger table is touched, and today's code ignores both columns. Apply it to Supabase after 0012, before this ships.
- `0014_guide_applications.sql`: `CREATE TYPE guide_application_status` and `CREATE TABLE guide_applications`, with a unique index allowing one open application per user. No existing rows are touched, and today's code ignores both. Apply it to Supabase after 0013, before this ships: this release's ingest resolver and account deletion read the table.
- `0015_paper_equity_snapshots.sql`: `CREATE TABLE paper_equity_snapshots`, with a unique key on portfolio and session. No existing rows are touched, and today's code ignores the table. Apply it to Supabase after 0014, before this ships.

---

## [0.10.1] — Documentation pass (2026-10-05)

Markdown docs and `.env.example` only; no application code changed. Statements were checked against the code at `cd63901` (= `origin/main`). How the audit was done, and the most serious findings, are in [DEVLOG.md](DEVLOG.md).

### Added
- [KNOWN_ISSUES.md](KNOWN_ISSUES.md): the register of verified code issues, with evidence.

### Changed
- [README.md](../README.md) rewritten. Its setup could not work as written: `cp .env.example .env` creates a root `.env` that no tool reads, and it ran `db:generate` as a setup step.
- [EXTERNAL_KEYS.md](EXTERNAL_KEYS.md) covers every env var the code reads. Production status is given as last recorded (2026-07-02), because it could not be re-checked on 2026-10-05.
- [NEXT_SESSION_PROMPT.md](NEXT_SESSION_PROMPT.md) rewritten; it named the old `openai/gpt-oss-120b:cerebras` pin.
- [SPRINT_LOG.md](../SPRINT_LOG.md) rewritten as an index of every phase; it covered only Sprints 1–2.
- All docs now state that Mag-7 only is the deliberate current scope, with expansion planned once the core product has matured; the Sprint 6 expansion tooling is described as dormant groundwork.
- [`.env.example`](../.env.example) lists every variable the code reads and the file each belongs in. `DATABASE_URL` uses port 5433, which `docker-compose.yml` publishes.
- [DEVLOG.md](DEVLOG.md): a new audit entry at the top. Repo links in the 2026-05-05 entries were written relative to the repo root and did not resolve from `docs/`; they now do.
- This changelog: added [0.8.0], [0.9.0] and [0.10.0], which cover everything merged since 2026-04-14. The misplaced "[Unreleased] — Sprint 2 Fixes" section is now [0.2.1].

### Fixed
- Corrected older entries that were wrong about the code at the time, with a *Correction (2026-10-05)* note or, for a count, time or name, in place:
  - 0.1.0: the first migration creates 17 tables, not 15; Facebook and X sign-in were never configured.
  - 0.2.0: snapshot capture and R2 upload were never called; a citation of an untracked spec file was replaced by the hash formula.
  - 0.2.1: the claims rate limiter logs no warning when Upstash is unset.
  - 0.3.0: the Polygon cache never cached prices; markout runs at 21:00 UTC and failed on every production run until 0.8.0; several scoring functions are called by no job.
  - 0.4.0 and 0.4.1: "current price" is the previous close; paper cash is checked only for buys; the equity curve has two points; the ticker page's target panels never render; digests go to a placeholder address and ignore `digestFrequency`; Sentry never loads; "Sign Up as a Guide" creates a Player; the "AI" wording is copy, not how scoring works.
  - 0.5.0: `bestInCurrentConditions` returned no rows until 0.9.0; regime filters and "Most Influential" always return empty boards; mirroring an ingested Guide logs no trades; `influence-aggregate` runs only on days a claim matures, not nightly.
  - 0.6.0: the `google/gemma-4-31B-it:fastest` default returned 404; the S&P list has 50 tickers; `requestTicker` is not rate limited and has no UI; approving a ticker request creates no instrument; the admin check calls Clerk for every non-admin; broker "verified" means only that an account is linked.
  - 0.7.0: the PWA manifest returns 404 and the offline page is never served.

---

## [0.10.0] — Extraction integrity, backfill fixes, CI (2026-10-05)

Pull requests [#6](https://github.com/nmasamba/deepmint/pull/6), [#8](https://github.com/nmasamba/deepmint/pull/8), [#9](https://github.com/nmasamba/deepmint/pull/9) and [#7](https://github.com/nmasamba/deepmint/pull/7), merged in that order on 2026-10-05. The production deploy is `cd63901`.

### Added
- **Evidence on every extracted claim** (#6). `claims.horizon_stated` holds the author's own horizon words and `claims.source_excerpt` a short verbatim quote. Each is stored only if `verifyVerbatim` finds it in the source text on token boundaries, after decoding HTML entities and collapsing whitespace ("$30" does not verify inside "$300"). `/admin/review` shows both as "Stated Horizon" and "Verified Quote".
- **`isExplicitHorizon`** (#6) accepts only a whole phrase that names the same grid duration ("3 months" → 90, "1 year" → 365, "12-month price target"). Vague ("near term"), ranged ("next 3-5 years"), calendar-dated ("by 2028"), approximate ("4 weeks", "a quarter") and bare spelled-out units ("one day", "a year") never pass.
- **Which model answered is visible** (#6). `extractClaims` and `processExtraction` return `model`, taking the provider from the router's `x-inference-provider` header, e.g. `openai/gpt-oss-120b:fastest (cerebras)`. Log lines, in Inngest run logs and the Vercel function logs for `/api/inngest`:
  - `[extractor] Answered by <model> (<provider>)`, or `provider not reported`;
  - `[extractor] Model <model> failed, trying next: <message>`;
  - per event: `Extracted from event <id> (<sourceKind>): N active, N pending review, N invalid, N duplicate via <model>`.

  Each `extract-<eventId>` step output includes `model`; the `extract-claims` run's final return value does not, and backfill ignores it.
- **`parseConfidenceScore`** (#8) rounds and clamps a claim's `confidence_score` to an integer 0–100, reading values in (0, 1] as fractions (0.85 → 85).
- Tests: `claimEvidence.test.ts`, `confidenceScore.test.ts`, and a live 7-call extraction (2,842 output tokens) that truncated under the old cap.

### Changed
- **Routing of extracted claims** (#6). A claim is `active` only if `extraction_confidence >= 0.8`, it is not a `wall_street_rating` without a resolved firm, and `isExplicitHorizon(verifyVerbatim(horizon_stated, source_excerpt), horizon_days)` holds, so the horizon words must sit inside the verified quote. Everything else is `pending_review`.
- **LLM output cap** 1024 → 4096 tokens (#6). 19% of real posts had overflowed 1024.
- **Default models no longer pin a provider** (#6): primary `openai/gpt-oss-120b:fastest`, fallback `meta-llama/Llama-3.3-70B-Instruct:fastest`. `:fastest` lets the Hugging Face router pick a live provider per request; the pinned fallback `meta-llama/Llama-3.3-70B-Instruct:groq` had started returning 404. An empty `LLM_MODEL` now means the default; an empty `LLM_MODEL_FALLBACK` disables the fallback.
- **A post's claims are written all-or-nothing** (#8): every claim is resolved first, then written in one multi-row `INSERT`. An in-batch key check still stores a call listed twice in one post once.
- **Backfill** (`apps/worker/functions/backfill.ts`, #7):
  - matures only `active` claims; claims held for review are matured by the daily markout once approved;
  - inserts the event and extracts its claims in separate steps, so a retry re-runs only the extraction;
  - skips and lists in `failedEventIds` a post whose extraction fails on every attempt, instead of failing the run;
  - skips the extract step for posts naming no Mag-7 company, keeping large archives under Inngest's 1,000-steps-per-run limit;
  - gives the ingest step a new ID, and reads active and pending counts from the table so they stay exact across retries.
- **Only outcomes of `active` claims count anywhere** (#7): `score.ts`, the daily digest's resolved outcomes and `entity.stats.outcomesCount` join outcomes to `status = 'active'` claims. The leaderboard reads `scores`, so it inherits this. Production had outcomes on active claims only (checked 2026-10-05), so no published score changed.
- **CI** (#9): `pnpm/action-setup@v4` gets no `version` input and reads `packageManager: pnpm@10.32.1` from `package.json`. The job uses Node 22, type-checks `scoring` and `shared`, tests `scoring`, `shared` and `ingestion`, and builds `apps/web`.

### Fixed
- A truncated (`finish_reason: "length"`), empty, unparseable or `claims`-less LLM reply was read as "no claims" (#6). `callExtractionLLM` now throws, the fallback model is tried, and if every model fails the error reaches Inngest's retries. A model failure never produces an empty result.
- One post that always failed stopped the rest of an `extract-claims` batch (#6). Each event's failure is caught once its step retries are spent, logged, and returned in `failedEventIds`.
- A fractional confidence (`0.85`, `72.5`) failed that claim's integer insert and aborted the rest of the post (#8).
- A failure partway through a post's one-by-one inserts left the earlier claims written; the retry then skipped the event and lost the rest (#8).
- Backfill gave `pending_review` claims outcomes, and scoring counted them (#7). On local data, one firm got 6 score rows and a 1.000 hit rate from claims nobody had approved.
- A retried backfill extraction found the event it had just inserted and returned early, leaving the post with 0 claims (#7). With #8, a retry now recovers the whole post.
- CI had failed at pnpm setup on every run since August, because the workflow's `version: 10` conflicted with `packageManager` (#9). It passed on #9.

### Migration
- `0007_cool_mercury.sql`: two `ALTER TABLE claims ADD COLUMN` statements, `horizon_stated text` and `source_excerpt text`; nullable, no default, no row updates.
- Applied to production Supabase and verified on 2026-10-05: paste the SQL into the Supabase SQL editor, then add the journal row `INSERT INTO drizzle.__drizzle_migrations (hash, created_at) VALUES ('15441b1053e13f3e0c9ebeb90b35c3111cbe435b340026298a8fc7219ce654d0', 1791195622034);` (SHA-256 of the `.sql` file, and its journal `when`). Drizzle compares only the latest row's `created_at` with each migration's `when`, so journal rows must be added in migration order.

### Operations
- `LLM_MODEL` and `LLM_MODEL_FALLBACK` were deleted from Vercel and the local `.env.local` on 2026-10-05, so the code defaults apply. Re-add them only as an emergency override: a pinned `model:provider` disables the router's failover.

### Known limits
- Seven calls with quotes use about 70% of the 4096-token cap. A post with roughly 10+ calls can still overflow; it now fails loudly for that one event.
- A model that drops words from a phrase it was told to copy ("12 months" out of "6 to 12 months") can still pass if the shortened words sit inside its quote.
- Failed extractions are never re-driven automatically: `failedEventIds` exists only in run output. Re-sending a backfill archive skips a failed post, because its event already exists.
- Cross-source dedupe ignores claim status, so a `pending_review` or `rejected` copy can block a later, evidenced one.

---

## [0.9.0] — First production use: attribution, scoring fairness, first-use fixes (2026-08-14)

Pull requests [#1](https://github.com/nmasamba/deepmint/pull/1) to [#5](https://github.com/nmasamba/deepmint/pull/5), merged 2026-08-03 to 2026-08-14. Every production table was empty when #1 merged, although the operator had already signed in; the first real entity and claim came on 2026-08-11.

### Added
- **Rating attribution** (#1). A rating is credited to the firm that issued it, not the publication that carried it: `events.entity_id` keeps the carrier, and `claims.entity_id` is the firm, resolved or created as a Guide by `resolveOrCreateGuide`. This applies in every lane.
  - `claims.source_kind` (`self_logged`, `analyst_feed`, `wall_street_rating`), `claims.rating_grade`, `claims.rating_action`, `claims.analyst_name` and `events.publisher` (migration 0006).
  - `isValidAnalystFirm` rejects publications (Yahoo, Reuters, Bloomberg, CNBC and others) as the issuing firm. The news lane still creates a Guide entity for each publisher, as the carrier on `events`; a `wall_street_rating` claim with no resolved firm stays on that carrier and goes to `pending_review`.
  - `parseRatingDate` rejects malformed and overflow (`2026-02-31`) dates, dates more than a day ahead and dates over 5 years old. A claim with a rating date is backdated to 00:00 UTC that day and priced at the close of that day, or of the last weekday before it.
  - Cross-publication dedupe: a claim is skipped if a stored claim has the same entity, instrument, direction, horizon and UTC date.
- **Wall Street ratings lane** (#1): `PolygonNewsSourceAdapter` reads Polygon news on the existing key, using each article's own publish time as `capturedAt`. It runs only when `INGEST_POLYGON_NEWS === "1"`, and is off: a live run over 210 articles produced 0 attributed ratings.
- **`target_coverage`** Guide metric (#1): the share of a Guide's scored outcomes whose claim published a target.
- **`ensureEntityForClerkUser`** (`packages/db/queries/`, #2), called by the Clerk webhook and by a new self-heal step in the tRPC context. If a signed-in user has no entity on their first tRPC request, the context fetches the Clerk user and creates the Player; the Clerk lookup runs only on that miss. An existing row is returned unchanged. Concurrent first requests resolve to one row, and slug collisions get a random 5-character suffix.

### Changed
- **`confidenceMultiplier`** (#1) is `0.75 + clamp(confidence, 0, 100)/200`, range 0.75–1.25; a null confidence counts as 1.0, the same as 50. Before, `0.5 + c/200` applied only to non-null values, so stating any confidence below 100 lowered a claim's consensus weight, and a confidence of 10000 multiplied it by 50.5.
- **`targetPrecision`** (#1) is a signed ratio and returns `null` (not 0) when no target was published; the `target_precision` row is then omitted. The function accepts a `minMoveFrac` floor, but `score.ts` never passes one, so only targets equal to the entry price are skipped.
- **`getCurrentPrice`** (#4) tries the previous-day aggregate before the snapshot (which returns 403 on the current plan). Both return the previous session's close. Measured claim submission time fell from 13.0 s to 0.6 s.
- **`entity.stats`** (#5) counts only `active` claims and excludes soft-deleted entities. The landing page's stats section (`SocialProof`) is hidden until launch.
- `polygonRateLimit` is exported, so news and price calls share one 12.5 s throttle per process (#1). It is check-then-sleep, not a queue: concurrent callers fire together.

### Removed
- The demo adapter fallback in `ingest-sources` (#1). An unconfigured environment now does nothing instead of writing fabricated claims into the append-only ledger.

### Fixed
- `targetPrecision` scored a long from 100 with a 120 target that closed at 80 as a perfect 1.000, because it took `Math.abs` of both moves (#1).
- `addScore` drops non-finite values (#1). A `NaN` was stored as the string `'NaN'`, which Postgres sorts above every number, so it would have ranked first.
- `leaderboard.bestInCurrentConditions` had never returned a row: it matched the regime against `eiv_overall`, which has no regime tag (#1). It now reads the regime-tagged `eiv` rows.
- `leaderboard.top` defaults to horizon `all` (#1). Before, an entity appeared once per scored horizon, up to 7 times for `hit_rate`.
- `ticker.overview`'s Top Guides and Top Players use only the latest `as_of_date` (#1). Before, one Guide could fill all five slots.
- Soft-deleted entities are excluded from `leaderboard.top`, `byTicker`, `bestInCurrentConditions` and the ticker top lists (#1), and from `entity.stats` (#5). No code sets `entities.deleted_at` yet, and the REST v1 leaderboard, consensus, profiles and search do not filter on it.
- The Clerk webhook's plain insert hit the `clerk_user_id` unique constraint on every Clerk retry or replay and returned 500 (#2). A redelivery is now a 200 no-op.
- Infinite queries returned 400 on their first page (#3). tRPC v11 with React Query v5 sends `cursor: null`, and all 8 cursor schemas were `z.string().optional()`; they are now `.nullish()`. `claims.list` and `social.feed` had never worked before this.
- Signed-out calls to `/api/trpc`, including the landing page's `entity.stats`, got a Clerk 404 that the edge cached (#3).
- With `POLYGON_API_KEY` set, `getCurrentPrice` returned the hard-coded dev price when both Polygon calls failed (#4). The first production claim (NVDA long, 2026-08-11) stored $950.00 against a real $217.50. It now logs each failure and throws with both errors; the dev prices remain only when no key is set.
- The landing page counted a rejected claim in "Predictions Tracked" (#5).

### Security
- `/api/trpc(.*)` is public in middleware (#3); each procedure enforces its own auth. Every `publicProcedure` (25 today) answers anonymous callers. Among them, `entity.bySlug` and `entity.search` return the full `entities` row, including `clerk_user_id` and `snaptrade_user_id`, and `claims.detail` returns claims in any status.

### Migration
- `0006_cultured_junta.sql`: enums `source_kind`, `rating_grade`, `rating_action`; columns `claims.source_kind`, `claims.rating_grade`, `claims.rating_action`, `claims.analyst_name` (varchar 200) and `events.publisher` (varchar 200). All nullable, no defaults, so existing rows are untouched. Applied to production Supabase before #1 merged.

### Operations
- Production auth runs on a Clerk development instance (`pk_test_` keys). PR #3's production logs show the first entity created by the tRPC self-heal; maintainer notes from 2026-08-11 say no production Clerk webhook endpoint was registered.
- The 7 Mag-7 instruments were seeded in production on 2026-08-11. Never run the full `db:seed` against production: it also writes fictional Guides and 100 fake claims into the append-only ledger.

### Not fixed
- EIV is not horizon-neutral: it multiplies a hit-rate edge by a mean return measured over the claim's own window. Identical hit rate and sample size give EIV 9.9 at 1 year and 0.8 at 30 days.
- EIV is not regime-aware in practice: `score.ts` passes an empty regime history, so the 0.4 shrinkage always applies and `eiv` equals `eiv_overall`.
- `checkAntiGaming` is called by no job, so no minimum-sample or eligibility gate exists.
- With a key, index lookups for regime detection still fall back to fixed values (VIX 18, SPX 5300) when both index calls fail.
- An entry-price lookup that fails during extraction or backfill is swallowed: the claim is stored with a null entry price and never gets an outcome.

---

## [0.8.0] — Logic-error audit, extraction hardening, backfill, MCP, production wiring (2026-07-03)

Commits on `main` from 2026-05-04 to 2026-07-03 (`dee6b3a` … `a050e58`), before pull requests were used. Production went live on Vercel in this period.

### Added
- **Historical backfill** (`8c6a588`). `historical-backfill`, triggered by `backfill/requested`, resolves or creates a Guide per analyst handle, inserts each archived post as an event with its original date, extracts it with `created_at` = the post's `publishedAt` and that day's closing price as entry, matures the claims against historical prices (one outcome per claim, at its horizon; no notifications) and sends `markouts/completed` if it wrote any outcomes. Operator trigger: `pnpm --filter @deepmint/worker backfill <archive.json>`. Since 0.10.0 it matures only `active` claims.
  - `resolveOrCreateGuide` (`packages/ingestion/src/sources/resolver.ts`) maps a source handle to a Guide, keyed on `source_url`, then slug. Ingested Guides have `clerk_user_id` null and `is_allowlisted` false.
  - `RssSourceAdapter`, the first real source adapter (`rss-parser` over plain HTTP, no headless browser; 15 s timeout per feed; Mag-7 pre-filter). `ingest-sources` builds it from Guides with `is_allowlisted = true` and a `source_url`. No API or UI sets either field, so this lane is switched on by editing the database.
  - `computeMarkoutForClaim` (`apps/worker/functions/markoutClaim.ts`), the per-claim outcome math shared by markout and backfill.
- **MCP server** at `/api/mcp` (`92ec088`), built on `mcp-handler`. Read tools: `get_current_regime`, `get_consensus`, `get_leaderboard`, `get_entity_track_record` (returns only the raw entity row), `search_instruments`. Write tools: `submit_claim`, `add_note`, which need the `claims:write` scope and act as the admin who created the key (`api_keys.created_by`). Tools call the tRPC routers through a new server-side `createCaller`. Auth is a `dm_live_` key with at least `consensus:read`.
  - **Tool calls have never worked.** `createMcpHandler` gets no `basePath`, so mcp-handler 1.1.0 answers only at `/mcp`, and every authenticated request to `/api/mcp` returns 404. Only the 401 auth gate was ever smoke-tested.
- **Model fallback** (`2070eb5`): `extractClaims` tries `LLM_MODEL`, then `LLM_MODEL_FALLBACK`. Benchmark harness: `packages/ingestion/scripts/bench-providers.ts`.
- `mentionsMag7()` pre-filter (`dc2d8e3`): text naming no Mag-7 company skips the LLM call.
- `docs/EXTERNAL_KEYS.md` and `docs/NEXT_SESSION_PROMPT.md` (`3ae4166`).

### Changed
- **Extraction requests** (`dc2d8e3`): JSON mode (`response_format: json_object`), retried once without it on a 400 or JSON-related error; a 120 s timeout and 2 SDK retries per call, replacing the SDK's 10-minute default; `max_tokens` 1024 (4096 since 0.10.0).
- **Extraction is idempotent** (`dc2d8e3`): an event that already has claims is skipped with no LLM call, so worker retries cannot duplicate append-only claims.
- **Default model** (`dc2d8e3`, `2070eb5`). `dc2d8e3` replaced the `google/gemma-4-31B-it:fastest` default, which returned 404, with `Qwen/Qwen3-235B-A22B`. `2070eb5` then found Qwen deprecated on the Hugging Face router (410 from Together and Fireworks, connection errors on default routing). The default became `openai/gpt-oss-120b:cerebras` (722 ms in the benchmark) with fallback `meta-llama/Llama-3.3-70B-Instruct:groq`, and production `LLM_MODEL`/`LLM_MODEL_FALLBACK` were set to these on 2026-06-26 (`51ec6ad`). Superseded by the `:fastest` defaults in 0.10.0.
- **Vercel** (`dee6b3a`, `6bafd9a`). Project `deepmint-web-7ald` builds `apps/web` from `main`. The root `vercel.json` uses `cd ../.. && …`, which only makes sense with Root Directory `apps/web`. `.vercel` and `.env*.local` are gitignored. `packages/db/run-migration.mjs` was added; do not use it, since it hard-codes the main checkout's path and exits 0 on failure.
- `.env.example` names `INNGEST_EVENT_KEY` and `INNGEST_SIGNING_KEY`; the `INNGEST_API_KEY` it listed does not exist (`09ef99e`).

### Fixed
- **Logic-error audit** (`875bb08`): 25 confirmed defects across scoring, workers, API and ingestion; 3 calibration items deferred (see [DEVLOG.md](DEVLOG.md)). The main fixes:
  - `return_bps` is position P&L, negated for shorts. It had stored the raw price move, which gave every short the wrong sign in `avg_return_bps`, Sharpe, Calmar, CVaR, notifications and claim-card colours.
  - `stripJsonFences` accepts bare fences and trailing newlines; common LLM output had been silently dropped.
  - Entity-type filters run in SQL before `LIMIT` in `leaderboard.top`, `bestInCurrentConditions`, `byTicker` and `GET /api/v1/leaderboard`.
  - `merkle-audit` hashes the previous complete UTC day; claims created 22:00–24:00 UTC had been left out of every root.
  - Broker re-syncs check a natural key before inserting, so they no longer duplicate `player_trades`.
  - EIV's fallback branch uses the overall claim count as its sample size (it had always produced 0), and a net-negative average return now pulls EIV to 0 instead of being made positive by `Math.abs`.
  - Regime 30-day legs snap to completed trading days.
  - Rank-change notifications compare with the most recent earlier scoring date, not a literal 24 h ago.
  - Signal-simulate counts open shorts as committed capital.
  - `influence-track` measures lag from the claim's stored `created_at`, not `now()`.
  - Also: the instruments keyset cursor, regime history by frequency, SnapTrade's signed `units`, `myInfluencers` (latest score) and `topInfluencers` (tickers, not UUIDs), follower-count cache invalidation, consistent paper P&L, `target_price` must be finite and > 0, an exact bull/bear consensus tie is neutral, and the undeclared-leverage bypass in `checkAntiGaming`, which no job calls.
- **`markout-computation` failed on every production run** (`a050e58`). It bound a JS `Date` against a raw SQL interval expression, which the postgres.js serializer rejects before any row is read. The filter is now `created_at + horizon_days <= now()` in SQL.
- **Inngest production wiring** (`de5d32a`, `e576c64`, `3b23fc2`):
  - The Vercel–Inngest integration provides `INNGEST_WORKFLOW_INNGEST_EVENT_KEY` and `_SIGNING_KEY`. `apps/web/app/api/inngest/inngest-env.ts`, imported first by the serve route, copies them onto the standard names before `inngest/next` loads; a copy inside the route ran too late ("no signing key found"). `apps/worker/inngest.ts` holds the same mapping.
  - `/api/inngest(.*)` is public in middleware; Clerk had answered Inngest Cloud with 404. The route is verified by the signing key.
  - Result: `GET /api/inngest` reported a signing key, 15 functions and `mode: "cloud"`.
  - Gaps: production builds resolve `../inngest` to a stale committed `apps/worker/inngest.js` that lacks the mapping, so only `inngest-env.ts` does the work. The `packages/api` routers build their own Inngest clients without the mapping; if production holds only the prefixed keys (unverified), `claims/created` and `social/followed` sends fail silently and admin instrument creates throw after inserting rows.

### Deferred
- Consensus conviction reports a 50/50 split as about 0.31; the regime `rotation` threshold (0.15) rarely fires on live sector dispersion; `influence-aggregate`'s 30-day window is non-deterministic at the sub-second boundary.

---

## [0.7.0] — Sprint 7: Hardening + Mobile PWA (2026-04-14)

### Added
- **generateKey() unit tests** — extracted `generateKey()` from `apiKeys` router into `packages/api/lib/generateKey.ts` with 5 unit tests (format, hash stability, prefix extraction, determinism, uniqueness). New vitest config for the `@deepmint/api` package.
- **Live regime data from Polygon.io** — replaced hardcoded placeholder values (VIX=18, S&P=1%, dispersion=8%) with live market data. New functions in `packages/shared/src/polygon.ts`: `getIndexSnapshot()`, `getIndexClose()`, `getSectorETFReturns30d()`, `getRegimeIndicators()`. Results cached in Redis (1hr TTL). Graceful fallback to dev defaults when `POLYGON_API_KEY` is unset or API errors occur.
- **Notification triggers** — "outcome matured" notifications fire when the markout worker resolves claims (includes return %, direction correctness, ticker). "rank change" notifications fire when an entity's EIV leaderboard rank shifts by 3+ positions between scoring runs. Both respect `notificationPreferences`.
- **B2B REST API integration tests** — 15 tests across 3 test files covering entity scores, instrument consensus, and leaderboard endpoints (happy path, 401, 404, 400, rate limit headers). Tests require `TEST_API_KEY` env var and a running dev server; gracefully skip when unavailable. New vitest config for `apps/web`.
- **API documentation page** — Swagger UI at `/docs/api` rendering the existing OpenAPI 3.1 spec via `swagger-ui-react` (dynamically imported, SSR disabled). Dark theme CSS overrides scoped to `.swagger-wrapper`. New "API Docs" nav item in sidebar.
- **Mobile navigation overhaul** — hamburger menu button in Topbar (visible on mobile) opens a full-nav Sheet (shadcn/ui) with all 9 nav items + admin links. Bottom nav reduced from 5 to 4 items (Dashboard, Leaderboard, Explore, My Claims) for breathing room.
- **Responsive audit** — dashboard sidebar content (watchlist, trending influencers) now visible on mobile via `order-first`. Leaderboard metric/regime filter buttons wrapped in horizontally scrollable containers with `overflow-x-auto`.
- **PWA manifest + service worker** — `manifest.json` with standalone display, dark theme color, 192px/512px icons. `@serwist/next` integration for service worker (disabled in development). Offline fallback page at `/offline`. Apple Web App meta tags added to root layout. *Correction (2026-10-05): `/manifest.json` returns 404 to every visitor, because the middleware matcher runs on `.json` paths and the manifest is not a public route (browsers fetch it without cookies). `/offline` is never precached, so the fallback is never served.*

### Changed
- Scoring worker and regime router now fetch live VIX, S&P 500, and sector ETF data instead of using hardcoded placeholders.
- `Topbar` now accepts `isAdmin` prop from the server layout for mobile nav admin section visibility.

---

## [0.6.0] — Sprint 6: B2B API, Proof-of-Skin, Instrument Expansion (2026-04-09)

### Changed
- **LLM extraction model** switched from `Qwen/Qwen3-235B-A22B` to `google/gemma-4-31B-it:fastest` (HuggingFace router). The `:fastest` suffix routes to the lowest-latency provider currently serving the model. Observed extraction time dropped to 7–26s per call (previously 18–60s+ with intermittent cold-start timeouts). `LLM_MODEL` env var still overrides the default. *Correction (2026-10-05): commit `dc2d8e3` (0.8.0) found that this default returned 404 when `LLM_MODEL` was unset and restored `Qwen/Qwen3-235B-A22B`. Later defaults are in 0.8.0 and 0.10.0.*
- **Extractor test timeouts** raised from 60s/120s to 180s per test to give cold-start calls sufficient headroom on any upstream provider.

### Security
- **Admin role moved from `publicMetadata` to `privateMetadata`** — the admin role flag was previously readable from any client-side `useUser()` call, exposing admin identity in JS bundles. Now stored in Clerk `privateMetadata.role` (server-only). Admin checks in `apps/web/app/(app)/layout.tsx` and `apps/web/app/api/trpc/[trpc]/route.ts` use a two-tier lookup: first try the `sessionClaims.metadata` fast path (requires Clerk session token customization exposing `{{user.private_metadata}}` as `metadata`); fall back to `clerkClient().users.getUser(userId).privateMetadata.role` via the backend API if the claim is absent. `Sidebar` no longer calls `useUser()` — it accepts `isAdmin: boolean` as a server-resolved prop, so the `"admin"` string never lands in the client bundle. *Correction (2026-10-05): the backend lookup runs whenever the claim does not say `admin`, so it runs on every signed-in non-admin request to `/api/trpc` and every full page load, not only when the claim is absent.*

### Fixed
- **B2B API was unreachable** — Clerk middleware was protecting `/api/v1/*` with session auth, blocking all Bearer-token requests. Added `/api/v1(.*)` to the `isPublicRoute` matcher in `apps/web/middleware.ts` so these routes are authenticated via the Bearer API key pipeline instead of Clerk.
- **Consensus endpoint leaked internal UUID** — `GET /api/v1/instruments/{ticker}/consensus` was returning `instrument.id` because the handler spread the full DB row into the response. Now constructs an explicit `publicInstrument` projection (ticker/name/exchange/assetClass/sector only) matching the OpenAPI schema.
- **Clerk sign-in/sign-up icon inversion broke Google logo** — the `socialButtonsProviderIcon` filter (`brightness(0) invert(1)`) was intended to whiten Apple's black logo but was applied to every provider, turning Google's multicolor G into a white-on-white blank box. Scoped the filter to `socialButtonsProviderIcon__apple` only in both auth pages.
- **Clerk "Last used" pill was dark-on-dark** — Clerk's default badge text color is unreadable on the dark theme. Added a scoped global CSS override in `apps/web/app/globals.css` matching `.cl-rootBox [class*="cl-badge"]` / `[class*="cl-internal"][class*="badge" i]` to force `color: var(--color-text-primary)` with `!important`. (The `badge` element key in Clerk's appearance API didn't match this element, so targeting by class attribute was the reliable path.)


### Added
- **Expand Beyond Mag 7** — admin-driven instrument universe expansion
  - *Status (2026-10-05): dormant by design.* Deepmint stays Mag-7 only until the core product has matured; this tooling is groundwork for that later step. Extraction and ticker pages never left Mag-7.
  - New `ticker_requests` table (pending/approved/rejected) for user-submitted tickers
  - Seed file `packages/db/seed/sp500-top50.ts` with 50 S&P 500 tickers beyond Mag 7 (JPM, V, MA, LLY, UNH, AVGO, ORCL, XOM, and others with sector/industry metadata); with the Mag 7 that makes 57 instruments. They are added only by the "Seed S&P 500 Top 50" button, never by `db:seed`.
  - `instruments` router extended with admin procedures: `adminList`, `adminCreate`, `adminBatchCreate` (idempotent, emits `instruments/batch-added` event), `adminToggleActive`, `requestTicker` (user-facing; one pending request per user and ticker), `listRequests`, `reviewRequest`. *Correction (2026-10-05): `requestTicker` is not rate limited, and no page calls it. `reviewRequest` only changes the request's status; approving creates no instrument.*
  - Real admin check in `adminProcedure` via Clerk `privateMetadata.role === "admin"` (replaces prior placeholder; see Security section below for the move from `publicMetadata`)
  - `backfill-prices` Inngest worker: on `instruments/batch-added`, validates Polygon.io historical coverage by fetching 365 days of daily bars; deactivates instruments with no data
  - Admin page `/admin/instruments` with Instruments and User Requests tabs, active toggle, "Seed S&P 500 Top 50" button, approve/reject workflow
  - Sidebar admin section (Shield/Database/KeyRound) conditionally rendered for admins
- **Proof-of-Skin (SnapTrade broker verification)** — read-only broker linking
  - `entities.snaptradeUserId` column; SnapTrade credentials stored in `brokerLinks.metadata` jsonb
  - `snaptrade-typescript-sdk` added to `@deepmint/api`
  - `packages/api/lib/snaptrade.ts` — SDK wrapper exposing only read-only methods: `getSnapTradeClient`, `registerUser`, `getLoginLink`, `listAccounts`, `getAccountActivities` (BUY/SELL filter), `deleteUser`. Returns null when credentials are unconfigured for graceful degradation.
  - `broker` tRPC router with 5 procedures: `initLink`, `completeLink`, `status`, `disconnect` (preserves trade history, revokes SnapTrade user), `syncTrades` (rate limited 1/hour, inserts verified `playerTrades`). *Correction (2026-10-05): `completeLink` marks the entity `verified` as soon as SnapTrade lists any account; synced trades are stored, but nothing compares them with claims or reads them for scoring.*
  - `broker-sync` Inngest daily cron (22:00 UTC weekdays) — syncs all active links since `lastSyncAt`, inserts trades with `isVerified=true`, backoff between calls
  - `BrokerVerification` client component with states: unlinked / pending / verified / error; handles `snaptrade_success=true` OAuth return on settings page
  - `leaderboard` router returns `entity.brokerLinkStatus`; leaderboard UI shows `ShieldCheck` icon next to verified Players
  - Existing consensus weighting (`1.5x` for verified Players) automatically applies once an entity's status flips to `verified`
- **B2B Scoring REST API** at `/api/v1/`
  - `api_keys` table with SHA-256 `keyHash`, `keyPrefix`, `scopes` jsonb, `rateLimit`, `lastUsedAt`, `expiresAt`, `revokedAt`
  - `apiKeys` tRPC router (admin-only): `create` (returns plaintext ONCE), `list`, `revoke`
  - `/api/v1/lib/auth.ts` — Bearer extraction, SHA-256 lookup, active/expiry/scope validation, Upstash sliding-window rate limit, best-effort `lastUsedAt` update
  - `/api/v1/lib/rateLimit.ts` — Upstash Redis sliding window keyed by API key id
  - `/api/v1/lib/response.ts` — `jsonSuccess` / `jsonError` / `corsPreflight` with `X-RateLimit-*` headers and CORS
  - `GET /api/v1/entities/{slug}/scores` — latest scores per `(metric, horizon, regime)`
  - `GET /api/v1/instruments/{ticker}/consensus` — latest weighted consensus signal
  - `GET /api/v1/leaderboard?metric=...` — ranked entities with optional `entityType`, `horizon`, `regimeTag`, `limit`
  - `GET /api/v1/openapi.json` — OpenAPI 3.1 spec for all 3 endpoints
  - Admin page `/admin/api-keys` — create (with scope selection + rate-limit input), list, revoke; displays plaintext key exactly once with copy-to-clipboard

### Migration
- `0005_colorful_nemesis.sql` — adds `api_keys`, `ticker_requests`, `entities.snaptrade_user_id`

### Env vars
- `SNAPTRADE_CLIENT_ID`, `SNAPTRADE_CONSUMER_KEY` — optional in Sprint 6 (wrapper no-ops gracefully when missing); **must be provisioned in Sprint 7** before the broker flow can be exercised live (see DEVLOG "Sprint 7 prerequisite — SnapTrade credentials")
- `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` — required for B2B API rate limiting

### Dependencies
- `@deepmint/api` adds `snaptrade-typescript-sdk`
- `@deepmint/web` adds `@upstash/ratelimit`, `@upstash/redis`
- `@deepmint/worker` now depends on `@deepmint/api` (to share the SnapTrade wrapper)

### Invariants preserved
- Append-only claims/events/notes untouched
- Broker integration is READ-ONLY (no trade execution path exists)
- Consensus still uses weighted scores (never raw vote counts)
- Individual influence events remain private; the B2B API only exposes aggregated scores

---

## [0.5.0] — Sprint 5: Signal Simulate, Influence Graph, Regime Leaderboards, Notifications (2026-04-08)

### Added
- **Follow-Signal Simulate** — Mirror a Guide or Player's claims as auto-logged paper trades
  - New `signal_simulate_portfolios` table linking followers to dedicated paper portfolios
  - `signalSimulate` tRPC router: create, list, deactivate, comparison (side-by-side performance)
  - Inngest worker: auto-logs paper trades on `claims/created` events (1% allocation per signal). *Correction (2026-10-05): only self-logged claims (`claims.submit`) emit `claims/created`, so mirroring an ingested Guide never logs a trade.*
  - Signal Simulate page with ComparisonChart (Recharts) showing signal vs own portfolio
  - "Mirror Signals" button on entity profile headers
  - Sidebar navigation item
- **Regime-Aware Leaderboards** — Filter leaderboard by market regime
  - `regime` tRPC router: `current` (detects regime via VIX/S&P thresholds), `history` (regime tags over time)
  - `bestInCurrentConditions` leaderboard procedure: top entities by EIV within current regime. *Correction (2026-10-05): it returned no rows until 0.9.0, because it matched the regime against `eiv_overall`, which has no regime tag.*
  - RegimeBadge component (bull=green, bear=red, high_vol=amber, low_vol=blue, rotation=purple)
  - BestInRegime featured section on leaderboard page
  - Regime filter buttons alongside existing metric filters. *Correction (2026-10-05): every regime filter returns an empty board, because only `eiv` score rows carry a regime tag and no leaderboard metric chip is `eiv`.*
- **Shadow Order Book (Influence Graph)** — Tracks who moves retail liquidity
  - `detectInfluenceEvents` pure scoring function (packages/scoring) with 8 unit tests
  - `influence-track` Inngest worker: real-time detection on `claims/created`
  - `influence-aggregate` Inngest worker: nightly 30-day aggregation on `scoring/completed`. *Correction (2026-10-05): it is not nightly. `scoring/completed` follows only a markout (or backfill) that wrote at least one outcome, so on days when no claim matures neither influence nor consensus is recomputed.*
  - `influence` tRPC router: `topInfluencers`, `byGuide`, `myInfluencers` (aggregated only — raw events never exposed)
  - Influence tab on Guide profiles (follower count, events, avg response time, top instruments)
  - TrendingInfluencers dashboard widget
  - "Most Influential" metric added to leaderboard. *Correction (2026-10-05): the board is always empty; it queries `scores`, but `influence_events_30d` exists only in `influence_scores`.*
- **Notification System** — In-app notifications with preference controls
  - `notifications` and `notification_preferences` tables
  - `notifications` tRPC router: list (cursor-paginated), unreadCount, markRead, preferences, updatePreferences
  - `createNotification` utility (respects user preferences before inserting)
  - Notification triggers: new_follower, signal_trade_logged (more types ready for Sprint 6)
  - NotificationBell in topbar with unread badge (polls every 30s)
  - NotificationPreferences toggles on settings page
  - `claims/created` Inngest event emitted from claims router (powers signal-simulate + influence tracking)
  - `social/followed` Inngest event emitted from social router (powers new-follower notification)

### Fixed
- **Auth redirect** — Authenticated users visiting `/` now redirect to `/dashboard` (previously stayed on landing page)
- **Sticky landing navbar** — Logo + Sign In / Get Started buttons fixed to top of landing page on scroll
- **Clickable logos** — Sidebar logo links to `/dashboard`; mobile topbar also shows logo linking to `/dashboard`
- **Clerk dark theme** — Social login buttons (Apple, Google) now have visible backgrounds, borders, and white icons; header title/subtitle text visible; footer centered

### Changed
- Claims router now emits `claims/created` Inngest event after claim submission
- Social router now emits `social/followed` Inngest event after follow
- Leaderboard page includes regime indicators, filters, and "Best in Current Conditions" section
- Dashboard sidebar includes TrendingInfluencers widget
- Guide entity profile includes "Influence" tab
- Settings page includes "In-App Notifications" preference section
- `@deepmint/api` now depends on `inngest` and `@deepmint/scoring`
- Worker count: 8 → 12 functions registered

### Technical
- New schema: `signal_simulate_portfolios`, `notifications`, `notification_preferences` (2 migrations)
- New routers: `signalSimulate`, `regime`, `influence`, `notifications`
- New workers: `signal-simulate`, `influence-track`, `influence-aggregate`, `notify-new-follower`
- New scoring function: `detectInfluenceEvents` with full test coverage
- Tests: 95 passing (79 scoring + 16 shared + ingestion tests require HF API key)

---

## [0.4.1] — Sprint 4: Landing Page + Branding Overhaul (2026-04-07)

### Changed
- **Landing Page Rewrite** — Complete messaging overhaul emphasising AI-powered analyst ranking and dual user paths (Guide / Player). *Correction (2026-10-05): the "AI" wording below is marketing copy. Scoring is deterministic statistics; the only model in the system is the LLM used for claim extraction.*
  - Hero: "Follow the market's smart movers. Or better yet, become one." — left-aligned layout with compact logo
  - How It Works: "Choose Your Path → AI Scores the Outcome → The Best Rise the Ranks"
  - New **ChoosePath** section — side-by-side Guide ("I'm an Analyst") and Player ("I'm a Trader") cards with dedicated sign-up CTAs. *Correction (2026-10-05): both buttons link to plain `/sign-up`, and every sign-up becomes a Player; no flow creates or claims a Guide.*
  - Social Proof: "Predictions Tracked" / "AI-Scored Outcomes" / "Guides & Players"
  - Footer: "AI-ranked analysts. Verified track records."
- **Design System Palette** — Shifted to match logo's native colours:
  - Backgrounds deepened: `#0A0F1A` → `#080C14` (primary), `#111827` → `#0D1219` (secondary)
  - Accent shifted from teal `#2DD4BF` → mint-green `#34D399` to match logo's green glow
  - Borders softened, text-secondary nudged cooler
- **Logo Integration** — Transparent-background PNGs generated from source logo via sharp:
  - `logo-hero.png` (400w, ~47KB) — hero + auth pages
  - `logo-sidebar.png` (280w, ~25KB) — sidebar + footer + 404 page
  - Background removal via luminance + saturation thresholding with anti-aliased edges
- **Favicon Suite** — `favicon.ico`, `favicon-16.png`, `favicon-32.png`, `apple-touch-icon.png`
- **SEO Metadata** — Title: "Deepmint — AI-Ranked Analyst Track Records", updated OG/Twitter descriptions
- **In-App Copy** — Dashboard, explore, learn, leaderboard, paper portfolio, settings pages updated with AI-aware descriptions

### Added
- `apps/web/components/landing/ChoosePath.tsx` — Dual-path sign-up section (Guide vs Player)

---

## [0.4.0] — Sprint 4: Social + Polish (2026-04-07)

### Added
- **Social Router** (`packages/api/routers/social.ts`) — 11 tRPC endpoints:
  - Follow/unfollow with self-follow prevention and duplicate guards
  - `isFollowing`, `followers`, `following` (cursor-paginated), `followerCount` (Redis-first, DB fallback)
  - Social feed: claims from followed entities with cursor pagination
  - Watchlist: `addToWatchlist`, `removeFromWatchlist`, `myWatchlist`, `isWatching`
  - Email preferences: `emailPreferences`, `updateEmailPreferences` (upsert)
- **FollowButton** — Client component with optimistic follow/unfollow + count invalidation
- **WatchButton** — Toggle watch state for instruments with Eye/EyeOff icons
- **SocialFeed** — Infinite scroll feed of claims from followed entities
- **WatchlistSidebar** — Dashboard sidebar widget showing watched instruments with links and remove buttons
- **Dashboard Grid Layout** — Two-column layout (main + sidebar) with Following/All Claims tabs
- **EntityProfileHeader** — Live follower counts via tRPC, functional Follow button integration

- **Ticker Router** (`packages/api/routers/ticker.ts`) — `overview` procedure: instrument + consensus + price + top 5 guides (by EIV) + top 5 players (by Sharpe) + claim stats
- **Ticker Page Redesign** — Full layout: header with live price, large consensus signal badge with conviction meter, consensus breakdown (Recharts donut chart + stats), top entities panels, recent claims, watch button. *Correction (2026-10-05): the header price is the previous session's close, not a live price.*
- **ConsensusBreakdown** — Recharts PieChart (donut) with weighted bullish/bearish/neutral percentages, raw counts, avg target vs current, dispersion. *Correction (2026-10-05): the avg-target and dispersion panels never render, because the consensus worker never writes `avg_target_price_cents` or `target_dispersion_bps`.*
- **TopEntitiesPanel** — Ranked entity list with avatar, name, verified badge, metric value
- **Non-Mag-7 Guard** — Ticker pages for non-Mag-7 symbols show "Coming soon" state

- **Paper Router** (`packages/api/routers/paper.ts`) — 6 tRPC endpoints:
  - `createPortfolio` (max 5), `myPortfolios` with summary stats
  - `addTrade` with cash balance validation, `closeTrade` at current market price. *Correction (2026-10-05): "current market price" is `getCurrentPrice`, which returns the previous session's close; cash is checked only for buys.*
  - `portfolioDetail` with all trades + available cash, `portfolioPerformance` with equity/P&L/return bps
- **Paper Portfolio Page** — Split layout: portfolio list (create/select) + detail view
  - Positions table (open/closed), P&L tracking, equity curve (Recharts LineChart). *Correction (2026-10-05): the equity curve has two points, starting balance and current equity.*
  - NewTradeForm dialog with instrument search, side toggle, quantity input

- **Email Digest Worker** (`apps/worker/functions/digest.ts`) — Inngest cron (noon UTC weekdays): gathers new claims + outcomes from followed entities, sends via Resend. *Correction (2026-10-05): it sends to the placeholder `user+<clerkUserId>@deepmint.app`, never the user's real address, so no digest reaches a user; it skips entirely without `RESEND_API_KEY`.*
- **Email Preferences Schema** (`packages/db/schema/emailPreferences.ts`) — `digestEnabled`, `digestFrequency` per entity
- **Settings Page** — Email notification toggle (daily/weekly digest) with frequency selector. *Correction (2026-10-05): the digest worker never reads `digestFrequency`.*

- **Education Track** (`apps/web/app/(app)/learn/`) — 5 static learning modules:
  1. "What Makes a Good Trade?" — risk/reward, position sizing, Kelly criterion
  2. "Reading a Track Record" — Sharpe, Calmar, max drawdown, win rate
  3. "Why Predictions Need Horizons" — timeframe accuracy, horizon skills
  4. "The Confidence Calibration Trap" — Brier scores, overconfidence
  5. "Paper Trading Your First Portfolio" — step-by-step guide
- **ModuleCard** — Progress bar, difficulty badge, estimated time
- **ModuleContent** — Section navigation, inline content rendering, quiz system
- **useLearnProgress** hook — localStorage-based progress tracking

- **Landing Page** — Hero, How It Works, Social Proof, Footer (later overhauled in 0.4.1)
- **Entity Stats** — `entity.stats` public procedure for live claim/outcome/entity counts
- **Error Pages** — `not-found.tsx` (404), `error.tsx` (error boundary), `global-error.tsx` (root error)
- **OpenGraph / Twitter Card Metadata** — Enhanced root layout metadata with OG tags

- **CI Pipeline** (`.github/workflows/ci.yml`) — Type check, test, build on push/PR
- **Vercel Config** (`vercel.json`) — Next.js deployment settings
- **Sentry Integration** — Client, server, and edge config files for error tracking. *Correction (2026-10-05): the configs are never loaded (no `instrumentation.ts`, no `withSentryConfig`), so Sentry has never reported an error and setting `NEXT_PUBLIC_SENTRY_DSN` alone does nothing.*

### Dependencies
- `recharts` (apps/web) — Charts for consensus breakdown and equity curves
- `resend` (apps/worker) — Email delivery for digest worker
- `@sentry/nextjs` (apps/web) — Error tracking and monitoring

### Database Migrations
- Migration 0002: `email_preferences` table (entityId unique, digestEnabled, digestFrequency)

---

## [0.3.0] — Sprint 3: Scoring Engine (2026-04-04)

### Added
- **Market Data Client** (`packages/shared/src/polygon.ts`) — Full Massive.com (formerly Polygon.io) integration: `getEODPrice()`, `getHistoricalPrices()`, `getCurrentPrice()`, `getBatchEODPrices()` with `@massive.com/client-js` SDK
- **Polygon Cache** (`packages/shared/src/polygonCache.ts`) — Redis cache layer (Upstash) with 1hr historical / 5min current TTLs, graceful bypass when unconfigured. *Correction (2026-10-05): no price function has ever called it, so prices are never cached. Its only user is the regime-indicator lookup, from 0.7.0.*
- **Markout Worker** (`apps/worker/functions/markout.ts`) — Inngest cron (21:00 UTC weekdays; 17:00 EDT, 16:00 EST): resolves expired claims with entry/exit prices, return bps, direction correctness, target hit detection. *Correction (2026-10-05): it failed on every production run until 0.8.0 (`a050e58`).*
- **Scoring Package** (`packages/scoring/src/`) — 7 pure-function modules:
  - `player.ts` — Sharpe ratio, Calmar ratio, CVaR5, max drawdown, consistency score, MAE/MFE
  - `guide.ts` — Hit rate, avg return bps, z-test significance, Brier score, target precision, continuous Brier, time-decayed Brier
  - `anti-gaming.ts` — Minimum thresholds (30 trades, 90 days), kurtosis/turnover/leverage penalties
  - `consensus.ts` — Weighted consensus signal (Guide ×1.2, broker-verified ×1.5, recency decay, confidence boost)
  - `regime.ts` — Market regime detection (bull/bear/high_vol/low_vol/rotation) from VIX, S&P return, sector dispersion
  - `eiv.ts` — Regime-Aware Expected Information Value with Bayesian shrinkage
  - `utils.ts` — avg, stddev, normalCDF
  - *Correction (2026-10-05): no job calls `checkAntiGaming`, `maeAndMfe`, `calmarRatio` (Calmar is computed inline), `continuousBrierScore`, `timeDecayedBrierScore`, `computeSliceOutcome` or `formatEIVWithContext`. Anti-gaming is not applied, and `outcomes.brier_slices` is never written.*
- **Scoring Worker** (`apps/worker/functions/score.ts`) — Triggered by `markouts/completed`; computes all entity scores and upserts to DB
- **Consensus Signal Worker** (`apps/worker/functions/consensus-signal.ts`) — Computes weighted signals per Mag 7 instrument
- **Leaderboard Refresh Worker** (`apps/worker/functions/leaderboard-refresh.ts`) — Triggered by `scoring/completed`
- **Leaderboard Router** (`packages/api/routers/leaderboard.ts`) — `top` and `byTicker` endpoints
- **Consensus Router** (`packages/api/routers/consensus.ts`) — `byInstrument`, `mag7`, `history` endpoints
- **Scores Router** (`packages/api/routers/scores.ts`) — `byEntity`, `history` endpoints
- **Leaderboard Page** (`apps/web/app/(app)/leaderboard/page.tsx`) — Full UI with entity type tabs, metric filters, ranked table
- **Entity Profile Tabs** — Overview tab with EIV card + score cards, Stats tab with full metrics table
- **ConsensusSignalBadge** — BULLISH/BEARISH/NEUTRAL badge with conviction meter
- **Mag7Grid** — Dashboard widget showing consensus signals for all 7 instruments
- **brierSlices** JSONB column on outcomes table (Drizzle migration)
- **vitest env loading** — All test packages now load `.env.local` for live API testing

### Dependencies
- `@massive.com/client-js` (packages/shared) — Massive.com REST API client (formerly @polygon.io/client-js)

### Tests (105 total)
- Player scoring: 19 tests (Sharpe, Calmar, CVaR5, drawdown, consistency, MAE/MFE)
- Guide scoring: 25 tests (hit rate, avg return, z-test, Brier, target precision, continuous Brier, slice outcomes)
- Anti-gaming: 7 tests (eligibility, kurtosis, turnover, leverage)
- Consensus: 5 tests (direction, weighting, decay)
- Regime + EIV: 15 tests (detection thresholds, EIV computation, shrinkage, formatting)
- Merkle tree: 11 tests
- Polygon price: 5 tests
- Content hasher: 6 tests
- Demo source adapter: 6 tests
- LLM extractor: 6 tests (5 live HuggingFace + 1 key check)

---

## [0.2.1] — Sprint 2 Fixes + Env Remediation (2026-04-03)

### Known Issues
- ~~`CLERK_WEBHOOK_SECRET` not configured~~ — **Resolved 2026-04-03** via ngrok tunnel + Clerk Dashboard
- `UPSTASH_REDIS_REST_URL` / `UPSTASH_REDIS_REST_TOKEN` not configured — rate limiting on claim submission is bypassed (graceful degradation)
- `POLYGON_API_KEY` not configured — using hardcoded dev fallback prices; needed for Sprint 3 live scoring

### Added
- Installed **ngrok** for local Clerk webhook tunnelling
- Configured Clerk webhook endpoint (`/api/webhooks/clerk`) with signing secret — entity auto-creation on sign-up now functional
- Created `docs/CHANGELOG.md` and `docs/DEVLOG.md` for ongoing project documentation and issue tracking
- `@deepmint/db` now re-exports drizzle-orm operators (`eq`, `desc`, `and`, `or`, etc.) for consistent single-instance usage
- Rate limiter is skipped when `UPSTASH_REDIS_REST_URL` is not configured. *Correction (2026-10-05): no warning is logged.*

### Fixed
- Consolidated `drizzle-orm` imports through `@deepmint/db` re-exports to eliminate duplicate instance TypeScript errors across 7 files
- Inngest v4 API: rewrote all 3 worker functions from 3-arg (v3) to 2-arg (v4) with triggers in options object
- Inngest JSON serialization: convert `capturedAt` back to `Date` after `step.run()` deserialization in `ingest.ts`
- Worker `tsconfig.json`: fixed `rootDir` to include `functions/` and `inngest.ts`, disabled declaration emit
- R2 env var naming mismatch: `r2.ts` now reads `CLOUDFLARE_R2_*` to match `.env.local` and `.env.example`
- `SubmitClaimForm.tsx`: typed `selectedTags` state as `RationaleTag[]` instead of `string[]`

---

## [0.2.0] — Sprint 2: Claims Ledger + Ingestion Pipeline (2026-04-02)

### Added
- **Claims Router** (`packages/api/routers/claims.ts`) — 6 tRPC endpoints: `submit`, `list`, `detail`, `addNote`, `pendingReview`, `reviewClaim`
- **Claim Submission UI** (`SubmitClaimForm.tsx`) — Sheet modal with instrument search, direction, horizon, target price, confidence slider, rationale, tags
- **Claims Timeline** (`ClaimsTimeline.tsx`) — Infinite scroll with `IntersectionObserver`, cursor-based pagination
- **Claim Card** (`ClaimCard.tsx`) — Direction badges, horizon pills, entry price, expandable rationale, outcomes, notes
- **LLM Extraction** (`packages/ingestion/src/extractor.ts`) — HuggingFace Inference API (OpenAI-compatible) with Qwen/Qwen3-235B-A22B, structured JSON extraction, Mag 7 ticker validation, confidence-based routing. (Default model later changed in 0.6.0, 0.8.0 and 0.10.0.)
- **Content Hashing** (`packages/ingestion/src/hasher.ts`) — `sha256(JSON.stringify({url, text, ts}))`, where `ts` is the capture time in ISO format
- **Merkle Audit** (`packages/shared/src/merkle.ts`) — `computeClaimLeafHash()` + `buildMerkleTree()` for immutability proof
- **Snapshot Storage** (`packages/ingestion/src/r2.ts`) — Cloudflare R2 client (S3-compatible)
- **Web Capture** (`packages/ingestion/src/capture.ts`) — Playwright headless + fetch fallback. *Correction (2026-10-05): no worker has ever called capture or R2 upload, so `events.snapshot_path` is always null.*
- **Source Adapters** — Abstract `SourceAdapter` base class + `DemoSourceAdapter` with 5 hardcoded analyst reports
- **Polygon Price Helper** (`packages/shared/src/polygon.ts`) — Polygon.io API with dev fallback prices for Mag 7
- **Inngest Workers** (`apps/worker/functions/`) — 3 functions: `ingest` (weekday cron), `extract` (event-driven), `audit` (daily cron)
- **Inngest API Route** (`apps/web/app/api/inngest/route.ts`) — Next.js serve endpoint
- **Admin Review Page** (`apps/web/app/(app)/admin/review/page.tsx`) — Pending claim review with approve/reject
- **Dashboard** — "Make a Prediction" CTA + recent claims feed
- **My Claims** — Entity-filtered claims timeline with new claim button
- **Ticker Page** — Instrument details + consensus + claims timeline
- **Entity Profile Tabs** — Claims tab wired with `ClaimsTimeline`
- **Topbar** — "New Claim" button for authenticated users
- **Toast notifications** via sonner with dark theme

### Dependencies
- `@upstash/ratelimit`, `@upstash/redis` (packages/api)
- `@aws-sdk/client-s3`, `openai` (packages/ingestion)
- `playwright` (packages/ingestion, dev)
- `inngest` (apps/worker, apps/web)
- `sonner` (apps/web)
- shadcn/ui: `slider`, `textarea`, `label`

### Tests (34 total)
- Merkle tree: 11 tests (determinism, 0/1/2/3/4 leaves, odd duplication)
- Polygon price: 5 tests (fallback prices, case-insensitive, unknown ticker)
- Content hasher: 6 tests (SHA-256, determinism, sensitivity to each field)
- Demo source adapter: 6 tests (field validation, Mag 7 coverage, uniqueness)
- LLM extractor: 6 tests (5 live HuggingFace calls + 1 missing key check)

---

## [0.1.0] — Sprint 1: Foundations (2026-03-28)

### Added
- Turborepo monorepo with pnpm workspaces
- Next.js 15 (App Router) + Tailwind CSS + shadcn/ui frontend shell
- tRPC v11 with Zod validation (public, protected, admin procedures)
- Drizzle ORM with PostgreSQL 16 — 17 tables (migration `0000_medical_hammerhead.sql`) including: entities, instruments, claims, events, outcomes, notes, audit_roots, consensus_signals
- Clerk authentication. *Correction (2026-10-05): sign-in methods are set in the Clerk dashboard, not in code; Facebook and X sign-in were never configured.*
- Entity CRUD: Guide and Player profile pages with tabs
- Instrument browser with search
- Sidebar navigation + Topbar with user controls
- Database seeding with Mag 7 instruments + demo entities
- Dark-mode-only design system with teal accent
