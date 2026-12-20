# MonteEdge: ordered task list (V1)

Companion to [`design/monteedge-v1-design.md`](design/monteedge-v1-design.md). Draft 0.2, 2026-12-20.

- **Effort:** S ≤ 1 focused day; M = 2–5 days; L = 1–2 weeks or longer in calendar time.
- **Gates** G0–G6 are defined in design doc §8. Nothing after a gate starts until the gate passes.

**Ground rules**
- Never modify `monte/`. It is a read-only reference clone; any Monte change goes in a separate fork.
- No keys in the repo, logs or chat.
- No live order code before G3. No funded wallet before G0 and G4.
- Local first (D1). Nothing in phases 0–3 needs a VM. Shadow (T50) needs the machine to stay awake, or a small always-on host.

## Start this week

1. **T05 and T10:** project skeleton and Gamma market index.
2. **T02:** request the HF dataset access (gated).
3. **T04a:** run the geoblock check and measure latency from the local machine.
4. **T13:** start the forward recorder locally with a Binance proxy. It is the only true hold-out, and gaps are permanent.
5. **T11:** pilot the HF reducer on Nov 3–16.

**Deferred:** T01 (legal and tax), T04b (VM region). **Dropped:** the Chainlink key (D5: never bought; T25a removed).

## Phase 0: access and gates

| ID | Task | Needs | Effort | Done when |
|---|---|---|---|---|
| T01 | Legal and tax opinion for India. **Deferred by owner (D3).** Still required before any live trading | – | External | Written opinion, then the **G0** decision |
| T02 | Request HF dataset access; check the licence; plan storage (download, reduce, delete) | – | S | Access granted; storage plan written |
| T03 | Write the proxy fallback: a level-corrected CEX composite, `x(t) = ln(P(t)/P(t0))`, plus the raw+EWMA-basis variant. No Chainlink key will be bought (D5), so this is the only live reference | T05 | S | Fallback documented and implemented as a function with tests |
| T04a | Local setup: save the geoblock response from the local machine; measure round-trip time to the CLOB REST and WebSocket endpoints; add a clock-skew check against NTP at startup (Windows time sync, or WSL2) | – | S | Geoblock JSON and latency report saved |
| T04b | **Deferred.** VM in AWS eu-west-1 or GCP europe-west4, with the geoblock response saved, time sync and latency measured. Required before T70. Do it before T50 if local uptime is below 99% | T04a | S | Geoblock JSON and latency report saved from the VM |
| T05 | Project skeleton outside `monte/`: Python 3.12, uv, ruff, pytest; `research/`, `recorder/`, `service/` and a git-ignored `data/` | – | S | Lint and tests run in CI |

## Phase 1: data

| ID | Task | Needs | Effort | Done when |
|---|---|---|---|---|
| T10 | Gamma market index of every BTC and SOL 5-minute window from Aug 21 to today: slug, start, `condition_id`, token IDs, `priceToBeat`, `finalPrice`, outcome. Updated daily. No key needed (Gamma is public) | T05 | S | 288 windows per coin per day, with gaps documented |
| T11 | HF reducer pilot (Nov 3–16): messages to 1-second snapshots plus labels per window; split by the `market` field at boundaries | T02, T10 | M | Pilot Parquet files and a QA notebook |
| T12 | Binance 1-second data (klines, aggTrades) for BTCUSDT and SOLUSDT, Aug 21 to today | T05 | S | Parquet files |
| T13 | Forward recorder v0 in Python, recording:<br>• Polymarket books and trades, rolling over automatically using Gamma (public, no key)<br>• Binance and Coinbase L1 and trades (the proxy source)<br>• Gamma resolutions<br>• `priceToBeat`, with the time at which we first observed it (tests A2)<br>• PolyBolt prices only for providers that need no paid key (Binance and Pyth), if they are accessible with free credentials; the Chainlink provider is excluded<br>Also: receive timestamps, sequence numbers, gap logs, and the same schema as T11<br>Runs on the local machine; disable sleep. Log every gap with its cause. Daily completeness ≥ 99% | T04a, T10 | M | Runs 24/7; daily completeness ≥ 99% |
| T13a | *Optional, at most 2 days:* try Monte's recorder with a rollover sidecar and compare completeness with T13. Decides O7 | T04a | S–M | Decision note |
| T14 | Data QA:<br>• Up/Down mirroring (A1)<br>• taker delay per market, and whether resting orders can be cancelled during it (A9)<br>• tick-size changes<br>• completeness in each data regime<br>• clock alignment<br>• A2: how soon after `t0` is `priceToBeat` available, and does it equal the Chainlink price at `t0`? | T11, T13 | S | QA report; A1 and A9 updated |
| T15 | Full HF reduction for BTC and SOL, Aug 21 – Dec 18, run on the VM | T11, T14 | M (mostly compute) | Full Parquet files and labels |

## Phase 2: research (taker track)

