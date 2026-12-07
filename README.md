# Storm Money · storm-money-backend

The indexer and read-only API for **Storm Money: Chain Edition**. It follows the [storm-economy contract](https://github.com/Storm-Money/storm-economy-contract)'s events on the Stellar testnet, stores them in Postgres, and serves the leaderboard and stats that the [web client](https://github.com/Storm-Money/storm-money-web) shows.

**Live:** https://backend-production-fb315.up.railway.app · [`/health`](https://backend-production-fb315.up.railway.app/health) · [`/stats`](https://backend-production-fb315.up.railway.app/stats) · [`/leaderboard`](https://backend-production-fb315.up.railway.app/leaderboard)

**Contents:** [What Storm Money is](#what-storm-money-is) · [How the repositories fit together](#how-the-repositories-fit-together) · [User workflow](#user-workflow) · [Roadmap](#roadmap) · [How it works](#how-it-works) · [API](#api) · [Configuration](#configuration) · [Run locally](#run-locally) · [Deploy](#deploy) · [Limitations](#limitations) · [Project layout](#project-layout) · [Contributing](#contributing) · [Licence](#licence)

## What Storm Money is

Storm Money is a 20-round personal-finance game about one idea: **buy things that pay you, until what they pay covers what you spend.** You start with 10 cash and a salary of 8 per round. Expenses start at 5 and rise every 3 rounds. Each round you get two actions: buy a **stall** (+1 income per round), buy a **business** (+4 per round), or do a **side hustle** (+3 cash now). A die roll at the start of each round can bring a market dip, an emergency bill or a storm that destroys an uninsured asset. You become **Free** when your passive income covers your expenses. Your final score is passive income minus expenses at round 20. Running out of cash means bankruptcy.

**Chain Edition** runs the whole economy as a smart contract on the Stellar testnet. Every move is a real signed transaction, so anyone can replay any game from the public event log. The audience is crypto-curious players. They learn the money lesson and, along the way, what an on-chain app is: keys, signatures, fees, public state, and why on-chain randomness is hard.

| | |
|---|---|
| **Network** | Stellar **testnet** only. Test tokens, no real money. |
| **Live contract** | `CBO4POPU3FQXXYE353LKO6KNHT2QJRZGOFDTQEKELS3H2ZZBNEPF3SOE` ([Stellar Expert](https://stellar.expert/explorer/testnet/contract/CBO4POPU3FQXXYE353LKO6KNHT2QJRZGOFDTQEKELS3H2ZZBNEPF3SOE)) |
| **Leaderboard API** | https://backend-production-fb315.up.railway.app ([`/stats`](https://backend-production-fb315.up.railway.app/stats)) |
| **Play it** | Not hosted publicly yet. Run the web client locally ([storm-money-web#17](https://github.com/Storm-Money/storm-money-web/issues/17)) |
| **Success metric** | **Completion rate**: games finished ÷ games joined. On 2026-12-06 it was 1 finished out of 8 started. |

## How the repositories fit together

| Repository | What it is | Runs on |
|---|---|---|
| [storm-economy-contract](https://github.com/Storm-Money/storm-economy-contract) | The game rules and every player's state, as a Soroban smart contract written in Rust. **The source of truth.** | Stellar testnet |
| [storm-money-web](https://github.com/Storm-Money/storm-money-web) | The game client: a static page that creates a player key, signs transactions and calls the contract directly. | Any static host (none yet) |
| [storm-money-backend](https://github.com/Storm-Money/storm-money-backend) | An indexer plus a read-only API. It copies contract events into Postgres and serves the leaderboard and stats. | Railway (Node + Postgres) |

```mermaid
flowchart LR
  subgraph browser["Browser"]
    W["storm-money-web<br/>(index.html · app.js)"]
  end
  subgraph chain["Stellar testnet"]
    C["storm-economy contract<br/>(game state + rules)"]
    R["Stellar RPC"]
  end
  subgraph railway["Railway"]
    B["storm-money-backend<br/>(indexer + API)"]
    D[("Postgres")]
  end
  W -- "signed txs: join, roll_and_pay, take_action, …" --> R --> C
  W -- "get_state (read)" --> R
  C -. "contract events" .-> R
  B -- "getEvents, every 10 s" --> R
  B --> D
  W -- "GET /leaderboard, /stats" --> B
```

Three rules keep this simple:

1. **The contract is the only source of truth.** The backend is a cache of public events. If it is down or behind, gameplay still works; only the leaderboard goes stale.
2. **The web client talks to the chain directly.** There is no game server and no custody. The player's browser holds a disposable testnet key and signs its own transactions.
3. **The contract ID is the link between the repos.** It appears in three places, and they must match: `CONTRACT_ID` at the top of the web client's `app.js`, the backend's `CONTRACT_ID` environment variable, and the deployments table in the contract README. The contract has no upgrade function, so any rule change produces a new contract ID. That means updating all three, in the order set out in [storm-economy-contract#14](https://github.com/Storm-Money/storm-economy-contract/issues/14).

## User workflow

| # | The player… | What happens underneath |
|---|---|---|
| 1 | Opens the page | The web client loads the Stellar SDK and reads the leaderboard from the backend. |
| 2 | Clicks **Create your identity** | Generates an Ed25519 keypair in the browser. It is stored in `localStorage` and shown on screen on purpose. |
| 3 | Clicks **Get funded** | Friendbot sends test XLM to that address to pay transaction fees. |
| 4 | Picks a persona and name, then joins | Signed `join(player, persona)`. The persona changes real numbers on-chain; the name and avatar stay in the browser. |
| 5 | Plays a round | Signed `roll_and_pay` (die, payday, bankruptcy check), then up to two `take_action` calls. Loans, repayment and insurance are optional free actions. |
| 6 | Repeats to round 20 | The last action publishes `GameFinished` with the score. A bankrupt game ends early with score −999. |
| 7 | Checks the leaderboard | The backend has indexed the events and ranks finished games by score. |

**The known problem in this flow** is step 5: a full game takes 61 or more signed transactions, and most players stop partway. Cutting a round to a single transaction is the top roadmap item.

## Roadmap

The cross-repo tracking issue is [storm-economy-contract#14](https://github.com/Storm-Money/storm-economy-contract/issues/14). If this section and that issue disagree, the issue is right.

**Now: in review**
- CI on all three repos: contract [#12](https://github.com/Storm-Money/storm-economy-contract/pull/12), backend [#62](https://github.com/Storm-Money/storm-money-backend/pull/62), web [#13](https://github.com/Storm-Money/storm-money-web/pull/13).
- Contract **v3** ([contract#13](https://github.com/Storm-Money/storm-economy-contract/pull/13)). It adds `play_round`, which plays a whole round in one transaction, `get_config`, which reports the rule numbers, and events for joins, loans and insurance. It is already deployed on testnet at `CDRJL2JJEFNL6DZSA5HROPVSOIMLUI2374ZZSY7LATLG5YM7DBH4BUJ5`, but nothing uses it yet.
- Backend decodes v3 events ([backend#63](https://github.com/Storm-Money/storm-money-backend/pull/63)) and fixes the Railway TLS crash-loop ([backend#64](https://github.com/Storm-Money/storm-money-backend/pull/64)).
- Web: round planner ([web#14](https://github.com/Storm-Money/storm-money-web/pull/14)) and an in-game layout that keeps the next round above the fold ([web#15](https://github.com/Storm-Money/storm-money-web/pull/15)).

**Next: switch to v3 and get it in front of players**
1. Redeploy the backend from `main`. The live API is behind ([backend#65](https://github.com/Storm-Money/storm-money-backend/issues/65)).
2. Decide what happens to leaderboard history when the contract ID changes ([backend#67](https://github.com/Storm-Money/storm-money-backend/issues/67)).
3. Point the backend, then the web client, at v3. Each round becomes one signed transaction ([web#16](https://github.com/Storm-Money/storm-money-web/issues/16)).
4. Host the web client at a public URL and record it here ([web#17](https://github.com/Storm-Money/storm-money-web/issues/17)).

**After that**
- Read the rule numbers from `get_config` instead of hardcoding them in the client ([web#18](https://github.com/Storm-Money/storm-money-web/issues/18)).
- Add a browser smoke test in CI ([web#19](https://github.com/Storm-Money/storm-money-web/issues/19)).
- Stop `play_round` from failing a whole round over one unaffordable action ([contract#15](https://github.com/Storm-Money/storm-economy-contract/issues/15)).
- Turn database TLS verification back on outside Railway's private network ([backend#66](https://github.com/Storm-Money/storm-money-backend/issues/66)).

**Open decisions**
- Should the contract get an upgrade path, so a rule change stops leaving players behind on old contracts ([contract#16](https://github.com/Storm-Money/storm-economy-contract/issues/16))?

**How we judge progress:** completion rate. If one-transaction rounds and a public URL don't raise it clearly above 1 in 8, the problem is the game, not the plumbing.

## How it works

One Node process does two jobs:

1. **Indexer** (`src/indexer/`, `src/stellar/`). Every `POLL_INTERVAL_MS` it calls Stellar RPC `getEvents` for the contract, decodes each event's XDR, and stores it. It always takes the next cursor from the RPC response, not from the last event, so empty pages still move it forward. It keeps paging until the cursor's ledger reaches the chain tip.
2. **API** (`src/api/`). An Express app serving read-only JSON with open CORS. Everything it serves is public chain data, and it has no write endpoints.

**Storage** is Postgres:

- `events`: an append-only raw log keyed by the RPC's `paging_token`.
- `games`: one row per player per contract ID, derived from `events`.
- `leaderboard`: a view over `games`.
- `ingest_cursor`: where the indexer resumes.

An event updates `games` only if its insert into `events` actually happened. Re-reading a range after a restart therefore changes nothing. Migrations live in `src/db/migrations/` and run automatically on start.

There is no queue, no worker and no second service. For a contract with a few transactions per play session, one process and one database is the right size.

## API

| Endpoint | Returns |
|---|---|
| `GET /health` | Database status, the contract ID being indexed, and the indexer cursor and last ledger |
| `GET /leaderboard?limit=&offset=` | Finished games, best `final_score` first. Bankrupt games (−999) sort last. |
| `GET /players/:address` | One player's game summary |
| `GET /players/:address/events?limit=&offset=` | One player's decoded events, oldest first |
| `GET /stats` | `games_total`, `games_in_progress`, `bankrupt_rate`, `free_rate`, `median_score` |

Every query is scoped to the configured `CONTRACT_ID`.

## Configuration

Copy [`.env.example`](.env.example) to `.env`. Don't commit `.env`.

| Variable | Default | Meaning |
|---|---|---|
| `DATABASE_URL` | local Postgres | Postgres connection string. On Railway, use `${{Postgres.DATABASE_URL}}`. |
| `CONTRACT_ID` | live v2 contract | The contract to index. It must match the web client's `CONTRACT_ID`. |
| `RPC_URL` | `https://soroban-testnet.stellar.org` | Stellar RPC endpoint |
| `POLL_INTERVAL_MS` | `10000` | Time between polls |
| `POLL_PAGE_LIMIT` | `200` | Events requested per page |
| `PORT` | `8080` | HTTP port |

## Run locally

Requirements: Node 20 or later and a Postgres database.

```bash
npm install
cp .env.example .env      # set DATABASE_URL
npm run dev               # runs migrations, then the indexer and API, with reload
curl localhost:8080/health
```

```bash
npm test                  # decode tests against captured real testnet events; no network or database needed
npm run typecheck
```

## Deploy

The service runs on Railway: one Node service plus Railway's Postgres. Nixpacks builds it from `package.json` and starts it with `npm start`, which applies migrations before serving. To deploy a fork:

```bash
railway up                                   # create the project and service
railway add --database postgres
railway variable set DATABASE_URL='${{Postgres.DATABASE_URL}}'
railway variable set CONTRACT_ID=CBO4POPU3FQXXYE353LKO6KNHT2QJRZGOFDTQEKELS3H2ZZBNEPF3SOE
railway variable set RPC_URL=https://soroban-testnet.stellar.org
railway up && railway domain
```

**Known issue.** On `main`, `src/db/pool.ts` verifies TLS strictly. Railway's internal Postgres certificate is self-signed, so a fresh deploy crash-loops with `SELF_SIGNED_CERT_IN_CHAIN`. The fix is in review in [#64](https://github.com/Storm-Money/storm-money-backend/pull/64), and the follow-up hardening is tracked in [#66](https://github.com/Storm-Money/storm-money-backend/issues/66).

**Changing `CONTRACT_ID`** starts a new, empty leaderboard, because rows are scoped per contract. Read [#67](https://github.com/Storm-Money/storm-money-backend/issues/67) before switching.

## Limitations

- **Loans and insurance are invisible to the indexer.** On the v2 contract, `join`, `take_loan`, `repay_loan` and `buy_insurance` publish no events. v3 adds them, and [#63](https://github.com/Storm-Money/storm-money-backend/pull/63) decodes them.
- **The live deploy is behind `main`** ([#65](https://github.com/Storm-Money/storm-money-backend/issues/65)). For example, `completion_rate` is missing from the live `/stats`.
- **`/stats` mirrors the game's balance simulator.** It uses the same denominators as the simulator's `solo_stats()`, so the numbers can be compared. The simulator's bankrupt score is −100, while the contract's is −999.

## Project layout

```
src/
  index.ts                 entrypoint: migrate, start indexer, start API
  config.ts                environment variables
  stellar/rpc.ts           getEvents / getLatestLedger, cursor handling
  stellar/decode.ts        XDR → typed events
  indexer/poller.ts        poll loop and backfill
  indexer/store.ts         idempotent insert + games projection
  db/pool.ts, migrate.ts   pg pool and a small migration runner
  db/migrations/*.sql
  api/server.ts            Express app, CORS, errors
  api/routes/              health, leaderboard, players, stats
test/
  decode.test.ts           pinned to real captured testnet events
  fixtures/
docs/HISTORY.md            build and verification log
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). In short: branch from `main`, and keep `npm test` and `npm run typecheck` passing. Pin any change to decoding against a captured real event. The build history and the bugs the live verification caught are in [docs/HISTORY.md](docs/HISTORY.md).

## Licence

[Apache-2.0](LICENSE), the same as the other two Storm Money repositories.
