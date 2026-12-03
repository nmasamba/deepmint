# External services and keys

For every external service and environment variable the code reads, this page lists what it powers, which files read it, what happens without it, how to get and check it, and what production has. Facts were checked against `main` at `cd63901` on 2026-10-05.

**About production status.** The production key list was last recorded on 2026-07-02 and could not be re-checked on 2026-10-05: the Vercel CLI token has expired and the Vercel connector cannot list env vars. "Last recorded" below means that 2026-07-02 status, unverified since. Two statuses were confirmed on 2026-10-05 by probing public endpoints (the Clerk webhook secret, and both Inngest keys), and are marked "probe 2026-10-05". `LLM_MODEL` and `LLM_MODEL_FALLBACK` were deleted from Vercel and the root `.env.local` on 2026-10-05.

Never write a real key value into this file, [`.env.example`](../.env.example) or any tracked file.

## At a glance

| Service | Variables | Required? | Production |
|---|---|---|---|
| Postgres (Supabase in production) | `DATABASE_URL` | Yes | Set (last recorded) |
| Clerk | `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` | Yes | Set; a Clerk **development** instance (`pk_test_` keys), per the maintainer on 2026-10-05 |
| Clerk webhook | `CLERK_WEBHOOK_SECRET` | No | Set (probe 2026-10-05) |
| Massive (formerly Polygon.io) | `POLYGON_API_KEY` | Yes | Set (last recorded) |
| Hugging Face router | `HF_API_KEY` | Yes, for extraction | Set (last recorded) |
| | `LLM_MODEL`, `LLM_MODEL_FALLBACK` | No | Deleted 2026-10-05; code defaults apply |
| Inngest | `INNGEST_WORKFLOW_INNGEST_EVENT_KEY`, `INNGEST_WORKFLOW_INNGEST_SIGNING_KEY` | Yes | Set by the Vercel integration; `/api/inngest` reports both keys (probe 2026-10-05) |
| | unprefixed `INNGEST_EVENT_KEY` | No: the prefixed keys are mapped for every client (see [Inngest](#inngest)) | Not recorded |
| Upstash Redis | `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | No, but first in the priority list | Empty (last recorded) |
| SnapTrade | `SNAPTRADE_CLIENT_ID`, `SNAPTRADE_CONSUMER_KEY` | No | Empty (last recorded) |
| Resend | `RESEND_API_KEY` | No; **inert** until code changes | Empty (last recorded) |
| Sentry | `NEXT_PUBLIC_SENTRY_DSN` | No; **inert** until code changes | Empty (last recorded) |
| Flags | `INGEST_POLYGON_NEWS`, `NEXT_PUBLIC_APP_URL` | No | Not recorded |

## Priority order

Ordered by what each step changes in the running code today.

1. **Upstash Redis.** Config only, no code change. Without it:
   - `claims.submit` has no 10-claims-per-hour limit, so a signed-in user can submit claims without bound.
   - `/api/v1` and `/api/mcp` have no per-key limit. This matters once the first `dm_live_` key is issued; production had 0 keys on 2026-08-03 and the count since is not recorded.
2. **Clerk production instance, before launch.** Production runs on a development instance. That instance allows 100 Backend API requests per 10 seconds. The admin check makes at most one (`users.getUser`) per signed-in user per minute per server instance, and none with the optional session-token claim (see [Clerk](#clerk)). Moving needs the custom domain, Google OAuth credentials and DNS, then new values for both keys and the webhook secret.
3. **Sentry: code first, then the DSN.** A DSN alone does nothing (see [Sentry](#sentry)). It ranks first among the code-blocked items because 17 Inngest functions run unattended, and their failures are visible only in Inngest run history and Vercel logs.
4. **SnapTrade: when Player broker verification launches,** and only after the gaps listed under [SnapTrade](#snaptrade) are fixed.
5. **Resend: code first.** The digest sends to placeholder addresses.

Optional at any time: set `NEXT_PUBLIC_APP_URL=https://www.deepmint.ai` (no visible effect today). Keep `INGEST_POLYGON_NEWS` unset.

---

## Database

- **Variable:** `DATABASE_URL`.
- **Powers:** every read and write. Production is Supabase; local development is the docker-compose Postgres.
- **Read by:** `packages/db/index.ts:9` (lazy client used by the app, the API and the workers), `packages/db/drizzle.config.ts:8` (drizzle-kit), `packages/db/seed.ts:5`.
- **Required:** yes, for anything that touches data.
- **If missing:** the first query throws `DATABASE_URL environment variable is not set`. `next build` still succeeds, because the client is a lazy proxy. `db:seed` throws at start.
- **Get it:** production: Supabase dashboard → project → Connect → connection string. Local: `postgresql://deepmint:deepmint@localhost:5433/deepmint`. docker-compose publishes Postgres on host port **5433**, not 5432.
- **Verify:** locally, `pnpm --filter @deepmint/db db:migrate` applies migrations 0000–0015 (drizzle-kit reads `packages/db/.env`, see [Local env files](#local-env-files)).
- **Production:** set (last recorded). Migrations 0000–0007 are applied; 0007 was applied and verified on 2026-10-05.
- **Schema changes reach Supabase by hand:**
  1. Paste the migration's SQL into the Supabase SQL editor.
  2. Insert its journal row: `INSERT INTO drizzle.__drizzle_migrations (hash, created_at) VALUES ('<sha256 hex of the .sql file>', <the migration's "when" from meta/_journal.json>);`. Add rows in order: drizzle compares only the newest row's `created_at` with each migration's `when`.
- **Never:** put the production URL in a local env file (the root `.env.local` points at local Docker), or run `db:seed` against production. The seed writes 5 fictional Guides, 3 fictional Players and 100 fake active claims into the append-only ledger. It refuses a non-local host unless `SEED_ALLOW_REMOTE` names that host exactly, so never set that variable for production.

## Clerk (auth)

**`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`**
- **Powers:** sign-in and sessions, and the route protection in `apps/web/middleware.ts`. The secret key also backs `clerkClient()`, which the tRPC context (`apps/web/app/api/trpc/[trpc]/route.ts`) uses to create a missing Player entity (self-heal) and `apps/web/lib/adminRole.ts` uses to look up the admin role for the tRPC context, the admin nav in `apps/web/app/(app)/layout.tsx` and the `/admin` gate.
- **Read by:** `@clerk/nextjs` 7.0.7 implicitly; no repo code names them.
- **Required:** yes. CI also needs both as GitHub repository secrets for the web build (`.github/workflows/ci.yml`).
- **If missing:** in a production build, Clerk middleware cannot run, so auth and every page fail. Under `next dev`, Clerk 7 instead falls back to keyless mode with temporary development keys.
- **Get it:** Clerk dashboard → API keys.
- **Production:** set, on a Clerk **development** instance (`pk_test_` keys). Sign-in methods are set in the Clerk dashboard, not in code; Facebook and X were never configured. See priority 2 for the move to a production instance.

**`CLERK_WEBHOOK_SECRET`**
- **Powers:** `POST /api/webhooks/clerk` (`apps/web/app/api/webhooks/clerk/route.ts:25`), which creates the Player entity on `user.created`, syncs its name and avatar on `user.updated` (the slug never changes), and anonymises the account on `user.deleted`, which stays ranked as "Deleted user". Those are the only events it handles.
- **Required:** no. If the webhook never fires, the tRPC self-heal creates the entity on the user's first tRPC request.
- **If missing:** every delivery gets a 500, because the route throws before checking headers.
- **Get it:** Clerk dashboard → Webhooks → add endpoint `https://www.deepmint.ai/api/webhooks/clerk`, subscribe to `user.created`, `user.updated` and `user.deleted`, copy the signing secret. Use the `www` host: the bare `deepmint.ai` answers with a 307 redirect, which Svix does not follow.
- **Verify:** `curl -X POST https://www.deepmint.ai/api/webhooks/clerk` returns `400 Missing svix headers` when the secret is set, and 500 when it is not. A real delivery logs `[clerk webhook] entity ensured` in the Vercel function logs. Locally, `apps/web/__tests__/webhooks/clerk.test.ts` signs payloads with this secret (from the root `.env.local`) and posts them to the dev server.
- **Production:** secret set (probe 2026-10-05 returned the 400). Whether an endpoint is registered in Clerk is unverified; notes from 2026-08-11 say none was, and production entities came from the self-heal.

**Optional Clerk variables**
- `NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in`, `NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up`: read implicitly by Clerk. Without them Clerk uses its hosted sign-in and sign-up pages instead of the in-app ones.
- `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL`: **not read** by Clerk 7, which reads the `*_FALLBACK_REDIRECT_URL` and `*_FORCE_REDIRECT_URL` names instead. Users still land on `/dashboard`, because middleware redirects signed-in visitors from `/` (`apps/web/middleware.ts:27-29`).

**Admin role:** set `privateMetadata.role = "admin"` on the user in the Clerk dashboard. There is no in-app way to grant it. Non-admins get a 404 on `/admin/*`.

**Optional session-token claim.** In the Clerk dashboard (Sessions → Customize session token), add `{"metadata": "{{user.private_metadata}}"}`. `resolveIsAdmin` then reads the role from every session token and never calls Clerk's backend for it. Without the claim it calls `users.getUser` once per user and caches the role for 60 seconds per server instance (the user the tRPC self-heal fetched is reused). A role change takes effect when the user's token next refreshes (about a minute) with the claim, or within 60 seconds without it. Lookup failures are logged as `[adminRole] Clerk getUser failed`.

## Market data (Massive, formerly Polygon.io)

- **Variable:** `POLYGON_API_KEY`.
- **Read by:** `packages/shared/src/polygon.ts:53` (the `@massive.com/client-js` client used for all prices and index values) and `packages/ingestion/src/sources/polygonNews.ts:39` (direct calls to `https://api.polygon.io/v2/reference/news`).
- **Powers:**
  - markout: one range of daily bars per claim gives the entry (for claims stored without one), the exit and the target-hit window (`apps/worker/functions/markoutClaim.ts`);
  - dated entry prices: rating-dated extracted claims (`packages/ingestion/src/extractor.ts`) and backfill (`apps/worker/functions/backfill.ts`);
  - paper trading, Signal Simulate fills and the ticker page price;
  - regime indicators for scoring, the leaderboard and MCP;
  - the data check that `backfill-prices` runs on newly added instruments;
  - the opt-in news lane (see [`INGEST_POLYGON_NEWS`](#flags-and-app-variables)).
- **Required:** yes, in any environment that writes to a shared database.
- **If missing:**
  - `getCurrentPrice` (mirror trades) returns hard-coded dev values for the 7 Mag-7 tickers (AAPL is 22500 cents), and any other ticker throws. `getEODPrice` and the cached `getLatestClose` throw.
  - Historical bars come back empty, and `backfill-prices` skips its check of newly added instruments.
  - No market-regime snapshot is stored: no indicator is available, so the lookup throws. The leaderboard shows no regime. The news lane returns nothing.
  - Markout writes no outcomes without a key (it gets no bars), so it never scores against dev prices.
  - A rating-dated or backfilled claim gets no entry price: `getEODPrice` throws, the claim is stored with a null entry, and markout prices it at the first close after `created_at` once a key is present. (Before wave 1 it stored the dev constant, permanently.)
- **Behaviour with a key that callers should know about:**
  - The "current price" is the **previous session's close** (previous-day aggregate first, then the snapshot's `prevDay`; the code notes the snapshot endpoint returns 403 on the current plan). If both calls fail, the lookup throws; it never invents a price. Since the next-close entry change, claims never use it; it prices mirror trades.
  - The plan has **no index data**: `I:VIX` and `I:SPX` return 403 NOT_AUTHORIZED (checked 2026-10-06). The regime's S&P 500 30-day return is therefore measured on SPY, and VIX is recorded as defaulted in every snapshot (`market_regimes.defaulted_fields`); it is never replaced by a made-up value. A plan with index data fills VIX in with no code change.
  - Every call takes the next slot in a queue spaced 12.5 s apart, sized for a 5-requests-per-minute plan, so calls started together run one after another. The queue is per process: separate serverless instances do not share it. Eight of the nine worker functions that call Polygon share one account-wide Inngest slot (`POLYGON_CONCURRENCY` in `apps/worker/inngest.ts`), so no two of their steps overlap; pages and extraction are outside it. A backfill's steps hold the slot through their model calls, so run one outside the evening jobs (16:30 to 18:30 US Eastern).
  - `getLatestClose` and `getLatestCloses` (in `@deepmint/shared`) return the latest close with its session date, memoised for 5 minutes per process, shared by concurrent callers and cached in Upstash when configured. Paper trades and valuations, Signal Simulate, the ticker page header and the daily paper-equity snapshot use them. `getCurrentPrice` and `getEODPrice` are never cached. The regime indicators are cached only with Upstash.
- **Get it:** Massive (polygon.io) dashboard → API keys.
- **Verify:** with the key exported in your shell, run `pnpm --filter @deepmint/worker exec tsx -e 'import("@deepmint/shared").then(async (m) => console.log(await m.getCurrentPrice("AAPL")))'`. It prints AAPL's previous close in cents; `22500` means the key was not read.
- **Production:** set (last recorded).

## Extraction LLM: Hugging Face router

**`HF_API_KEY`**
- **Powers:** claim extraction in `extract-claims` and in historical backfill. The OpenAI SDK points at the Hugging Face router, `https://router.huggingface.co/v1` (`packages/ingestion/src/extractor.ts:19-32`). It is not Anthropic's API and not OpenAI's. This is the only model in the system; scoring is deterministic statistics.
- **Required:** yes, for extraction.
- **If missing:** extracting any text that names a Mag-7 stock throws `HF_API_KEY environment variable is required for LLM extraction`; text that names none skips the model. `extract-claims` logs the event id as failed and retries it for 21 hours, then leaves it in `failedEventIds`, so the event keeps no claims. Ingestion still stores events.
- **Get it:** huggingface.co → Settings → Access Tokens → a fine-grained token with permission to make calls to Inference Providers. Usage is billed to that Hugging Face account.
- **Verify:**
  - With the key exported, run `pnpm --filter @deepmint/worker exec tsx -e 'import("@deepmint/ingestion").then(async (m) => console.log((await m.extractClaims("Buying AAPL, target $250 within 3 months")).model))'`. It prints the model and provider, for example `openai/gpt-oss-120b:fastest (cerebras)`.
  - With `HF_API_KEY` in the root `.env.local`, `pnpm --filter @deepmint/ingestion test` also runs the 6 live tests (real calls, up to 420 s each).
  - In production, the Inngest run logs and the Vercel function logs for `/api/inngest` show `[extractor] Answered by <model> (<provider>)` on success and `[extractor] Model <model> failed, trying next: <message>` on failure.
- **Production:** set (last recorded).

**`LLM_MODEL`, `LLM_MODEL_FALLBACK`** (`extractor.ts:418-424`)
- **Powers:** emergency overrides only. The code defaults are `openai/gpt-oss-120b:fastest` and the fallback `meta-llama/Llama-3.3-70B-Instruct:fastest`. `:fastest` lets the router pick the quickest live provider for each request.
- **If set:** an empty `LLM_MODEL` means the default, while an empty `LLM_MODEL_FALLBACK` **disables** the fallback. Pinning a provider (`model:provider`) disables the router's failover; a pinned `:groq` Llama started returning 404 on 2026-10-05.
- **Production:** deleted from Vercel and the root `.env.local` on 2026-10-05, so the defaults apply. Leave them unset.

## Inngest

**Variables:** `INNGEST_EVENT_KEY` (lets the app send events) and `INNGEST_SIGNING_KEY` (lets Inngest Cloud invoke `/api/inngest`). Both are read implicitly by inngest 4.1.0. The Vercel integration provides them as `INNGEST_WORKFLOW_INNGEST_EVENT_KEY` and `INNGEST_WORKFLOW_INNGEST_SIGNING_KEY`. `packages/api/lib/inngestEnv.ts` copies those onto the standard names when the standard names are unset. It runs before any Inngest client is built: `packages/api/trpc.ts` imports it on its first line, so it precedes the clients the claims, social and instruments routers build when they load, and `apps/worker/inngest.ts` and `apps/web/app/api/inngest/inngest-env.ts` (imported first by the route) import it too. An unprefixed `INNGEST_EVENT_KEY` is therefore not needed.

- **Powers:** all 17 worker functions, served by the Next.js app at `/api/inngest`; there is no separate worker service. That covers 9 crons (ingest, markout, market regime, broker sync, consensus, influence, paper equity, Merkle audit, daily digest) and the event chain behind extraction, scoring, consensus and influence.
- **Required:** yes, in production.
- **If missing:** the SDK runs in cloud mode unless `INNGEST_DEV` is set. In cloud mode `send()` throws without an event key, and `/api/inngest` cannot verify Inngest's requests without the signing key, so no function runs.
- **Before wave 1** the tRPC routers' clients never saw the mapping, so with only the prefixed keys their `claims/created` and `social/followed` sends would have failed silently, and a stale compiled `apps/worker/inngest.js` without it shadowed `inngest.ts` in the production bundle. Both are fixed; whether production ever lacked an unprefixed `INNGEST_EVENT_KEY` was not recorded.
- **Get it:** Vercel → Integrations → Inngest (keys arrive prefixed), or Inngest dashboard → Production → event key and signing key.
- **Sync after a deploy:** the Vercel integration's sync calls the deployment's `*.vercel.app` URL, and Vercel Authentication (Deployment Protection, on for every URL but the custom domains) redirects it to a login page, so it never registers anything (seen after #19 and #20, 2026-11-25: nothing called `/api/inngest` until a manual sync; on 2026-12-02 that URL answered 302 and `www` 200). The `Inngest sync` GitHub workflow now runs `curl -sS -X PUT https://www.deepmint.ai/api/inngest --fail-with-body` on each successful production deployment Vercel reports to GitHub; run it from the Actions tab, or the command itself, to sync by hand. The workflow fails if the answer is not `Successfully registered`. It needs no Inngest login and answers `Successfully registered`; `modified` is `true` even when nothing changed, so it proves nothing. Until the first such sync on 2026-11-25, the market-regime job (added in October) had never stored a row in production; it stored its first that night.
- **Verify:**
  - `curl https://www.deepmint.ai/api/inngest` returned `"has_event_key":true,"has_signing_key":true,"function_count":15,"mode":"cloud"` on 2026-10-05 (16 functions since the market-regime job, 17 since `notify-followers-new-claim`, 18 since `paper-equity-snapshot`, 17 again since `leaderboard-refresh` was deleted).
  - For the routers, follow and then unfollow any profile, and look for a `social/followed` event in the Inngest dashboard's event list. Do not test with a claim: claims are append-only.
- **Production:** app `deepmint`, keys from the Vercel integration, synced by hand (above) on 2026-11-25, and by the `Inngest sync` workflow after each production deploy once it is merged. The route sets `maxDuration = 300`.

**`INNGEST_DEV` (local only).** This setup is derived from the SDK's behaviour; nothing in the repo exercises it.
1. Put `INNGEST_DEV=1` in `apps/web/.env.local`.
2. Run `npx inngest-cli@latest dev -u http://localhost:3000/api/inngest` next to the web dev server. Its UI at `http://localhost:8288` can invoke crons by hand.
3. The backfill CLI reads no env file: `INNGEST_DEV=1 pnpm --filter @deepmint/worker backfill ./archive.json` (the path is relative to `apps/worker`).

`INNGEST_API_KEY`, which older DEVLOG entries mention, does not exist.

## Upstash Redis

- **Variables:** `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`.
- **Read by** five places. Each one turns into a no-op when either variable is unset:

  | File | What it does with Upstash |
  |---|---|
  | `apps/web/app/api/v1/lib/rateLimit.ts:16-17` | Per-API-key sliding window of the key's `rate_limit` per minute (default 60). Covers `/api/v1` and `/api/mcp`, which share `authenticateRequest`. |
  | `packages/api/routers/claims.ts:28-29` | `claims.submit`: 10 claims per hour per entity, MCP `submit_claim` included. |
  | `packages/api/routers/broker.ts:25-26` | `broker.syncTrades`: 1 per hour per entity. |
  | `packages/api/routers/social.ts:20-21` | Follower-count cache. A cache, not a limit. |
  | `packages/shared/src/polygonCache.ts` | 1-hour cache of the regime indicators and 5-minute cache of the latest closes (`getLatestClose`), which every instance shares. Claim, mirror and markout prices are never cached. |

- **Required:** no. Priority 1 explains why to set it anyway.
- **If missing:** no rate limits anywhere, and follower counts come from the database each time. The regime no longer depends on it: it is a stored daily snapshot.
- **Headers prove nothing.** `/api/v1` sends `X-RateLimit-*` headers on every authenticated response, with or without Upstash (`remaining` equals the limit when it is off).
- **Fixed in wave 9:** `@deepmint/shared` did not declare `@upstash/redis`, so outside the Next build the Polygon cache switched itself off without an error, and inside it every read missed, because the client had already parsed the JSON that `getCached` parses.
- **Locally:** `docker compose up -d` serves the same API in front of its Redis (`hiett/serverless-redis-http`). Set `UPSTASH_REDIS_REST_URL=http://localhost:8079` and `UPSTASH_REDIS_REST_TOKEN=deepmint` to use it. It has no `/ping` path, so the first check below works only against Upstash.
- **Get it:** console.upstash.com → create a Redis database → REST API → URL and token. The code reads only these two names; if a marketplace integration injects other names, add these two as well.
- **Verify:**
  - Credentials: `curl -s "$UPSTASH_REDIS_REST_URL/ping" -H "Authorization: Bearer $UPSTASH_REDIS_REST_TOKEN"` returns `{"result":"PONG"}`.
  - After a redeploy: call an `/api/v1` endpoint twice with a `dm_live_` key. With Upstash live, `X-RateLimit-Remaining` falls with each call (59, then 58 for a 60/min key); without it, it stays at the limit.
  - In the Upstash data browser, `price:current:<ticker>` appears after a ticker page view, and `regime:indicators:v2` after a scoring run or the market-regime job that had to compute the day's regime.
- **Production:** empty (last recorded).

## SnapTrade

- **Variables:** `SNAPTRADE_CLIENT_ID`, `SNAPTRADE_CONSUMER_KEY`.
- **Powers:** read-only broker linking for Players (Settings → Broker verification, through `broker.initLink`, `completeLink`, `syncTrades` and `disconnect`) and the `broker-sync` cron (18:00 US Eastern, Mon–Fri). The cron imports trades into `player_trades`.
- **Read by:** `packages/api/lib/snaptrade.ts:17-18`.
- **If missing:** the client is null. `broker.initLink` throws `PRECONDITION_FAILED`, Settings shows "Broker verification is not configured on this deployment", and `broker-sync` returns `snaptrade-not-configured`.
- **What a key actually turns on.** Linking stores every account the user connected. "Verified" takes at least one imported trade in a tracked stock on any of them, and a sync failure or a disconnect withdraws it. It earns a badge and ×1.5 consensus weight on the Player's live claims, and nothing else: synced trades are never compared with claims and affect no score or rank. Settings and the landing page say so.
- **Fix these before enabling it:**
  - The per-user SnapTrade `userSecret` is stored in plaintext in `broker_links.metadata`.
  - A sync error that outlasts a run's retries leaves the link in `error`: the cron skips it and the Player must reconnect by hand.
  - `initLink` passes no redirect URL, so the return to `/settings?snaptrade_success=true` depends on the SnapTrade dashboard's settings.
  - None of this has run against SnapTrade: linking and sync were tested with a stand-in for the SDK, so run a sandbox account through it first.
- **Get it:** SnapTrade dashboard → API keys (client ID and consumer key).
- **Verify:** Settings shows the connect flow instead of "not configured", the next `broker-sync` run returns sync counts instead of `snaptrade-not-configured`, and a sandbox account with a trade in a tracked stock goes from "Not verified yet" to Verified.
- **Production:** empty (last recorded).

## Resend

- **Variable:** `RESEND_API_KEY`.
- **Powers:** the `daily-digest` cron (08:00 US Eastern, Mon–Fri). It emails each follower a plain-text summary of new claims and outcomes from the last 24 hours.
- **Read by:** `apps/worker/functions/digest.ts:26`.
- **If missing:** the run returns `{ skipped: true, reason: "RESEND_API_KEY not set" }`.
- **Inert even with a key** (`digest.ts:156-166`):
  - It never looks up a user's email. It sends from `digest@deepmint.app` to the placeholder `user+<clerkUserId>@deepmint.app`, with links to `https://deepmint.app`.
  - Resend rejects unverified sender domains, and the recipients are not real mailboxes.
  - resend 6 returns errors instead of throwing, so the run's `sent` count includes rejected sends.
  - The Settings "Weekly" option is saved but never read.
  - Code needed first: the real address from Clerk, a sender on a verified domain, and links to `www.deepmint.ai`.
- **Get it:** resend.com → API Keys, and Domains → verify a sending domain through DNS.
- **Verify (after the code fix):** check delivery in the Resend dashboard's Emails list; do not trust `sent`.
- **Production:** empty (last recorded).

## Sentry

- **`NEXT_PUBLIC_SENTRY_DSN`** is read by `apps/web/sentry.client.config.ts`, `sentry.server.config.ts` and `sentry.edge.config.ts`. Each calls `Sentry.init` with `enabled: !!DSN` and `tracesSampleRate: 0.1`.
- **Inert:**
  - Nothing loads those files. There is no `apps/web/instrumentation.ts` or `instrumentation-client.ts`, and `next.config.ts` is not wrapped in `withSentryConfig`.
  - `app/error.tsx` and `app/global-error.tsx` report nothing.
  - **Setting the DSN does nothing.**
- **`SENTRY_AUTH_TOKEN`** is read by nothing. Only `withSentryConfig`'s source-map upload would use it.
- **To enable (code):**
  1. Add `instrumentation.ts`, whose `register()` imports the server or edge config depending on the runtime.
  2. Add `instrumentation-client.ts`, or wrap the config with `withSentryConfig`.
  3. Report request errors, for example with an `onRequestError` export.
  4. Then set the DSN.
- **Get it:** sentry.io → new Next.js project → Client Keys (DSN).
- **Verify (only after the code exists):** throw a test error and confirm it appears under Issues.
- **Production:** empty (last recorded).

## Flags and app variables

| Variable | Read at | Effect | Production |
|---|---|---|---|
| `INGEST_POLYGON_NEWS` | `apps/worker/functions/ingest.ts:45` | Only `"1"` adds the Wall Street ratings lane (Polygon news, 7 tickers, up to 50 articles each, every weekday 16:30 US Eastern). Parked on purpose: a live run of 210 articles gave 0 attributed ratings ([DEVLOG](DEVLOG.md), 2026-08-03). | Not recorded; keep unset |
| `NEXT_PUBLIC_APP_URL` | `apps/web/app/layout.tsx:22` | `metadataBase`, default `https://www.deepmint.ai`. No metadata field uses a relative URL today, so it has no visible effect. Set it to `https://www.deepmint.ai` before adding OG images or canonical URLs. An empty value throws (`new URL("")`). Inlined at build time. | Not recorded |
| `VERCEL_URL` | `apps/web/components/providers/TRPCProvider.tsx:11` | Set by Vercel. The server-side tRPC base URL; `http://localhost:3000` without it. | Automatic |
| `NODE_ENV` | `apps/web/next.config.ts:7` | Set by Next. `development` disables the service worker. | Automatic |

The RSS lane has no variable. It reads Guides with `is_allowlisted = true` and a non-null `source_url`; an admin sets both per Guide at `/admin/guides`.

## Test-only variables

These are read from the **root** `.env.local` by `apps/web/vitest.config.ts`.

- **`TEST_API_KEY`**: a `dm_live_` key. Without it the web suite's 67 tests in 6 files skip. The 11 Clerk webhook tests also need `CLERK_WEBHOOK_SECRET`. One MCP test also needs `TEST_MCP_WRITES=1`, because it writes a claim that cannot be deleted.
  - Mint it at `/admin/api-keys` as an admin, in the database used by the server under test. The default read scopes are enough.
  - Admins are the only people who can mint keys; the UI offers the 3 read scopes and `claims:write` for an agent.
- **`TEST_BASE_URL`**: default `http://localhost:3000`. The server must be running.
- **`TEST_ENTITY_SLUG`**: default `demo-guide`, which no seed creates. Use a seeded slug such as `sarah-chen`.

## Names that nothing reads

These appear in older templates or docs; setting them has no effect.

- `REDIS_URL`. All Redis access is Upstash REST, through the compose proxy locally. (`mcp-handler` reads it only for its SSE transport, which this app never reaches.)
- `SENTRY_AUTH_TOKEN`.
- `CLOUDFLARE_R2_*`. The snapshot code that read them never ran, and wave 10 deleted it.
- `NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL`, `NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL`.
- `INNGEST_API_KEY`.

## Local env files

No tool reads a root `.env`.

| Tool | Reads |
|---|---|
| `pnpm --filter @deepmint/web dev` (Next.js and the Inngest functions it serves) | `apps/web/.env.local` and the other `apps/web/.env*` files, not the repo root |
| drizzle-kit (`db:migrate`, `db:generate`, `db:push`, `db:studio`) | `packages/db/.env` (not `.env.local`), or the shell |
| vitest in web, api, ingestion, scoring and shared | the root `.env.local`; write values unquoted, empty values are skipped |
| `db:seed`, the backfill CLI, the `tsx -e` checks above | the shell only |

Under root `pnpm dev` and `pnpm test` (turbo), shell-exported variables reach the tasks: `turbo.json` uses loose env mode. Tests are never cached, and the `.env.local` files are part of every other task's cache key.

## How to add a key to production (Vercel)

Project `deepmint-web-7ald`, team `nmasambas-projects`. Production builds `apps/web` from `main`.

```bash
vercel whoami   # the token had expired on 2026-10-05; if this fails: vercel login
vercel link     # once per checkout; writes the gitignored .vercel/project.json
# NOTE: use echo (trailing newline). printf without \n sets an EMPTY value.
echo 'VALUE' | vercel env add VAR_NAME production --force
```

Repeat for each variable, then redeploy, because env changes reach only new deployments. `NEXT_PUBLIC_*` values are inlined at build time, and several clients read their keys once when the module loads. Redeploy either from the Vercel dashboard (Deployments → latest production → Redeploy) or with an empty commit:

```bash
git commit --allow-empty -m "chore: redeploy for <keys>" && git push
```

Production values are stored as sensitive, so `vercel env pull` cannot read them back (it returns `[SENSITIVE]`, per the 2026-08-03 DEVLOG entry). Confirm instead from the CLI output: the "Overrode Environment Variable" success message, plus the `> Removed trailing newline from stdin input` line, which shows a non-empty value arrived. Then run the service's own **Verify** step above.

For local work, put the value in `apps/web/.env.local` (dev server), and in the root `.env.local` only if a test needs it. Use the `www.deepmint.ai` host in any webhook URL.