| ID | Task | Needs | Effort | Done when |
|---|---|---|---|---|
| T20 | **E0b**: taker and maker PnL after fees, by coin × τ bucket × price bucket | T10, T11 | S | Report |
| T21 | **E1**: settlement replication. Our Chainlink TWAP reconstruction vs Gamma; agreement for three proxies (raw, level-corrected, raw + EWMA basis), broken out by \|x\| at τ = 60, 30, 10 s; sensitivity to 1 s and 2 s misalignment of `P(t0)`; basis statistics from the Nov 10–30 Chainlink reference data | T11, T12 | M | Report, then **G1** |
| T22 | **E2**: leakage check (can anything known before the start predict the outcome?) | T21 | S | Report |
| T23 | **Pre-registration**: slices, metrics, margin `m`, entry variants (O2), confidence-interval method, multiple-testing rule, and the proxy-agreement threshold that excludes slices (design doc §8, D5). Committed and hashed **before** E3 | T20, T21 | S | `research/preregistration.md` frozen |
| T24 | B1/B2 library: `σ` estimator, `x(t)`, `I`, the TWAP-aware digital, the blend. Unit tests against a Monte-Carlo simulation | T21 | M | Library with tests passing |
| T25 | **E3**: B2 vs B0, walk-forward on development data, then the validation split once | T15, T23, T24 | M | Report, then **G2** |
| T26 | **E3b**: does order-book information add value? Pre-registered | T25 | S–M | Report |

## Phase 3: costs and backtest

| ID | Task | Needs | Effort | Done when |
|---|---|---|---|---|
| T30 | Cost and fill library:<br>• exact fees<br>• volume-weighted price over depth<br>• latency plus taker delay<br>• fill-and-kill orders<br>• minimum size and tick rules<br>The paper executor reuses it later | T14 | M | Library with tests passing |
| T31 | **E4**: taker backtest at `L` ∈ {250, 500, 1000} ms on development data, then validation. The robustness period checks the direction only | T25 (G2), T30 | M | Report, then **G3** |

## Phase 4: shadow build (only after G3)

| ID | Task | Needs | Effort | Done when |
|---|---|---|---|---|
| T40 | Live state: books, reference prices, `σ`, `I`, staleness tracking | T13, T24 | M | Live state matches the recorded data |
| T41 | Decision service and SQLite ledger, with reason codes and model and config hashes | T40, T30 | M | Every decision logged with its inputs |
| T42 | Risk engine, watchdog, kill switch (layers 1, 2 and 5) | T41 | M | A test triggers each limit |
| T43 | Paper executor using T30 against the live book | T41 | S | Paper fills logged |
| T44 | Daily report and alerts | T41 | S | Report and alerts arrive |
| T45 | Parity test: a recorded day replayed through the service gives the backtest's decisions | T41–T43 | S | Decisions identical |

## Phase 5: shadow

| ID | Task | Needs | Effort | Done when |
|---|---|---|---|---|
| T50 | **E6**: shadow run, at least 4 weeks. On a local host, uptime ≥ 99% must be met or the run moves to an always-on host | T40–T45 | L (calendar) | **G4** |

## Phase 6: maker track (parallel, from T15)

| ID | Task | Needs | Effort | Done when |
|---|---|---|---|---|
| T60 | **E5**: maker simulation (Monte's queue simulator with fees set to 0, or Python), with pessimistic queue position and latency; markouts to settlement | T14, T15 | L | **G5** |

## Phase 7: micro-live (only after G0 and G4)

| ID | Task | Needs | Effort | Done when |
|---|---|---|---|---|
| T70 | SDK executor:<br>• official Python SDK, sign then post<br>• save the order to the ledger before posting<br>• fill-and-kill orders and heartbeats<br>• cancel everything at startup<br>• maximum pUSD allowance<br>• geoblock check at startup | G0, G4, T04b (hosting region chosen and geoblock check passed from that host) | M | Tested with the minimum size |
| T71 | Settlement, redemption (`redeem_positions`) and reconciliation | T70 | M | Ledger matches on-chain balances |
| T72 | **E7**: micro-live, at least 200 trades | T70, T71 | L (calendar) | **G6** |

## Critical path

```
T02 → T11 → T21 → T23/T24 → T15 → T25 → T30 → T31 → T40–T45 → T50 → (G0, T04b) → T70 → T71 → T72
```

**Rough calendar** (part-time, an estimate):
- Phases 0–3, the cheap falsification: about 4–6 weeks.
- If G3 passes: about 2–3 weeks to build, then at least 4 weeks of shadow.
- Micro-live comes only after that, and only if G0 allows it.

## Gates

| Gate | After | Pass | If it fails |
|---|---|---|---|
| G0 | T01 | Professional advice says live trading is legal and still economic after tax | No live trading. Research may continue. Deferred by owner. No funded wallet, no live order code, until it passes |
| G1 | T21 | ≥ 99.5% settlement replication | Below 97%: stop and resolve |
| G2 | T25 | B2 beats B0 (CI excludes 0) in a pre-registered slice and clears costs | Taker track stops; the maker track may continue |
| G3 | T31 | Net PnL CI > 0 at 500 ms; ≥ 2/3 of weeks positive; no day > 30% of PnL | Taker track stops |
| G4 | T50 | Shadow within tolerances (signal rate ±30%; would-fill rate ≥ 70% of backtest; uptime ≥ 99%) | Back to research |
| G5 | T60 | Maker markouts > 0 under pessimistic settings | Maker track stops |
| G6 | T72 | Costs within 20% of the model; no incidents; PnL within the backtest CI | Stop and return to paper |

**Project stop rule:** if G2 (or G3) fails **and** G5 fails, stop and write up the results. A clean negative result is a valid outcome.
