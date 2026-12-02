# Deepmint

**Market calls, recorded before the fact and scored against real prices after it.**

## What is Deepmint?

Deepmint keeps score of stock-market predictions.

When someone makes a call such as "Nvidia will be higher in 3 months", Deepmint stores it as a **claim**: which stock, which direction, for how long, and the stock's most recent closing price. Deepmint never edits the claim afterwards. When the 3 months are up, it looks up the real closing price, works out whether the call was right and how much it would have gained or lost, and adds that result to the author's track record.

Over many claims this builds a scorecard: how often someone is right, how much their calls return, and where they rank against everyone else. Deepmint also combines everyone's recent calls on a stock into a weighted **consensus**.

Today Deepmint covers seven large US technology stocks, the "Magnificent 7": Apple, Microsoft, Alphabet, Amazon, Nvidia, Meta and Tesla. That is a deliberate choice: more stocks will follow, but only once the core product has matured. [What's live today](#whats-live-today) has the details.

**Where to find it:** the app is live, ahead of its public launch, at [www.deepmint.ai](https://www.deepmint.ai). Sign up there, then log a call with **New Claim**, in the top bar or on the dashboard. Ticker pages, Learn and claim pages are public; everything else needs an account.

## Who is it for?

| Who | What they can do today |
|---|---|
| **Guides**: analysts and research firms | Their calls are collected for them. Deepmint reads their published posts, or an archive of past posts, and an AI model extracts the calls. A Guide needs no account. An analyst can also apply from Settings, where the landing page's "Apply as a Guide" leads: an admin approves them as a Guide, or makes the Guide profile Deepmint already built for them their account. |
| **Players**: everyone who signs up | Log your own claims in the web app. They are checked against real prices by the same rules as Guides' claims. You appear on the leaderboard next to the Guides. You can also run practice ("paper") portfolios with virtual money. |
| **Followers** | This is not a separate account type. Any Player can follow Guides and other Players, read their claims in a "Following" feed, keep a watchlist of stocks, and use "Mirror Signals" to copy someone's calls into a paper portfolio. A mirror copies a call when it goes live, if the call is dated within the last 48 hours: an old rating or a late approval is not copied, and neither is a backfill or a neutral call. |
| **Admins** | Admin rights are granted by the maintainer in Clerk. Admins approve or reject claims held for review and Guide applications, switch Guides' feeds on, manage the list of stocks, issue API keys and delete accounts. |
| **Developers and AI agents** | Read scores, consensus and leaderboards through a REST API, using a key issued by an admin. AI agents can use the same data through the MCP server at `/api/mcp`, with the same kind of key. |

## Why does it exist?

Market predictions are everywhere: TV, newsletters, social media, bank research notes. Almost nobody keeps score. Calls are vague about timing, wrong ones are quietly forgotten, and right ones get repeated. You cannot tell skill from luck or from selective memory.

Deepmint's answer:

- **Record it before the outcome.** A claim is stored with its date before anyone knows how it turns out, and its scored move starts at the first market close after it was made. The exceptions are backfilled history (past posts loaded from an archive, dated to when they were published) and analyst ratings, which are dated to the day the rating was issued.
- **Never rewrite it.** Claims are append-only. The only change allowed is an admin approving or rejecting a claim that was held for review. Database triggers enforce this, for events, notes and outcomes too.
- **Put a deadline on every call.** Every claim has a horizon between 1 day and 1 year, so "eventually" does not count.
- **Use real prices and plain statistics.** Results come from end-of-day closing prices (Polygon), and scores are ordinary statistics such as hit rate, average return and the Sharpe ratio. No AI is involved in scoring. The only AI in Deepmint is the model that reads text to pull out claims.

## How does it work?

```mermaid
flowchart TD
  P["Player logs a claim in the web app"] --> A
  G["Guide posts collected from feeds or an archive"] --> L["AI model extracts claims and checks the evidence"]
  L -->|"confident, horizon quoted"| A["Active claim"]
  L -->|"not sure"| R["Admin review queue"]
  R -->|"approve"| A
  R -->|"reject"| X["Rejected, kept on record"]
  A -->|"horizon ends"| M["Markout: compare with the closing price"]
  M --> S["Scoring: hit rate, returns, EIV"]
  S --> B["Leaderboard"]
  S --> C["Consensus for each stock"]
```

1. **A claim is captured.**
   - **Players** use the claim form. They pick a stock, a direction (long = up, short = down, neutral = roughly flat), a horizon and a confidence from 0 to 100 (the slider starts at 50 and is always sent), and can add a target price, a written rationale and tags. The claim goes live at once. Its entry price is the **closing price of the first trading session after it was made**: the same day's close if it was logged before 16:00 ET on a trading day, otherwise the next session's. It is set when the claim is checked, so nothing that had already moved when the claim was made counts.
   - **Guides**: every weekday a job reads new posts from the Guide feeds an operator has switched on, taking only posts published in the last 7 days: older posts are left to a backfill, which dates their claims as published. If enabled, it also reads a news feed of Wall Street analyst ratings; that feed is off by default. An operator can also load an archive of a Guide's past posts (a "backfill"). Each post is stored with a fingerprint (a hash of its link, text and publication date), so a post seen again is skipped. A feed item with no date is fingerprinted without one, so it is stored once, dated when first seen.
2. **An AI model reads Guide posts.** A large language model (open models served through Hugging Face) pulls out each call: which of the 7 stocks, which direction, which horizon and any target price. It keeps a supporting quote and the stated horizon only if they appear word for word in the post. Posts that name none of the 7 companies are skipped without calling the model.
3. **Uncertain claims wait for a person.** An extracted claim goes live only if all of these hold:
   - the model is at least 80% confident;
   - the verified quote states exactly that horizon, for example "3 months";
   - for a Wall Street rating, the firm that issued it is named.

   Otherwise the claim waits in an admin review queue, where an admin approves or rejects it. A repeat of an existing call (same author, stock, direction, horizon and day) is skipped.
4. **The horizon runs out.** A claim "matures" once its horizon has passed.
5. **Markout.** Every weekday evening a job takes each matured active claim and looks up the closing price on its end date. It records the **outcome**:
   - the return, in basis points (a neutral call takes no position, so its return is 0 and it counts only toward hit rate);
   - whether the direction was right (a neutral call is right if the price moved 2% or less either way);
   - whether the target price was reached.
6. **Scoring.** Straight after the markout, each author's statistics are recalculated from their outcomes. Everyone gets a hit rate, an average return and an EIV score. Guides also get calibration and significance measures, and how often their price targets are reached. Players also get risk measures such as the Sharpe ratio and maximum drawdown, worked out from a daily book: each claim is held from its entry close to its exit close and marked at every close in between, which takes at most one Polygon request per stock.
7. **Leaderboard and consensus.** The leaderboard ranks authors by the new scores. For each stock, Deepmint recalculates the consensus: a weighted vote (bullish, bearish or neutral) of the active claims whose horizon has not yet passed, plus the average of their price targets and how widely those targets spread. Claims count for more when their author has a higher EIV, is a Guide or is a broker-verified Player, when they are newer and when their confidence is higher.
8. **Nightly fingerprint.** Every night a job hashes the claims recorded the previous day, whatever date they carry, into a single Merkle root and stores it in the database. Signed-in users can read every root at `/audit`, and each claim's page shows its proof against its day's root, which the browser checks. The roots are not anchored outside the database.

## When do things happen?

The jobs tied to the US market run on US Eastern time (`TZ=America/New_York` in the cron), so they keep the same place relative to the 16:00 close all year. In UTC they run an hour later in winter: Eastern time is UTC−4 (EDT) until 2026-11-01 and UTC−5 (EST) from then until 2027-03-14. Only the Merkle audit runs on UTC, because it fingerprints a UTC day.

| Job | What it does | Eastern | UTC (EDT / EST) | Days |
|---|---|---|---|---|
| Paper equity | Records each paper portfolio's value at the previous session's close, for its equity curve | 07:00 | 11:00 / 12:00 | Tue–Sat |
| Daily digest | Emails a summary of followed activity (not delivered today; see below) | 08:00 | 12:00 / 13:00 | Mon–Fri |
| Ingest | Collects new Guide posts, then hands them to extraction | 16:30 | 20:30 / 21:30 | Mon–Fri |
| Markout | Checks matured claims against closing prices | 17:00 | 21:00 / 22:00 | Mon–Fri |
| Market regime | Records the day's market conditions (S&P 500 trend, VIX, sector spread) for the leaderboard | 17:30 | 21:30 / 22:30 | Mon–Fri |
| Broker sync | Imports trades from linked brokerage accounts | 18:00 | 22:00 / 23:00 | Mon–Fri |
| Consensus and influence | Recalculates each ticker's consensus and each Guide's influence, so a claim's decay and expiry count even when none matures | 18:30 | 22:30 / 23:30 | Every day |
| Merkle audit | Fingerprints the claims recorded on the previous UTC day | 18:00 / 17:00 | 22:00 | Every day |

Other jobs run in a chain rather than on a clock:

- Extraction runs right after ingest, but only when ingest found new posts. Posts that fail are retried after 1, 4 and 16 hours, and their claims keep the date the post was stored.
- Scoring runs after the markout (or a backfill), but only if it wrote at least one outcome. Consensus and influence are recalculated after scoring too, as well as on their daily schedule.

**Horizons.** Every claim uses one of six horizons:

| Horizon | Days | Label in the app |
|---|---|---|
| 1 day | 1 | 1D |
| 1 week | 7 | 1W |
| 1 month | 30 | 1M |
| 3 months | 90 | 3M |
| 6 months | 180 | 6M |
| 1 year | 365 | 1Y |

A claim's end date is its entry date plus the horizon in calendar days. (For older claims stored with an entry price, and for dated or backfilled claims, it is the creation date plus the horizon.) If the end date is a weekend or a market holiday, the next trading session's close is used. A session counts only once it has closed: from 16:30 ET on its date.

## Where does it run?

| Piece | Where | Who can use it |
|---|---|---|
| Web app | [www.deepmint.ai](https://www.deepmint.ai), hosted on Vercel. `deepmint.ai` redirects to `www`. | The landing, sign-in, sign-up and offline pages, ticker pages, Learn and claim pages (and the app manifest) are public. Every other page, including the leaderboard and profiles, needs an account. |
| REST API | `https://www.deepmint.ai/api/v1`: `GET /entities/{slug}/scores`, `GET /instruments/{ticker}/consensus`, `GET /leaderboard?metric=…`, plus the spec at `/openapi.json` | The three data endpoints need an API key (`Authorization: Bearer dm_live_…`), and only admins can create keys. The spec needs no key; signed-in users can also browse it at `/docs/api`. |
| AI-agent server (MCP) | `/api/mcp` | AI agents with an admin-issued API key. Each tool checks its own scope: `consensus:read` for regime and consensus, `leaderboard:read` for the leaderboard, `scores:read` for a track record (profile, scores, and claims with outcomes). Instrument search needs only a valid key. The write tools (`submit_claim`, `add_note`) need `claims:write` and a key bound to an agent. An agent is a Player of its own, marked "AI agent" on its profile, so its claims are scored like anyone's and never land on the admin who minted the key. |
| App API (tRPC) | `/api/trpc` | Used by the web app itself. Ticker, claim and market reads answer without sign-in; leaderboard and profile reads need a signed-in user. |
| Background jobs | 17 Inngest functions, served by the web app at `/api/inngest`. Inngest Cloud calls them on schedule. There is no separate worker server. | Run automatically |
| Database | PostgreSQL on Supabase | Operators only |
| Outside services | Clerk (sign-in), Polygon (end-of-day stock prices), Hugging Face router (the extraction model) | — |

## What's live today?

Deepmint is a **pre-launch MVP**. As of 2026-10-05:

- **Site.** The app runs at [www.deepmint.ai](https://www.deepmint.ai). Its "live stats" section is hidden until launch.
- **Sign-in.** Production uses a Clerk *development* instance. When checked on 2026-10-05 it offered Google, Apple, and username plus password. Facebook and X sign-in are not configured.
- **Stocks: Mag-7 only, by design.**
  - Deepmint stays with the Mag 7 until its core features have matured. Covering more stocks is planned for after that, not before.
  - The seven Mag-7 stocks were added to production on 2026-08-11.
  - Extraction accepts only those 7 tickers (AAPL, MSFT, GOOGL, AMZN, NVDA, META, TSLA). Stock pages render only for them; any other symbol shows "Coming soon".
  - Groundwork for more stocks already exists but is dormant. An admin button can add 50 S&P 500 stocks, but claims, search, paper trades and consensus accept only `COVERED_TICKERS` in `@deepmint/shared` (the Mag 7), and ticker pages, ingestion and MCP only `MAG7_TICKERS`, so stocks it adds stay out of every surface until both lists widen. There is no record of whether the button has been used in production.
- **Keys.** Production key status was last recorded on 2026-07-02 in [docs/EXTERNAL_KEYS.md](docs/EXTERNAL_KEYS.md); it could not be re-checked on 2026-10-05. At that time the database, Clerk, Polygon, Hugging Face and Inngest keys were set, and Upstash, Sentry, R2, SnapTrade and Resend were empty.

**What works:**

- signing up, and logging your own claims;
- extracting claims from Guide posts, with the evidence check and admin review;
- the daily markout, scoring and consensus;
- the leaderboard by Hit Rate, Sharpe, EIV and Avg Return, for anyone with at least 10 scored outcomes (on Sharpe and Avg Return, 10 that took a position);
- Guide and Player profiles;
- claim cards with each claim's result, and a page for each claim with its source, result and notes;
- following, watchlists and in-app notifications;
- paper portfolios;
- the Learn modules;
- the REST API, with admin-issued keys.

**Main limitations:**

- **Leaderboard.**
  - The market-conditions badge is a once-a-day snapshot. The current Polygon plan has no index data, so VIX is recorded as unavailable and the badge says "partial data"; the S&P 500 trend comes from the SPY fund instead of the index.
- **Daily ingestion.** The daily Guide collection does nothing until an admin switches on a Guide's feed at `/admin/guides` or an operator enables the Wall Street ratings feed (off by default). Whether any feed is switched on in production is not recorded.
- **Not working yet:** Daily digest emails. They are addressed to a placeholder, and Resend was last recorded as not configured.
- **Rate limits.** Rate limits need Upstash, which was last recorded as not configured.
- **Error tracking.** Error tracking (Sentry) is not wired into the app. Setting its key alone does not turn it on.
- **Snapshots.** Deepmint keeps a source post's text, not a snapshot of the page it came from.
- **Audit.** The roots are listed at `/audit` for signed-in users and each claim page shows its proof, but nothing anchors the roots outside the database yet. Claims stored with an earlier date before the version 2 audit shipped (PR #17), such as backfilled history, are in no root. Roots from before PR #17 (leaf version 1) cover fewer fields, and a claim page shows no proof when such a root cannot be rebuilt from the ledger.
- **Missing features.** There is no way to request a new stock.

The full list is in [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md).

## Glossary

| Term | Meaning |
|---|---|
| **Claim** | A dated call on one stock: a direction (long, short or neutral), a horizon, and an optional target price and confidence. |
| **Horizon** | How long a claim runs before it is checked: 1 day, 1 week, 1 month, 3 months, 6 months or 1 year. |
| **Entry price** | The closing price a claim is measured from. For a claim logged now it is the close of the first trading session after it was made, set at markout and recorded on the outcome. For dated or backfilled claims it is the close on that date. Self-logged claims made before the next-close change shipped keep the previous-day close they were stored with. |
| **Markout** | Checking a claim against the market when its horizon ends, using that day's closing price. Each claim gets one **outcome**: its return, whether the direction was right, and whether the target was reached. |
| **Hit rate** | The share of an author's checked claims whose direction was right. |
| **Basis points (bps)** | Hundredths of a percent: 100 bps = 1%. Returns are stored in basis points. |
| **EIV** | Deepmint's 0–100 "edge" score. It combines how far the hit rate is above 50%, the average return, calibration (Guides only), and a discount for small samples. It is 0 when the hit rate is 50% or lower, or when the average return is zero or negative. It stands for Expected Information Value. |
| **Consensus** | For each stock, stored as one row per day: the weighted share of bullish, bearish and neutral active claims whose horizon has not passed, an overall direction, a 0–1 conviction, and the average price target with its dispersion. |
| **Guide** | An analyst or firm whose published calls Deepmint collects. Guides are created by the ingestion pipeline and when an admin approves a user's Guide application (and, with fictional data, by the local seed script). An approval can link the user's account to the Guide already ingested for them. |
| **Player** | Anyone who signs up. Every account starts as a Player. |

## For developers

### Stack

| Area | Technology |
|---|---|
| Monorepo | pnpm 10.32.1 workspaces, Turborepo 2 |
| Web | Next.js 15 (App Router), React 19, Tailwind CSS 4, shadcn/ui components, Serwist (PWA) |
| API | tRPC v11 (16 routers, 72 procedures), REST `/api/v1`, MCP via `mcp-handler` |
| Database | PostgreSQL (16 in Docker locally, Supabase in production) with Drizzle ORM 0.41 |
| Background jobs | Inngest 4 (17 functions) |
| Auth | Clerk (`@clerk/nextjs` 7) |
| Market data | Polygon.io through `@massive.com/client-js` (US stock endpoints only) |
| Extraction LLM | OpenAI SDK pointed at the Hugging Face router: `openai/gpt-oss-120b:fastest`, with fallback `meta-llama/Llama-3.3-70B-Instruct:fastest` |
| Optional services | Upstash Redis (rate limits, three small caches), Resend (email), SnapTrade (broker linking) |
| Tests | Vitest |

### Repo map

```
apps/
  web/         Next.js app: pages, /api/trpc, /api/v1, /api/mcp, Clerk webhook, /api/inngest
  worker/      The 17 Inngest functions (served by apps/web) and the backfill CLI
packages/
  api/         tRPC routers
  db/          Drizzle schema, migrations (drizzle/0000–0015), seed scripts
  ingestion/   Feed adapters, LLM extractor, content hashing
  scoring/     Pure scoring functions: hit rate, Brier, Sharpe, EIV, consensus, regime
  shared/      Polygon price client, Merkle tree, constants (Mag-7 list, horizons)
tooling/
  tsconfig/    Shared TypeScript configs
  eslint/      Shared ESLint flat config, used by apps/web
docs/          Project docs (see Documentation below)
```

### Local setup

You need Node 22 (`package.json` asks for 20 or later; CI uses 22), pnpm 10.32.1, Docker, and a Clerk application of your own. A Clerk development instance gives you a `pk_test_` / `sk_test_` key pair.

**1. Install and start the database**

```bash
corepack enable          # uses the pnpm version pinned in package.json
pnpm install
docker compose up -d
```

This starts Postgres 16 on **localhost:5433**; the user, password and database are all `deepmint`. It also starts Redis 7 on port 6379 and, on port 8079, a proxy that gives it Upstash's REST API, the only one the app speaks. Nothing uses them until you set the two Upstash variables below.

**2. Create the env files**

No tool reads a root `.env`, so do **not** run `cp .env.example .env`. [`.env.example`](.env.example) is a template of the variables the code reads, grouped by service, with what each one does. Copy the lines you need into these files:

| File | Read by | What to put in it |
|---|---|---|
| `apps/web/.env.local` | The Next.js dev server, and the Inngest functions it serves | `DATABASE_URL`, the Clerk keys, `INNGEST_DEV=1`, and optionally `POLYGON_API_KEY` and `HF_API_KEY` |
| `packages/db/.env` | drizzle-kit (`db:migrate`, `db:generate`, `db:push`, `db:studio`). It reads `.env`, not `.env.local`. | `DATABASE_URL` |
| Root `.env.local` | Vitest, in every package | Only what tests need (see [Tests](#tests)) |
| None (shell only) | `db:seed` and the backfill CLI | Pass the variables on the command line, as shown below |

**Prefer one file?** Keep everything in the root `.env.local` and link it into the other two places. Both loaders read the files normally, so symlinks work:

```bash
ln -s ../../.env.local apps/web/.env.local
ln -s ../../.env.local packages/db/.env
```

A minimal `apps/web/.env.local`:

```dotenv
DATABASE_URL=postgresql://deepmint:deepmint@localhost:5433/deepmint
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
INNGEST_DEV=1
```

What happens when an optional key is missing:

| Variable | Effect when unset |
|---|---|
| `POLYGON_API_KEY` | The Mag-7 get fixed dev "current" prices and any other ticker fails. Dated entry prices are left empty rather than faked, and markout writes no outcomes. No market-regime snapshot is stored. New instruments added by an admin are not checked. |
| `HF_API_KEY` | Every extraction throws, so posts never get claims. |
| `UPSTASH_REDIS_REST_URL` / `_TOKEN` | No rate limits, no follower-count cache, and no shared cache of the latest closes (5 minutes) or regime indicators (1 hour). To test them locally, set `http://localhost:8079` and `deepmint`, the compose proxy. |
| `CLERK_WEBHOOK_SECRET` | Not needed locally. Your Player record is created on your first signed-in request. |
| `RESEND_API_KEY`, `SNAPTRADE_*` | The digest is skipped, and broker linking shows "not configured". |
| `NEXT_PUBLIC_SENTRY_DSN` | Nothing changes: no running code uses it, set or not. |

Locally, leave `INNGEST_EVENT_KEY` and `INNGEST_SIGNING_KEY` empty and rely on `INNGEST_DEV=1`. Without `INNGEST_DEV`, production keys in those variables would send your local events to production Inngest. `INGEST_POLYGON_NEWS=1` turns on the Wall Street ratings feed, which is off by default.

`turbo.json` runs tasks in loose env mode, so variables exported in your shell reach tasks started with root `pnpm dev` or `pnpm test`. Tests are never cached, because live tests must hit live services on every run, and the root and `apps/web` `.env.local` files are part of every other task's cache key.

**3. Run the migrations**

```bash
pnpm --filter @deepmint/db db:migrate
```

This applies the committed migrations 0000–0015. Do not run `db:generate` as a setup step; it is only for after you edit the schema.

**4. Seed the local database (local only, once)**

```bash
DATABASE_URL=postgresql://deepmint:deepmint@localhost:5433/deepmint pnpm --filter @deepmint/db db:seed
```

The seed inserts:

- the 7 Mag-7 instruments;
- fictional data: 5 Guides (such as `sarah-chen`), 3 Players, 100 active claims backdated 90–365 days, player trades, synthetic consensus rows, influence events and follows.

It writes **no outcomes or scores**. It runs in one transaction, on an empty database only: if the Mag-7 instruments or the seeded slugs already exist it stops without writing, and the way to start again is `docker compose down -v`, then steps 3 and 4. **Never run it against production**: it writes fake claims into the append-only ledger. It refuses any `DATABASE_URL` host other than localhost, `127.0.0.1`, `::1`, `host.docker.internal` or `postgres` (the compose service), unless `SEED_ALLOW_REMOTE` names that host exactly.

To add only the Mag-7 instruments, with no fake data, run `db:seed:instruments`. It adds whichever are missing, so it can be run again, and it obeys the same host rule.

**5. Run the app**

```bash
pnpm --filter @deepmint/web dev    # http://localhost:3000
```

Sign up, and your Player record is created on your first signed-in request. Root `pnpm dev` also starts the worker's `dev` script, the Inngest dev server of step 6. The worker has no build or start of its own: its functions run inside the web app.

**6. Run background jobs locally (optional)**

With `INNGEST_DEV=1` set in `apps/web/.env.local`, start the Inngest dev server against the app:

```bash
pnpm --filter @deepmint/worker dev   # runs: npx inngest-cli@latest dev -u http://localhost:3000/api/inngest
```

Its UI at http://localhost:8288 lets you invoke the cron functions by hand. Without `INNGEST_DEV`, inngest 4.1.0 runs in cloud mode, and sending any event fails without an event key.

To load a historical archive of a Guide's posts:

```bash
INNGEST_DEV=1 pnpm --filter @deepmint/worker backfill ./archive.json   # path relative to apps/worker
```

The archive format is documented at the top of [`apps/worker/scripts/backfill.ts`](apps/worker/scripts/backfill.ts).

**7. Make yourself an admin**

In the Clerk dashboard, set your user's private metadata to `{"role": "admin"}`. The Admin section (Claim Review, Guides, Instruments, API Keys) then appears in the sidebar. There is no in-app way to grant admin.

### Common commands

| Command | What it does |
|---|---|
| `pnpm --filter @deepmint/web dev` | Runs the web app on port 3000 |
| `pnpm check` | Type-checks all 7 packages with `tsc --noEmit` (all pass) |
| `pnpm --filter <package> test` | Runs one package's tests |
| `pnpm --filter @deepmint/db db:migrate` | Applies pending migrations (reads `packages/db/.env`) |
| `pnpm --filter @deepmint/db db:generate` | Writes a new migration after a schema edit |
| `pnpm --filter @deepmint/db db:seed:instruments` | Adds any missing Mag-7 instruments, and nothing else (reads `DATABASE_URL` from the shell) |
| `pnpm --filter @deepmint/db db:studio` | Opens Drizzle Studio |
| `pnpm --filter @deepmint/worker backfill <file>` | Sends a `backfill/requested` event |
| `pnpm --filter @deepmint/web build` | Production build of the web app |
| `pnpm lint` | Lints the web app with ESLint 9 (typescript-eslint, Next.js and React hooks rules). Rules the existing code breaks are warnings, so it exits 0. |

### Tests

These results were measured on 2026-11-23 with no `.env.local`.

| Command | Result without keys | What enables more |
|---|---|---|
| `pnpm --filter @deepmint/scoring test` | 129 passed (6 files) | Nothing needed |
| `pnpm --filter @deepmint/shared test` | 75 passed, 2 skipped (6 files) | `POLYGON_API_KEY` in the root `.env.local` runs the 2 live Polygon tests (about 40 s, as they wait out the 12.5 s throttle). |
| `pnpm --filter @deepmint/api test` | 30 passed, 48 skipped (11 files) | `DATABASE_URL` in the root `.env.local` runs the 48 database tests. They read, write inside a transaction they roll back, or create their own `zz-` rows and delete them afterwards. |
| `pnpm --filter @deepmint/ingestion test` | 79 passed, 13 skipped (11 files) | `HF_API_KEY` in the root `.env.local` runs the 6 live LLM tests. They make real Hugging Face calls, with a 420 s timeout each. `DATABASE_URL` runs the 7 resolver database tests, which create and then delete their own `zz-resolver-*` entities. |
| `pnpm --filter @deepmint/web test` | 67 skipped (6 files) | `TEST_API_KEY` (a `dm_live_` key), a running server at `TEST_BASE_URL` (default `http://localhost:3000`) and a database. `TEST_ENTITY_SLUG` defaults to `demo-guide`, which no seed creates; use, for example, `sarah-chen`. The 11 Clerk webhook tests also need `CLERK_WEBHOOK_SECRET`, which they sign their payloads with. |

The worker has no tests.

### Migrations

**Locally:**

1. Edit the schema in `packages/db/schema/`.
2. Run `pnpm --filter @deepmint/db db:generate`.
3. Review the new SQL in `packages/db/drizzle/`.
4. Run `db:migrate`.
5. Commit the SQL file together with the updated `meta/` files.

**In production (Supabase):** changes are applied by hand.

1. Paste the migration's `.sql` file into the Supabase SQL editor and run it.
2. Then record it in Drizzle's journal table:

   ```sql
   INSERT INTO drizzle.__drizzle_migrations (hash, created_at)
   VALUES ('<sha256 hex of the .sql file>', <journal "when">);
   ```

   Get the hash with `shasum -a 256 packages/db/drizzle/<file>.sql`. The `when` value is in `packages/db/drizzle/meta/_journal.json`.
3. Apply migrations in order. Drizzle's migrator compares only the latest journal row's `created_at` with each migration's `when`.

Example: `0007_cool_mercury.sql` adds `claims.horizon_stated` and `claims.source_excerpt`. Its hash is `15441b1053e13f3e0c9ebeb90b35c3111cbe435b340026298a8fc7219ce654d0` and its `when` is `1791195622034`. It was applied and verified on 2026-10-05.

Keep in mind:

- The `DATABASE_URL` in the root `.env.local` points at local Docker (port 5433), never at production.
- Never run `db:seed` against production. It refuses a remote host unless `SEED_ALLOW_REMOTE` names it.

**Correcting the ledger.** Since migration 0010, triggers refuse every `UPDATE`, `DELETE` and `TRUNCATE` on `events`, `notes` and `outcomes`, and on `claims` everything but the review decision (`pending_review` to `active` or `rejected`, with no other column changed). Locally, reset with `docker compose down -v`, then migrate and seed again. A deliberate production correction names the trigger, changes the one row and turns the trigger back on, in one transaction, so nothing else gets through while it is off:

```sql
BEGIN;
ALTER TABLE claims DISABLE TRIGGER claims_review_only;
UPDATE claims SET analyst_name = 'A. Analyst' WHERE id = '<claim id>';
ALTER TABLE claims ENABLE TRIGGER claims_review_only;
COMMIT;
```

The triggers are `claims_review_only`, `claims_no_delete` and `claims_no_truncate`, and `<table>_append_only` and `<table>_no_truncate` for `events`, `notes` and `outcomes`. Each correction changes a track record, so record it in [docs/DEVLOG.md](docs/DEVLOG.md).

### Deployment

- **Vercel.**
  - Project `deepmint-web-7ald` (team `nmasambas-projects`) uses Root Directory `apps/web`.
  - The Git integration builds `main` to production on Node 24.x. The latest production deploy is `6849549` (2026-11-25).
  - Every build runs the commands in the root [`vercel.json`](vercel.json), `cd ../.. && pnpm install` and `cd ../.. && pnpm --filter @deepmint/web build`. The dashboard overrides nothing (read on 2026-11-23: install, build and output are automatic), so editing that file changes builds.
- **Domains.**
  - `https://www.deepmint.ai` is canonical, and `deepmint.ai` redirects to it with a 307.
  - `deepmint-web-7ald.vercel.app` also serves the app.
  - Webhook URLs must use the `www` host.
- **Environment variables.** Changing an env var requires a redeploy to take effect.
- **Inngest.** The keys come from the Vercel integration, but the integration's own sync never gets through: it calls the deployment's `*.vercel.app` URL, which Vercel Authentication (Deployment Protection) answers with a login redirect. So the `Inngest sync` GitHub workflow (`.github/workflows/inngest-sync.yml`) runs `curl -sS -X PUT https://www.deepmint.ai/api/inngest --fail-with-body` after each successful production deploy, when Vercel reports it to GitHub. It registers the functions with Inngest using the deployment's own signing key, and answers `Successfully registered`. To sync by hand, run that command or the workflow from the Actions tab. Until it was first run on 2026-11-25, the market-regime job, added in October, had never stored a row in production. The keys arrive with an `INNGEST_WORKFLOW_` prefix, and `packages/api/lib/inngestEnv.ts` maps them to the names the SDK reads before any Inngest client is built: the tRPC routers' (through `packages/api/trpc.ts`), the worker's and `/api/inngest`'s. The functions run inside the Vercel deployment at `/api/inngest`.
- **CI** ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)):
  - Runs on every push and pull request to `main`, on Node 22.
  - Type-checks every package with its own `tsc` (`pnpm -r check`), scripts included.
  - Lints (`pnpm lint`).
  - Tests `scoring`, `shared`, `ingestion` and `api`; live tests skip, because CI has no keys or database.
  - Builds the web app.
  - Does not run the `web` integration tests (they need a running server and an API key) or a database.
  - It was broken at the pnpm setup step from August 2026 until PR #9 fixed it on 2026-10-05.

## Documentation

| Doc | What it covers |
|---|---|
| [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) | Known bugs, gaps and limitations, ranked by severity |
| [docs/EXTERNAL_KEYS.md](docs/EXTERNAL_KEYS.md) | Each external service key: what it enables, how to get it, how to verify it, and the last recorded production status |
| [docs/DEVLOG.md](docs/DEVLOG.md) | Dated development notes and decisions, newest first |
| [docs/CHANGELOG.md](docs/CHANGELOG.md) | Versioned change history |
| [docs/NEXT_SESSION_PROMPT.md](docs/NEXT_SESSION_PROMPT.md) | A kickoff prompt for a new agent session: current state, working rules and the next two workstreams |
| [SPRINT_LOG.md](SPRINT_LOG.md) | An index of the project's phases, from Sprint 1 (March 2026) to October 2026, with links to the CHANGELOG and DEVLOG |
| [.env.example](.env.example) | Template of the environment variables, grouped by service, and which local file each belongs in |

Merged pull requests are listed by `git log --first-parent origin/main`.
