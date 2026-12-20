# MonteEdge V1: Design and Validation Plan

> **Status:** Draft 0.2 for review, 2026-12-20. Research, paper and shadow only. This document contains no trading code and approves no live trading.
>
> **Changes since 0.1.** These are the owner's decisions of 2026-12-20. Source: the owner's change request "MonteEdge: change request for design doc and task list" (2026-12-20), which is not stored in this repo.
> - **D1.** Build and run locally first. The hosting region and VM are deferred; a VM is optional until shadow or live (O9, §4.5, T04a/T04b).
> - **D2.** Don't buy the Chainlink Data Streams key now (about $150/month, reported by owner, not verified). Use the proxy fallback (O8, §6.3, T03). Decide the purchase at G2 (§8, T25a).
> - **D3.** The India legal and tax question is deferred (T01). G0 still blocks any live trading: no funded wallet and no live order code before G0 and G4.
> - **D4.** Gamma and CLOB market data are public (owner checked). No keys are needed for T10, the Polymarket parts of T13, or research.
> - **D5.** No Chainlink Data Streams key, now or later (owner, in a later message on 2026-12-20; not part of the change request). This replaces D2's purchase decision at G2: T25a is removed, and the CEX proxy (§6.3, T03) is the only live reference. Where the proxy can't resolve the outcome, we HOLD (§8).
>
> **Scope:** Polymarket BTC and SOL 5-minute Up/Down markets.
> **Monte reviewed:** the local clone `monte/` at commit `c08cd5c` (2026-12-18).
> **Task list:** [`docs/TASKS.md`](../TASKS.md)

**Labels.**
- **[F]** fact verified from a source given here.
- **[H]** hypothesis we will test.
- **[A]** assumption we rely on until it is checked.
- **[O]** open decision.

The brief's "YES/NO" are the market's "Up/Down" tokens.

## Contents

1. Executive summary
2. Strategic viability
3. Facts, hypotheses, assumptions, open decisions
4. Market mechanics
5. Monte: what it gives us and what we build
6. Probability model
7. Data plan
8. Validation plan and gates
9. Architecture
10. Decision policy (paper V1)
11. Risk framework
12. Metrics and monitoring
13. Open questions and blockers
14. Quick answers to the brief's questions
- Appendix A: Formulas
- Appendix B: Sources

---

## 1. Executive summary

- **The base rate is against us.**
  - In 14 days of public trades, takers in BTC 5-minute markets lost about 2.2% of notional after fees.
  - The most systematic BTC taker wallets made +1.16% before fees and −0.44% after.
  - Trading as a taker means joining a group that loses on average, unless we know something the others don't. [F, §2.1]
- **The cost hurdle for a BTC taker near 50¢ is about 2–3 probability points above the mid.** That covers a fee of up to 1.25¢ per share, half the spread, and price drift during the taker delay. SOL's fee is a fifth of BTC's, but its order book is thin. [F for fees; A for spread and drift]
- **Plausible edges, most to least likely:**
  1. Passive quoting: makers pay no fee, and the taker delay probably gives resting quotes time to cancel.
  2. Mispricing of the 60-second TWAP settlement in the last ~90 s.
  3. Calibration bias at extreme prices.
  4. Early-window over-reaction.

  Latency arbitrage is not available to us. [H, §2.3]
- **A possible fatal flaw sits outside the model: Indian tax.** Suppose gains on each position are taxed at 30% as virtual digital assets, with losses not deductible. Then the break-even win rate on a 50¢ contract rises from 50% to about 58.8% before fees. No plausible model clears that bar. Get a professional opinion before building anything for live trading. [A, §2.4] The owner has deferred this question. It still blocks any live trading (G0). The research and paper phases do not depend on it.
- **Monte fits as a recorder and research tool, not as the V1 runtime.**
  - It does not roll over 5-minute markets.
  - It does not settle or redeem binary positions.
  - One wallet cannot trade both outcomes.
  - It does not model Polymarket's fee.
  - Its own docs say live Polymarket order entry has not been run with a funded wallet. [F, §5]
- **Recommended architecture:**
  - Python owns the decision, paper execution, risk, settlement and, later, live execution through the official Polymarket Python SDK.
  - Monte is optional, for recording and for simulating maker queues.
  - Humans approve stage changes, not individual trades. [§9]
- **Falsify cheaply first.** All three experiments run on public history, so the taker idea can be kept or killed within weeks, before any shadow run. [§8]
  - E1 replicates settlement.
  - E3 tests whether a structural model beats the market mid out of sample.
  - E4 is a backtest that includes costs and latency.
- **Hosting:** Polymarket's matching engine is in London, but the UK is close-only on the API. Host any trading process in a region where the API is permitted; Polymarket names AWS eu-west-1 (Ireland) as the closest. Confirm with the geoblock endpoint. [F, §4.5] V1 research, recording and paper trading run on the owner's local machine. The hosting region is decided before live trading, and before shadow if local uptime falls short of G4's 99%.

**Verdict: plausible but unproven.** The likeliest research outcome is that the simple taker strategy is rejected. The maker track is more promising, and harder. Run the cheap experiments before building anything for live use.

---

## 2. Strategic viability

### 2.1 Who is on the other side

Before fees this is a zero-sum game between four groups:

- **Directional retail traders.** They are the only plausible source of an edge.
- **Market makers.** They pay no fee and can earn maker rebates. After KYC they can co-locate in eu-west-2, next to the matching engine. [F]
- **Fast takers** reacting to Binance and Coinbase moves.
  - Polymarket holds marketable orders on selected crypto up/down markets for a short delay, reported at about 150 ms. [F]
  - The taker cannot cancel during the hold. Resting makers presumably can, which is the usual purpose of such a delay. [A]
- **Large takers.** Once their 30-day weighted volume passes $200k they earn taker rebates of 10–60% of fees, so their costs are lower than ours. [F]

Results of our 14-day study of public trades (Polymarket Data API v2):

| Group | Net PnL / notional | Reading |
|---|---|---|
| All BTC takers | −2.2% (±0.46%) | Clearly negative after fees |
| All SOL takers | −0.79% (±0.78%) | Indistinguishable from zero |
| "Always-on" BTC taker wallets | +1.16% before fees, −0.44% after | The best systematic takers have a small gross edge, and fees remove it |

### 2.2 The cost hurdle and the sample-size problem

The taker fee per share at price `a` is `rate · a · (1 − a)`. The rate is 0.05 for BTC 5m and 0.01 for SOL. [F]

| Ask | BTC fee (¢/share) | BTC break-even p | SOL fee (¢/share) | SOL break-even p |
|---|---|---|---|---|
| 0.10 | 0.45 | 0.1045 | 0.09 | 0.1009 |
| 0.30 | 1.05 | 0.3105 | 0.21 | 0.3021 |
| 0.50 | 1.25 | 0.5125 | 0.25 | 0.5025 |
| 0.70 | 1.05 | 0.7105 | 0.21 | 0.7021 |
| 0.90 | 0.45 | 0.9045 | 0.09 | 0.9009 |

Three more costs come on top of the fee:
- half the spread, measured against the mid (at least 0.5¢ when the spread is one 1¢ tick);
- slippage through the book on larger orders;
- adverse price movement during the taker delay and our own network latency.

So against the mid, a BTC taker near 50¢ needs roughly **2–3 points** of probability edge before making any profit. [A, until T14 and E4 measure it]

A bet at about 50¢ has a per-share standard deviation of about 0.5. Showing a mean edge `e` at three standard errors therefore needs `n ≈ (1.5 / e)²` independent bets. Bets in the same window share one outcome, so count windows, not fills.

| Edge per share | Bets needed | BTC days if every window had a bet (lower bound) |
|---|---|---|
| 1¢ | ~22,500 | ~78 |
| 2¢ | ~5,600 | ~20 |
| 3¢ | ~2,500 | ~9 |

**Consequence:** a few weeks of shadow trading cannot prove a 1–2¢ edge. Historical backtests must carry the statistical burden. Shadow mode tests the implementation and the fill assumptions.

### 2.3 Candidate sources of edge

| # | Source | Why it might exist | Why it might not | Test | Prior |
|---|---|---|---|---|---|
| 1 | **Maker quoting** around a model fair value | No fee and possible rebates; the taker delay probably lets resting quotes be cancelled [A]; retail crosses the spread | Co-located competitors hold queue priority; our fills skew to adverse moves; our cancels are slower | E5 | Medium-low |
| 2 | **TWAP settlement structure** | Settlement averages the last 60 s. Late in the window much of that average is already fixed, so the outcome is more certain than a point-price view suggests (§6.2). Retail traders may price it as a point price | Obvious to quant bots, so it may already be priced in | E3, τ < 90 s | Low-medium |
| 3 | **Calibration at extreme prices** (favourite–longshot bias) | Common in betting markets, and the fee is small at the extremes | Spread and tick size dominate there; bots arbitrage it | E3, reliability by price bucket | Low-medium |
| 4 | **Early-window over-reaction**, or anchoring at 50¢ | Behavioural | 5-minute crypto returns are close to a random walk | E3, τ > 180 s | Low |
| 5 | **Latency arbitrage** on CEX moves | – | Taker delay, co-located makers, our location | Not pursued | ≈0 for us |
| 6 | **Cross-market consistency** (5m vs 15m vs 1h; Up + Down asks below $1) | – | The books mirror each other and bots already enforce it | V2 at most | Low |

The market mid pools everyone's information, including the fastest bots'. A slow participant can beat it in only two ways:
- by exploiting a **systematic bias** (sources 2–4);
- by **providing liquidity** (source 1).

It cannot beat it by learning something sooner.

### 2.4 What would make the idea fail

1. **No informational edge.** The market mid is at least as good as our best model in every slice, so E3 fails. A taker then pays costs for nothing.
2. **The edge needs latency we can't reach.** E4 is positive at 50 ms but negative at the 300–1,000 ms we can actually achieve.
3. **No capacity.** The edge exists, but only a few dollars per window are available at our price. SOL is the likely case.
4. **The regime moves faster than we can re-validate.** In four months the fees (BTC changed 2026-11-20), the matching engine (NEX from 2026-12-14) and the settlement rule have all changed. An edge that decays faster than we can confirm it is useless.
5. **Tax and law.** Consider India's virtual-digital-asset regime as commonly described: 30% on gains from each transfer, with losses neither deductible nor offset. Under it, a binary bet at price `a` breaks even only at win probability `a / (a + 0.7(1 − a))`, before fees:

   | Price | Market-implied p | Break-even p after tax | Edge needed |
   |---|---|---|---|
   | 0.20 | 0.20 | 0.263 | +6.3 pts |
   | 0.50 | 0.50 | 0.588 | +8.8 pts |
   | 0.80 | 0.80 | 0.851 | +5.1 pts |

   If these rules apply to Polymarket positions, the strategy is uneconomic at any realistic edge. Two questions need professionals (task T01): whether the rules apply, and whether India's 2025 online-gaming law or the reported MeitY blocking orders cover Polymarket. The research can go ahead without those answers; a live path cannot.

---

## 3. Facts, hypotheses, assumptions and open decisions

### 3.1 Facts [F] (checked 2026-12-18/19)

| ID | Fact | Source |
|---|---|---|
| F1 | **Contract.** Up pays $1 if the Chainlink 60-s TWAP at window end is ≥ the window's start reference (`priceToBeat`); ties go Up; otherwise Down pays $1. **Market data.** Slugs are `btc-updown-5m-{start_ts}` and `sol-updown-5m-{start_ts}`; 288 windows per coin per day; listed about 24 h ahead; resolved about 27 s after the end; outcome fields are Gamma `eventMetadata.priceToBeat` and `finalPrice` | Market rules; Gamma API |
| F2 | **Fees.** Taker fee is `C × feeRate × p × (1 − p)`. Rates: 0.05 for BTC 5m/15m, 0.01 for all other crypto. Makers pay nothing. Fees are computed in USDC, and a market buy's amount is the pre-fee figure | `docs.polymarket.com/trading/fees`; `/trading/place-orders` |
| F3 | **Rebates.** Taker rebates depend on 30-day weighted volume, `notional × (1 − price)`: $200k → 10%, $1M → 25%, $4M → 40%, $10M → 50%, $75M → 60%. Maker rebates also exist | Polymarket docs |
| F4 | **Taker delay.** Selected crypto up/down markets hold taker orders for a short delay, about 150 ms observed. The order can't be cancelled or replaced during the hold and is re-checked at the end | `/concepts/order-lifecycle` |
| F5 | **Order rules.** Tick size is 0.01, falling to 0.001 near the extremes; the minimum size is 5 shares | Market data |
| F6 | **Geography.** Matching runs in AWS eu-west-2 (London). The UK, US, Germany, France, Belgium, Italy, Poland, Singapore, Australia and others are close-only on both the website and the API. Ireland, the Netherlands, Japan and South Korea are close-only on the website only. Polymarket names eu-west-1 as the closest unrestricted region. KYC'd traders can co-locate in eu-west-2. India is not on the list | `/api-reference/geoblock` |
| F7 | **Heartbeats.** The first accepted heartbeat arms cancel-all for that API key. Send one every 5 s; orders are cancelled after 10 s without one. There is no way to disarm it | `/trading/manage-orders` |
| F8 | **Redemption** is a client call, `redeem_positions(condition_id)`, with no deadline; it redeems both outcomes. No automatic redemption is documented | `/trading/positions/manage` |
| F9 | **PolyBolt** (`wss://ws-live-v2.polymarket.com/ws`) carries `price.crypto` and `price.crypto.twap` (60 s, provider `chainlink`). It authenticates with CLOB API credentials. The Chainlink provider also needs a Chainlink Data Streams key; the Binance and Pyth providers don't. Up to 64 subscriptions, with `seq`/`dropped` counters | Polymarket docs |
| F10 | **History.** The HF dataset `polydata5/polymarket-updown-5m-ws` covers 2026-08-21 to 2026-12-18. It is gated, licensed CC-BY-4.0, about 800 GB gzipped across 7 coins. Gaps and changes are listed in §7.2 | Dataset card; HF tree API |
| F11 | **Taker economics** as in §2.1 | Our 14-day study |
| F12 | **Monte's** capabilities and gaps as in §5 | Monte code and docs, cited there |

### 3.2 Hypotheses [H]

| ID | Hypothesis | Experiment |
|---|---|---|
| H1 | Chainlink data reproduces Polymarket's outcome in ≥ 99.5% of windows | E1 |
| H2 | A CEX proxy (Binance or Coinbase) reproduces the outcome except near the boundary, and the Chainlink–CEX basis is small and stable | E1 |
| H2b | Measuring the proxy relative to its own price at window start, `x_proxy(t) = ln(P(t) / P(t0))`, reproduces the outcome better than the raw level `ln(P(t) / K)`. Reason: `K` (`priceToBeat`) is the Chainlink price at `t0`, so the level gap between Chainlink and the proxy cancels and only the gap's change inside the window remains | E1 |
| H3 | Before the window starts, the outcome is unpredictable: about 50/50 apart from the tie rule. A large effect here signals leakage | E2 |
| H4 | A TWAP-aware structural model, blended with the mid, beats the mid on log-loss in at least one pre-registered slice | E3 |
| H5 | The mid is miscalibrated at extreme prices | E3 |
| H6 | Polymarket order-book features (imbalance, microprice) improve prediction of the **outcome** beyond price-based features | E3b |
| H7 | A taker rule with margin `m` makes money out of sample after exact fees, spread, depth and latency | E4 |
| H8 | In simulation, passive quoting with adverse-selection filters makes money, measured as markouts to settlement | E5 |
| H9 | Paper results on live data match the backtest within tolerance | E6 |
| H10 | BTC and SOL need separate parameters but not separate model forms | E3 |

### 3.3 Assumptions [A]

| ID | Assumption | Check |
|---|---|---|
| A1 | The Up and Down books mirror each other (Up ask ≈ 1 − Down bid), so one book is enough for prices | T14 data QA |
| A2 | `priceToBeat` is fixed and known at window start. `priceToBeat` equals the Chainlink price at `t0`, and is available from Gamma at or soon after `t0`. H2b depends on this. The forward recorder (T13) stores the time we first observe it | E1 |
| A3 | Aug–Nov 2026 history represents today's market despite the fee change (Nov 20) and the NEX engine (Dec 14) | Regime splits in E3/E4; forward data |
| A4 | Public trade data identifies the taker correctly (used in §2.1) | Spot-check against the book |
| A5 | Round-trip latency from the owner's local machine to the Polymarket CLOB is unknown until measured (T04a). Treat latency `L` as a parameter (250, 500, 1000 ms) in E4 and E6. The earlier estimates (100–200 ms from India, 5–20 ms from EU hosting) remain unmeasured | Measure in T04a; re-measure on the target host (T04b) |
| A6 | For small FAK orders, fills at the ask observed after latency `L` are a fair paper model | E6 would-fill checks |
| A7 | V1 holds every position to settlement | Revisit after E4 |
| A8 | A Polymarket order ID is the EIP-712 order hash, so it can be computed before posting, which helps idempotency | Check the SDK |
| A9 | Resting maker orders can be cancelled while a taker order is held | Docs or E7 |

### 3.4 Open decisions [O]

| ID | Decision | Current lean | Decided by |
|---|---|---|---|
| O1 | Predict the outcome directly, or model the price and derive the probability? | Structural model first; a direct classifier only on its residuals | E3 |
| O2 | Enter on the first signal, or wait for confirmation? | Test both as pre-registered variants | E4 |
| O3 | Which part of the window to trade | Data-driven; start with τ ∈ [15 s, 285 s] | E3, E4 |
| O4 | Hold to settlement, or exit early? | Hold in V1 | E4, then V2 |
| O5 | Order type | Taker: FAK limit at the decision price. Maker: post-only | E4, E5 |
| O6 | Edge margin `m`, sizing and limit values | `m` ≈ 2¢ for BTC to start; fixed size in paper; at most 0.25 Kelly later | E4, T23 |
| O7 | Recorder: Python, or Monte plus a rollover sidecar? | Python first; a short Monte trial | T13a |
| O8 | Live reference price: a Chainlink key, or a proxy? | **Decided (D5):** proxy only; no Chainlink key will be bought. E1 picks the variant (level-corrected CEX composite by default) | Owner (D5); E1 for the variant |
| O9 | Hosting region | Deferred. Local for V1 research, recording and early paper. Decide before shadow if local uptime is below 99%, and in any case before live | T04a, T04b |
| O10 | Whether to go live at all | Only after G0 (legal and tax) and G4 | Owner |

---

## 4. Market mechanics

### 4.1 One window

```
t0 - 24h   market listed on Gamma; token IDs known
t0         window opens; start reference (priceToBeat) fixed            [A2]
t0..T      trading, T = t0 + 300 s
T-60..T    settlement TWAP accumulates (Chainlink, 60 s)
T          trading ends
~T + 27 s  resolved; Gamma shows the outcome and finalPrice
later      we redeem winning tokens for pUSD (nobody does it for us)    [F8]
```

### 4.2 Order books

- Each outcome is a separate token with its own order book.
- A Down bid at `q` is economically an Up ask at `1 − q`, because the exchange mints and merges complete sets. So the two books mirror each other (A1).
- Tick size is 0.01, dropping to 0.001 near 0 and 1. The minimum order is 5 shares.
- Capital is locked from fill until redemption. Unredeemed winnings therefore reduce the balance available for later windows.

### 4.3 Costs of one taker trade

1. The fee: `rate · a · (1 − a)` per share.
2. Half the spread, measured against the mid.
3. Slippage through the book beyond the top level.
4. Price drift during the taker delay and our latency, plus the chance that the FAK order misses.
5. Redemption: a gasless transaction through Polymarket's relayer. [A]
6. Tax (§2.4).

### 4.4 Maker economics

- Makers pay no fee and may receive rebates.
- If resting orders can be cancelled during the taker delay (A9), a maker who reacts within roughly that delay is protected from latency-driven takers.
- That protection does not cover informed flow that isn't about speed, such as traders who understand the TWAP better than we do.
- Co-located market makers compete for the same queue position.

### 4.5 Hosting and latency

- **Regions to avoid** for any process that places orders. Each is in a jurisdiction that is close-only on the API:
  - GCP europe-west2 (London);
  - europe-west1 (Belgium);
  - europe-west3 (Frankfurt);
  - europe-west9 (Paris);
  - europe-west8 (Milan);
  - europe-central2 (Warsaw).
- **Candidate regions:**
  - AWS eu-west-1 (Ireland), Polymarket's named nearest unrestricted region;
  - GCP europe-west4 (Netherlands), which is close-only on the website but not on the API.
- **Check eligibility from the VM** with `GET https://polymarket.com/api/geoblock`, before use and periodically after, because the list changes.
- **Research and recording can run anywhere.** Hosting in an API-permitted region from day one avoids a later migration.
- **Running from India** adds about 100–200 ms. That is fine for research and for hold-to-settlement paper trading, and unsuitable for live maker quoting.

**Owner decision D1:** build and run locally first. This is consistent with the above, since research and recording can run anywhere. Two consequences: (1) the forward recorder only records live, so a sleeping or offline machine leaves permanent gaps; keep the machine awake, or move the recorder to a small always-on host that does not need to be in a permitted region; (2) paper results from a local machine use local latency, so they must not be read as the latency a permitted-region host would get. Run the geoblock check (`GET https://polymarket.com/api/geoblock`) once from the local machine and save the response.

---

## 5. Monte: what it gives us and what we build

All citations are to the local clone at `monte/`, commit `c08cd5c`. [F]

### 5.1 The six questions from the brief

**Q1. Does Monte's recorder find and roll over 5-minute markets automatically? No.**
- It records only the token IDs in `MARKET_DATA_RECORDED_INSTRUMENTS`. That can be a file, which `crates/market_data/src/config_refresh.rs` reloads every `MARKET_DATA_CONFIG_REFRESH_SECONDS` (default 60).
- A reload runs `Config::from_env()` again (`crates/market_data/src/polymarket/config.rs`), which looks up every token over REST.
- Archived or closed markets are rejected (`crates/venues/src/polymarket/mod.rs:284-292`). One expired token in the file makes the whole reload fail; the error is logged and retried, and at startup it is fatal.
- `refresh_config` only **adds** subscriptions; it never removes any (`crates/market_data/src/polymarket/mod.rs:297-335`).
- The recorder exits after 30 s without data (`SILENCE_LIMIT`, `mod.rs:52`, checked at about line 179) or after repeated failed resyncs. It records live only, so any gap is permanent.
- **We would need to build:** a sidecar that writes the next windows' tokens and prunes expired ones before they close, plus scheduled restarts to clear old subscriptions. The alternative is our own small Python recorder.

**Q2. Does it handle binary settlement ($1/$0) and redemption? No.**
- There is no redeem code anywhere in `crates/`.
- Strategy PnL is fill cash flow plus inventory marked to a configured `pnl_mark_signal` (`docs/concepts/strategies/README.md`, PnL section). It resets whenever the process starts.
- When the mark becomes invalid, the strategy pauses. That is what happens at market close, and nothing then settles the position at $1 or $0.
- **We build** settlement, redemption and PnL ledgers.

**Q3. Can Chainlink prices come in, and with what timing? Only as an external feed.**
- There is no Chainlink adapter. External values enter through `ExternalScalar` (`docs/signals/external-scalar.md`, `docs/operations/external-feeds.md`), published to NATS subject `md.<exchange>.<instrument>.<channel>`.
- **Timestamps.** `event_ts_ns` is the upstream time. `received_ts_ns` drives replay ordering and staleness and must increase monotonically. `publisher_sequence` must be strictly sequential.
- **Failure handling.** Values older than 30 s are stale. An invalid feed holds dependent Actors and cancels their orders.
- **Pyth Pro** is a native feed but needs an API key (`docs/venues/market-data/pyth.md:81`). It is a proxy, not the settlement source.
- **We build** a PolyBolt `price.crypto` client that publishes in that format (Binance or Pyth providers; no Chainlink, D5).

**Q4. Is the simulator's fill model valid for Polymarket, and does it model fees? Partly.**
- **Queue model.** In `QueueModel::Levels`:
  - our order queues behind the visible size at its level;
  - cancellations are taken mostly from the back of the queue;
  - fills come only from recorded trades;
  - latency is set with `submit_latency_to_md_ms` and `cancel_latency_to_md_ms`.

  That suits Polymarket's one-tick spreads better than a model that ignores queues. It is still only an approximation, because the data has levels but no individual orders.
- **Taker delay** is not modelled. Approximate it by adding it to submit latency.
- **Fees are a linear rate in bps** (`crates/execution/src/fees.rs:55-61`, applied at `crates/simulator/src/simulator.rs:1115`), so they cannot express `rate·p·(1−p)`.
- **No binary settlement** (see Q2).
- **Use it** for maker queue research (E5) with fees set to zero, and compute fees and settlement offline. For taker backtests our own Python simulator is simpler and exact.

**Q5. Can a Python process place orders through Monte? No.**
- The Signal Runner has "No execution path" (`docs/operations/signal-runner.md:126`).
- Orders come only from Rust Actors:
  - `Aggressor`: IOC, sent to Polymarket as FAK. It buys when ask ≤ fair·(1 − bid_edge_bps/1e4).
  - `Quoter`: passive orders.
- Python can influence them only by publishing a fair value through `ExternalScalar`. Configs bind fixed instrument IDs, so a new market every 5 minutes means generating configs and restarting.
- **Model limits.** `Expression` offers exp, ln, sqrt, pow and clamp but no erf (`docs/signals/expression.md`), so Φ needs an approximation. `TreeEnsemble` can load XGBoost models, including `binary:logistic`.
- **Conclusion:** keeping the decision in Python means either (a) Python decides and places orders itself through the Polymarket SDK, or (b) Python publishes a fair value and a Rust Aggressor runs with Monte's risk checks. Option (b) inherits all the gaps in Q1, Q2, Q6 and §5.2.

**Q6. Which token is the instrument, and how are the two sides linked? Each outcome token is its own instrument.**
- Instrument IDs have the form `POLYMARKET.<SLUG>_<OUTCOME>_<HASH8>`.
- Up and Down are linked only through `condition_id` in `MarketDefinition` (`crates/venues/src/polymarket/mod.rs:70-110`). The Monte strategy has no built-in Up+Down pairing.
- Each live Polymarket venue is bound to one `instrument` and one `token_id` (`crates/runtime/src/polymarket.rs:78-88`).
- Polymarket keys are `KeyUse::Unshared` (`crates/config/src/lib.rs:469-471`). Under `KeyUse::can_share` (`crates/config/src/key_use.rs`), two Polymarket venues in one multi-venue strategy cannot share a key.
- Wallet locks are held exclusively by one process (`crates/runtime/src/wallet_lock.rs:1-16`; claimed at `crates/runtime/src/polymarket.rs:110-116`).
- **Consequence:** one wallet can trade only one outcome token at a time. Trading both Up and Down needs two funded wallets, which splits the capital, or Rust changes. Polymarket has no shorting, so a "Down" view can't be expressed by selling Up without holding Up shares.

### 5.2 Other findings

- **Live fee accounting uses an outdated model.**
  - `crates/venues/src/polymarket/orders.rs:171-190` computes `fee = (fee_rate_bps / 1e4) · min(p, 1 − p) · qty` and takes buy fees out of the share count.
  - Its unit test (around line 1036) uses `fee_rate_bps = "1000"`: buying 10 shares at 0.80 books a 0.20 fee and leaves 9.75 shares. Under today's formula the fee is 0.08, charged in USDC.
  - Polymarket now describes that field as a legacy flag (1000 or 0).
  - If the user stream still sends 1000, Monte overstates fees by `2/max(p, 1−p)` for BTC (2–4×: 4× at 50¢, 2.5× at 80¢) and `10/max(p, 1−p)` for SOL (10–20×), and miscounts shares.
  - **Treat Monte's fee and position numbers as untrusted.**
- **Order entry.**
  - Order types are GTC, post-only and IOC/FAK.
  - There are no client order IDs.
  - Startup makes several REST calls, and the tick size is fixed in config.
  - The docs say live order placement "has not yet been run with a funded Polygon wallet from an unblocked region". Signing and the order lifecycle were tested only against a fake server (`docs/venues/order-entry/polymarket.md:29`).
- **pUSD allowance.** From 2026-12-29 the NEX engine rejects orders from wallets with only a partial pUSD allowance, so every exchange contract needs the maximum approval (`docs/venues/order-entry/polymarket.md:27`). This applies to any live path, including the SDK.
- **Runtime.** Rust 1.95+ and Python 3.10+; production assumes Linux under systemd.
- **Research rules in `AGENTS.md`:** at least 100k rows, chronological splits, and forward out-of-sample testing. These match our gates.

### 5.3 Fit matrix

| Need | Monte today | V1 choice |
|---|---|---|
| Record CEX order books | ✅ Binance, Coinbase, Hyperliquid, … | Monte or Python (T13a decides) |
| Record Polymarket books and trades | ⚠️ yes, but no market rollover | Python recorder, or Monte plus a sidecar |
| Chainlink, settlement-grade | ❌ external feed only | None (D5). CEX proxy live; Chainlink-derived values only from Gamma (`priceToBeat`, `finalPrice`) and the HF data |
| Structural model (Φ, TWAP) | ⚠️ needs an erf approximation | Python |
| ML models | ✅ TreeEnsemble | Python (sklearn/LightGBM), export later if needed |
| Taker backtest with exact fees | ❌ linear fees, no settlement | Python simulator |
| Maker queue simulation | ✅ queue model, approximate | Monte, with fees set to zero |
| Decision with YES/NO/HOLD reasons | ❌ | Python |
| Settlement, redemption, PnL | ❌ | Python |
| Live order entry | ⚠️ not tested with a funded wallet, fee model outdated | Official Python SDK |
| Risk limits | ✅ generic notional/position checks | Python risk engine; Monte's too if we use it |

---

## 6. Probability model

### 6.1 Target and notation

- Window `[t0, T]`, with `T = t0 + 300 s`; time remaining `τ = T − t`.
- `K` is the start reference (`priceToBeat`) and `S(t)` the settlement reference price (Chainlink).
- Work in log distance from the start: `x(t) = ln(S(t) / K)`.
- Outcome `Y = 1` when the 60-second TWAP ending at `T` is ≥ `K` (ties count as Up).
- Model `P(Y = 1 | information at t)`. Down is `1 − P`.

### 6.2 B1: a digital option that accounts for the TWAP

**Model.** Over 5 minutes, treat `x` as a driftless random walk with per-second volatility `σ`. Settlement depends on the **average** of the last 60 seconds, not on the final price.

| Phase | Mean of settlement average | SD of settlement average | `p_up` |
|---|---|---|---|
| `τ ≥ 60` (averaging not started) | `x(t)` | `σ·√(τ − 40)` | `Φ(x(t) / (σ√(τ−40)))` |
| `τ < 60` (inside the average) | `(I + τ·x(t)) / 60` | `σ·τ^1.5 / (60·√3)` | `Φ(mean / sd)` |

`I = ∫ x(u) du` over the elapsed part of the averaging window, which is already fixed. The derivation is in Appendix A.

**Late-window certainty.** Inside the last minute, part of the average is already fixed and what's left moves less than the spot price. Late in the window the outcome is therefore much more certain than a point-price digital suggests:

| τ (s) | 240 | 120 | 60 | 30 | 10 |
|---|---|---|---|---|---|
| SD of the average ÷ SD of the point price | 0.91 | 0.82 | 0.58 | 0.29 | 0.10 |

A trader who prices it as a point digital is badly wrong in the last minute. Whether anyone actually does is hypothesis H4 (source 2 in §2.3).

**Known gaps in B1:**
- fat tails and jumps (fix with a Student-t or an empirical CDF of standardised moves);
- `σ` estimation error;
- how Chainlink samples and rounds prices;
- the basis between Chainlink and exchange prices;
- the exact definition of the start reference.

Calibration (§6.6) absorbs what the formula misses.

### 6.3 Inputs

- **`σ`.** An exponentially weighted moving average of 1-second log returns of the reference, with half-lives of 5–30 minutes chosen in walk-forward. Multiply by an hour-of-week seasonal factor fitted on training data only, then apply a floor and a cap. As a diagnostic, compare it with the `σ` implied by the market mid.
- **`x(t)`.** Our best live estimate of the Chainlink reference, relative to `K`:
  - Not used: PolyBolt `price.crypto` with provider `chainlink`. It needs the paid key, which we won't buy (D5).
  - Default: level-corrected proxy. `x(t) ≈ ln(P(t) / P(t0))`, where `P` is a CEX composite (Binance first). This removes the level gap between Chainlink and the CEX at `t0` (H2b). Residual error is the change in the gap during the window.
  - Alternative to compare in E1: `x(t) ≈ ln(P(t) / K)` plus an EWMA of the Chainlink-minus-composite basis.

  The running integral `I` and the settlement average use the same `x(t)`. The alignment of `P(t0)` with the true `t0` timestamp matters; E1 measures the sensitivity to 1 s and 2 s misalignment.
- **`I`.** The running integral of the reference over the elapsed part of the averaging window. Check it against the HF reference TWAP stream (Aug 21 – Nov 30). PolyBolt's live TWAP uses the Chainlink provider, which needs the key (D5).

### 6.4 B0: the market benchmark

- `B0` is the mirrored mid of the Up book: `(bid + ask) / 2`, after checking it against the Down book (assumption A1).
- It pools everyone's information, including the fastest bots'. **Every model is judged by whether it beats B0, not by accuracy alone.**

### 6.5 B2: blend, encompassing test and ML on residuals

- **B2** is `logit p = β0 + β1·logit(B1) + β2·logit(B0)`, optionally with interactions by τ bucket. It is fitted walk-forward.
- **Encompassing test.** If `β1` is not significantly above 0 once B0 is included, our model adds nothing the market doesn't already know. The taker track then dies (E3).
- **Calibration of B0.** Fit `logit p = a + b·logit(B0)`:
  - `b > 1` means the market is under-confident;
  - `b < 1` means it is over-confident, the favourite–longshot pattern (H5).
- **ML only after E3 passes.**
  - Model: gradient boosting (LightGBM) on B2's **residuals**, with few features and monotone constraints where they make sense.
  - Candidate features:
    - τ;
    - order-book imbalance;
    - microprice minus mid;
    - order-flow imbalance;
    - exchange returns over 1, 5, 15 and 60 s;
    - the `σ` ratio;
    - spread and depth.
  - It must beat B2 out of sample with a confidence interval that excludes zero (E3b); otherwise it is dropped.
  - **We try plain logistic features before boosting.** Many correlated indicators are a liability, not an asset.

### 6.6 Leakage controls and calibration

**Leakage controls**
- **Join data as of the time we received it**, not the time the source stamped it. Decide at `t`, execute at `t + L`.
- **Labels** come from Gamma's resolution. Our own TWAP reconstruction is used only to check them (E1).
- **Walk forward** by week, purge windows that span a fold boundary, and leave a 1-day gap between training and test.
- **Fit everything on training folds only:** seasonal factors, scalers and calibration maps.
- **Fix exclusion rules up front** for halts, gaps and disputed resolutions. No dropping of awkward windows after the fact.
- **Pre-register** slices, thresholds and metrics before touching validation data (T23). Use the validation set **once**.

**Calibration**
- Measures:
  - reliability diagrams with 10–20 bins;
  - Brier score with Murphy decomposition (reliability, resolution, uncertainty);
  - log-loss;
  - expected calibration error (ECE).
- Recalibrate with Platt scaling or isotonic regression fitted on walk-forward folds.
- Track calibration by coin × τ bucket × price bucket.

### 6.7 BTC vs SOL, and direct vs structural

- **BTC vs SOL (H10).** Use the same model form with separate parameters: `σ` dynamics, basis and `β`. If SOL's sample is thin, pool the `β` estimates with coin interaction terms.
- **Direct vs structural (O1).** The structural model derives the outcome probability from a price model.
  - It handles time remaining and distance from the strike naturally.
  - It has few parameters and can be explained.
  - A direct classifier is allowed only as a residual correction on top of it.

---

## 7. Data plan

### 7.1 Sources

| Source | Contents | Use | Access |
|---|---|---|---|
| HF `polydata5/polymarket-updown-5m-ws` | Polymarket book and trade WebSocket messages, the reference-price stream (`rtds`), market metadata | E0b–E5 | Gated, free, CC-BY-4.0. BTC+SOL is about 0.5–0.65 TB gzipped (BTC books 3–9 GB/day, SOL 0.5–1.1 GB/day) |
| Gamma API | Market list, token IDs, `priceToBeat`, `finalPrice`, outcome | Labels, E1, rollover | Free. Public, no key (owner checked 2026-12-20) |
| Polymarket Data API | Trades with wallet addresses | E0b, taker and maker study | Free |
| CLOB REST / WebSocket | Live books and trades | Forward recorder | Free. Public, no key (owner checked 2026-12-20) |
| PolyBolt `price.crypto(.twap)` | Chainlink / Binance / Pyth prices | Binance and Pyth only, for the recorder (T13); not the live reference | CLOB API credentials. The Chainlink provider also needs a paid Data Streams key, which we won't buy (D5). The Binance and Pyth providers do not need it |
| Binance public data | 1-second klines and aggTrades | `σ`, proxy for `x` | Free |
| Coinbase / other exchanges | Trades and L1 | Composite proxy | Free, optional |
| Pyth Pro / Tardis | Proxy price; historical exchange books | Not needed for V1 | Key / paid |

### 7.2 Known regimes and gaps in the HF data

| Period (2026) | What the data contains | Impact |
|---|---|---|
| Aug 21 – Nov 9 | Reference stream is a 30-s TWAP (settlement used the 60-s TWAP from Aug 14) | Reconstruct the 60-s TWAP; E1 measures the error |
| Nov 10 – Nov 30 13:50 UTC | 60-s TWAP stream | Best period for E1 |
| From Nov 20 | Current BTC fee schedule | E4 fees are exact only from here; earlier periods use current fees as a counterfactual |
| Nov 30 – Dec 16 | No reference prices | Binance proxy needed |
| From Dec 14 | NEX matching engine; BTC book stream missing 4.8–13% of changes; halt on Dec 14 06:05–07:55 UTC | Flag book quality; new regime |
| From Dec 16 | Binance and Pyth only, no Chainlink | Proxy only |

At window boundaries, messages from two markets are interleaved, so always split by the `market` field.

The Nov 10 – Nov 30 Chainlink reference stream is the data used to measure the Chainlink–CEX basis for H2 and H2b, so no paid key is needed for that measurement.

### 7.3 Splits

| Split | Period | Use |
|---|---|---|
| Pilot | Nov 3 – Nov 16 | Build the reducer, E1, first look at B1. Inside the development period on purpose |
| Development | Aug 21 – Nov 19 | Walk-forward fitting and selection, weekly folds |
| Validation | Nov 20 – Nov 30 | **Used once**, after pre-registration; current fee schedule |
| Robustness | Dec 1 – Dec 18 | New engine, proxy reference; checks the direction of results only |
| True hold-out | Our forward recording (T13) onward | The only data no decision has seen |

### 7.4 Reduction and storage

- **Reduce one day at a time:** download, reduce, then delete the raw file. Run it on the VM, not the laptop.
- **Output 1-second snapshots per window:**
  - Up book: L1–L5 prices and sizes, with the Down book mirror check;
  - aggressor-side trade volume;
  - reference price and TWAP;
  - exchange price.

  Also produce one label row per window from Gamma.
- **Size:** about 288 windows × 300 s × 2 coins × 120 days ≈ 21M rows, a few GB of Parquet. Query it with DuckDB.
- The forward recorder writes the **same schema**, so every experiment runs unchanged on hold-out data.

### 7.5 Forward recorder (start early)

- **What it records:**
  - Polymarket books and trades for the current and next windows, rolling over automatically using Gamma;
  - Binance and Coinbase L1 and trades;
  - PolyBolt Binance and Pyth prices (no Chainlink, D5);
  - Gamma resolutions.
- **Data quality:**
  - receive timestamps from a chrony-synced clock;
  - per-stream sequence numbers;
  - logs of gaps and reconnects;
  - a daily completeness report.
- **Why early:** it is our only true hold-out and our only data after Dec 18. Every week it runs before shadow mode is a week of hold-out we don't have to wait for.

---

## 8. Validation plan and gates

| Exp | Question | Method | Go | Stop |
|---|---|---|---|---|
| **E0b** | Who wins today, and where? | Re-run the taker/maker study on HF and Data API trades, by coin × τ bucket × price bucket, after fees | Descriptive; points E3 at promising slices | – |
| **E1** | Can we reproduce settlement? | Rebuild the TWAP outcome and compare with Gamma; measure how often each exchange proxy agrees. Report agreement for three proxies: raw level `ln(P/K)`, level-corrected `ln(P(t)/P(t0))`, and raw plus EWMA basis. Break results out by \|x\| at τ = 60, 30 and 10 s, since the late window is where proxy error matters most | **G1:** ≥ 99.5% agreement with the Chainlink reconstruction | < 97%: stop and fix the definition first |
| **E2** | Leakage sanity check | Predict the outcome with information from before `t0` | AUC within noise of 0.5 | Any real pre-start predictability means a bug |
| **E3** | Do B1/B2 beat the market mid? | Walk-forward on development data, then validation once. Log-loss and Brier difference against B0 with day-block bootstrap CIs. Encompassing test of `β1`. Only pre-registered slices | **G2:** B2 beats B0 with a CI excluding 0 in ≥ 1 pre-registered slice, **and** the implied edge in that slice exceeds the cost hurdle | No slice beats the mid: the taker track stops (the maker track may continue) |
| **E3b** | Do order-book features help? | Add order-book imbalance, microprice and order-flow imbalance to B2 | CI excludes 0 | Otherwise drop them |
| **E4** | Does the taker rule profit after costs? | Simulate FAK orders against the recorded book at `t + L + delay`, for `L` ∈ {250, 500, 1000} ms; exact fees; depth; hold to settlement | **G3:** net PnL CI > 0 at `L = 500 ms`; positive in ≥ 2/3 of weeks; no single day > 30% of PnL; survives margin ±50% | Fails at 500 ms: the taker track stops |
| **E5** | Can passive quoting earn? | Monte queue simulator (fees = 0) or a Python simulator; pessimistic queue position and latency; markouts to settlement | **G5:** markout > 0 under pessimistic settings | Negative: the maker track stops |
| **E6** | Does live paper trading match the backtest? | Shadow run for ≥ 4 weeks, paper executor on live books | **G4:** signal rate within ±30% of backtest; would-fill rate ≥ 70% of backtest's; uptime ≥ 99%; calibration and PnL within 2 SE of backtest | Material divergence: back to research |
| **E7** | Does it work with real money? | Micro-live, official SDK, minimum size, ≥ 200 trades | **G6:** realised costs within 20% of the model; no risk incidents; PnL within the backtest CI | Any risk breach: stop |

**No Chainlink key (D5).** We won't buy Data Streams, so the CEX proxy is the only live reference and nothing replaces it where it fails. States (coin, τ, |x|) where E1 shows the best proxy disagrees with settlement too often are excluded from G2's slices and from trading. Pre-registration (T23) fixes the threshold; the starting point is 99% agreement, carried over from the removed T25a rule. Historical experiments are unaffected: they use the HF data and Gamma.

**G0 (legal and tax, T01)** blocks only live trading. Research and shadow can proceed without it.

**Statistical rules**
- Count independent **windows**, not fills.
- Bootstrap in blocks by day.
- Report every slice tested, not just the winners. Adjust for multiple comparisons, or confirm on the validation split once.
- No peeking at validation or hold-out data.

```
G0 legal/tax ─────────────────────────────────────────────────┐ (blocks live only)
E0b ─▶ E1 [G1] ─▶ E2 ─▶ E3 [G2] ─▶ E4 [G3] ─▶ E6 shadow [G4] ─┴─▶ E7 micro-live [G6]
                          │
                          └──▶ E5 maker sim [G5] ─▶ maker shadow (V2)
```

---

## 9. Architecture

### 9.1 Options

| Option | What it is | For | Against | Verdict |
|---|---|---|---|---|
| **A. Monte-native** | Rust Actor (`Aggressor` / `Quoter`); fair value from `Expression`/`TreeEnsemble` signals | Same code in replay, simulation and live; queue simulator; built-in risk checks | Needs Rust; no market rollover (config and restart every 5 min); no settlement or redemption; one token per wallet; outdated fee accounting; order entry untested with a funded wallet; no `erf` | Not for V1 |
| **B. Hybrid** | Python publishes fair value through `ExternalScalar`; a Monte `Aggressor` executes | Custom logic stays in Python; Monte's order manager | All of A's gaps, plus two systems to debug | Not for V1 |
| **C. Python service** (recommended) | One asyncio Python service handles data, features, model, decision, risk and execution: paper first, the official SDK later. Monte is optional, for recording (T13a) and maker simulation (E5) | Fits your skills; handles rollover, binary settlement, both outcomes from one wallet, exact fees; simplest to test | We build the recorder, executor and order-state handling ourselves, and must do it carefully. Python's few-ms overhead is irrelevant at our 250–1,000 ms decision timescale | **V1** |

**When to revisit A or B.** Only if all three hold:
1. G5 passes, so the edge is in maker quoting and cancel latency matters.
2. Monte's live Polymarket order entry is verified with a funded wallet.
3. We accept writing Rust for rollover, two-sided wallets and the fee model.

### 9.2 Components

```
 Host: local machine for V1 research and early paper;
       VM in an API-permitted region before live (and before shadow if uptime requires)
 ┌───────────────────────────────────────────────────────────────────────────────────┐
 │ recorder ──▶ Parquet (raw + 1-s) ──▶ daily batch: reduce, label, refit, reports    │
 │                                                                                   │
 │ decision service (one asyncio process, the single ledger writer)                  │
 │   state ─▶ model (B2) ─▶ decision ─▶ risk (veto) ─▶ executor (paper | SDK)        │
 │                                                        │                          │
 │                             SQLite ledger: signals, decisions, orders, fills,     │
 │                             settlements, redemptions, model and config versions   │
 │                                                                                   │
 │ watchdog: liveness, data freshness, loss limits, kill flag, cancel-all            │
 │ alerts: Telegram / email                                                          │
 └───────────────────────────────────────────────────────────────────────────────────┘
   inputs: Polymarket CLOB WS · PolyBolt · Binance/Coinbase · Gamma
```

- **Processes.**
  - **Recorder:** separate, so trading never blocks recording.
  - **Decision service.**
  - **Watchdog:** separate, and able to stop trading.
  - **Daily batch:** cron.
  - The local host appears to be Windows. Linux-specific items (chrony, systemd) have local equivalents: a clock-skew check against NTP at startup, and Task Scheduler or WSL2 for process supervision. Use WSL2 for Linux-oriented tooling.
- **Storage.** SQLite in WAL mode for the ledger; Parquet and DuckDB for market data and analysis.
- **Traceability.** Every decision records the hashes of the model artifact and the config.

### 9.3 Duplicate, stale and failed orders

- **Idempotency key `(coin, window_start, side)`.** At most one entry per coin per window in V1. Write the intent to the ledger before acting.
- **Decision TTL.** Each decision has an `as_of` timestamp (its newest input) and expires 300–500 ms later. The executor rejects expired decisions.
- **Order type.** FAK limit orders at the decision price; never unbounded market orders. Size is capped by visible depth at that price.
- **Unknown outcomes.** Persist the signed order and its hash (A8) before posting. On a timeout or unknown response, query orders and trades **before** any retry. Never retry blind.
- **Reconciliation** every 10 s: open orders, outcome-token balances and cash. Any mismatch stops new entries.
- **Startup** sequence: cancel all, reconcile, then trade.
- **Heartbeat.** Live mode only (F7). If the service dies, Polymarket cancels resting orders within 10 s.
- **Clock.** chrony keeps time. Refuse to trade if skew exceeds 50 ms.

### 9.4 The role of AI

- **Outside the trading loop.**
  - Read-only access to the ledger and data.
  - No keys and no network route to order entry.
  - It cannot change limits or configs.
- **Uses:**
  - written daily and weekly reports;
  - triaging anomalies, such as calibration drift or unusual books;
  - explaining a past decision from its stored features;
  - researching market events;
  - reviewing code and experiments.
- **No LangGraph in V1.** Reconsider it only for a multi-step research agent, never in the decision path.

### 9.5 "Hybrid execution", reconsidered

- **Per-trade manual approval doesn't work here.** Edges last seconds inside a 5-minute window. Approval latency destroys them and adds selection bias.
- **What humans approve instead:**
  - stage changes (paper → shadow → micro-live → scale);
  - model versions;
  - limit and config changes;
  - gate decisions.
- **Paper mode.** Every signal is tagged:
  - **AUTO:** edge ≥ `m_auto` and all checks pass;
  - **REVIEW:** `m` ≤ edge < `m_auto`, or an unusual flag;
  - **HOLD.**

  REVIEW signals are reviewed afterwards. Their realised outcomes show whether the thresholds are right.
- **Live mode.** REVIEW becomes HOLD (skip and log). Pause, resume and kill are always available to a human.

---

## 10. Decision policy (paper V1)

Evaluated on every book update, at most every 250 ms, per coin, while `τ` is in range:

1. **Probability.** `p_up` is the calibrated B2 probability; `p_down = 1 − p_up`.
2. **Price.** For each side, `a_s` is the volume-weighted ask for `n` shares from that side's own book, cross-checked against the mirror (`1 − bid` of the other side).
3. **Net edge** per share:
   - `edge_s = p_s − a_s − rate·a_s·(1 − a_s) − reserve(τ, σ, L)`.
   - The reserve covers expected drift over latency and the taker delay, plus a model-uncertainty margin per slice.
4. **Decision.** Take the side with the larger `edge_s`. If `edge_s ≥ m` and every filter passes, **BUY** that side with a FAK limit at `a_s`. Otherwise **HOLD**.
   - `m` is pre-registered in T23, starting near 2¢ for BTC; SOL is decided after E4.
5. **Filters, all mandatory:**
   - `τ` in [15 s, 285 s];
   - spread ≤ 2 ticks;
   - depth ≥ 3× `n` at the limit;
   - book ≤ 2 s old with no sequence gap;
   - reference prices fresh;
   - clock skew ≤ 50 ms;
   - model healthy;
   - no existing position for this coin and window;
   - risk engine approves.
6. **Sizing.**
   - Paper: fixed `n` (10 shares).
   - Later: Kelly for a binary bought at cost `c` (price plus fee) is `f* = (p − c) / (1 − c)`. Use **¼-Kelly on the lower confidence bound of `p`**, always inside the hard caps.
7. **Entry timing (O2).** Pre-register two variants: enter on the first signal, or wait for confirmation (the edge holds for `k` consecutive evaluations).
8. **Exit.** Hold to settlement in V1 (A7).
9. **Reason codes.** Every BUY and HOLD records its reason codes with all features, prices and model and config hashes. Codes:
   - `EDGE_BELOW_MARGIN`, `SPREAD_WIDE`, `DEPTH_THIN`;
   - `BOOK_STALE`, `REF_STALE`, `CLOCK_SKEW`;
   - `TAU_OUT_OF_RANGE`, `ALREADY_POSITIONED`;
   - `RISK_LIMIT`, `MODEL_DISABLED`, `KILL_SWITCH`, `DECISION_EXPIRED`.

---

## 11. Risk framework

### 11.1 Principles

- **The risk engine has absolute veto.** It is a separate module that is independent of the model and can block any trade.
- **Fail closed.** Missing or unclear data means HOLD.
- **Limits change only with human approval.** They live in config with a hash on every decision, and a change takes effect only on restart.
- **Getting out is never blocked.** Cancelling, reconciling and redeeming are always allowed.

### 11.2 Position and loss limits

| Limit | Paper / shadow | Micro-live (E7) |
|---|---|---|
| Bankroll | Virtual $1,000 | Wallet funded with ≤ $200 and nothing more |
| Size per trade | 10 shares | 5–10 shares (minimum is 5) |
| Entries per coin per window | 1 | 1 |
| Up and Down in the same window | Forbidden | Forbidden |
| Open exposure (cost at risk) | $100 virtual | ≤ $30 |
| Daily loss | Tracked | $20, then halt until the next UTC day |
| 7-day drawdown | Tracked | $50, then halt and human review |
| Order rate | ≤ 6 per minute | ≤ 6 per minute |
| Consecutive rejects or errors | 3, then pause 10 min | 3, then halt |

### 11.3 Market-quality gates

- Spread ≤ 2 ticks.
- Depth at the limit ≥ 3× the order size.
- Book ≤ 2 s old, with no sequence gap since the last snapshot.
- Market active and not closed; tick size known.
- Up and Down books consistent: `|Up ask − (1 − Down bid)|` ≤ 1 tick.
- `τ` in [15 s, 285 s].

### 11.4 Data-quality gates

- Exchange prices ≤ 500 ms old; clock skew ≤ 50 ms. There is no live Chainlink feed to check (D5).
- No NaN features. `σ` between its floor and cap.
- A jump in the reference basis beyond `k` SD triggers HOLD.
- `priceToBeat` known and confirmed against Gamma.

### 11.5 Model health

- **Auto-disable:** if rolling log-loss over the last 500 windows is worse than B0, HOLD everything until a human reviews it.
- **Alert** when calibration drifts beyond the pre-set ECE threshold.
- Only approved model hashes may run.

### 11.6 Execution and key safety

- The rules in §9.3, plus:
  - limit prices that never cross the decision price;
  - a maximum size per order;
  - a rate limiter.
- **A dedicated trading wallet** holding only the micro-live bankroll. Main funds are kept elsewhere.
- **Keys** live in environment variables or a secret manager on the VM, never in the repo, logs or chat. Monte's docs follow the same rule.
- **Live mode refuses to start** unless:
  - the geoblock check from the host passes;
  - the pUSD allowance and SDK setup are verified.

### 11.7 Kill switch (layers)

1. **Manual:** a kill flag or CLI command, checked every loop, stops new orders and cancels everything.
2. **Watchdog:** a missed service heartbeat (> 5 s), stale data, a breached limit or a reconciliation mismatch sets the flag and cancels everything through the SDK.
3. **Exchange heartbeat (live):** with no heartbeat for 10 s, Polymarket cancels resting orders.
4. **Financial:** the small wallet caps the worst case.
5. **Alerts:** every halt, burst of rejects or mismatch notifies a human.

### 11.8 Operations

- Run under systemd with restart limits. A restart loop stays halted.
- Alerts for time sync, disk space and log volume.
- Deploy only tagged commits, and review config diffs.
- Re-check the geoblock endpoint at startup and every hour.

### 11.9 Legal and tax gate (G0)

- **Live mode needs an explicit `g0_cleared` config flag**, which a human sets after professional advice.
- **The ledger exports per-trade records** for tax filing, whatever the eventual treatment.
- **Owner decision D3 (2026-12-20):** the legal and tax question is deferred. Research and paper proceed. Live mode remains blocked by the `g0_cleared` flag, and no wallet is funded before G0 and G4.

---

## 12. Metrics and monitoring

| Area | Metrics | Breakdown |
|---|---|---|
| Prediction | Log-loss; Brier with Murphy decomposition; AUC; reliability and ECE. Always also as **skill relative to B0**: `1 − L_model / L_B0` | Coin × τ bucket × price bucket × week |
| Decisions | Signal rate; AUTO/REVIEW/HOLD mix; reason-code counts; average predicted edge at entry | Coin, τ bucket |
| Economics | Net PnL after fees; PnL per notional; **predicted EV vs realised PnL**; hit rate; max drawdown; daily Sharpe; share of PnL from the best day | Coin, week, τ bucket |
| Execution | Would-fill rate (paper) or fill rate (live); slippage against the decision price; decision-to-acknowledgement latency; reject rate; observed taker delay | Coin, time of day |
| Data and ops | Uptime; gaps; book, reference and clock staleness; reconnects; reconciliation mismatches | Daily |

- **Daily automated report:** ledger plus market data.
- **Weekly human review** against the gates.
- **Results that would otherwise go unreported** are logged and reviewed too: unprofitable slices and model variants that lost.

---

## 13. Open questions and blockers

1. **India: legality and tax (T01).** Potentially fatal (§2.4). Needs a lawyer and a CA. Deferred by owner; still blocks live.
2. **Chainlink access (T03).** Won't be purchased (D5; about $150/month, reported by owner, not verified). The proxy is the only live reference. Still open: where it is accurate enough to trade (E1; rule in §8).
3. **Settlement definition (E1).**
   - Exact TWAP sampling: which reports, how often, how rounded.
   - Exact start reference (`priceToBeat`).
4. **Taker delay.** Its exact value for BTC and SOL 5-minute markets, and whether resting orders can be cancelled during it (A9). Check the market metadata, the docs and the data (T14).
5. **The NEX engine (from Dec 14).** Did fills, delays and book completeness change? Only forward data will tell.
6. **Maker rebates.** The program's terms for these markets (affects E5).
7. **Capacity.** How many shares are actually available at edge prices (E4)?
8. **Order hashes (A8).** Can the SDK compute the order ID before posting?
9. **Hosting (T04a, T04b).** Deferred. Measure latency and run the geoblock check from the local machine (T04a); choose the region before live.
10. **Re-validation (failure mode 4).** How quickly must we re-validate after Polymarket changes fees, the engine or settlement rules? Define the rule: any announced change → return to paper until E4 is re-run on post-change data.

---

## 14. Quick answers to the brief's questions

**Strategy**
- **Predict the outcome or the price move?** Model the price, including the TWAP, and derive the probability. Use ML on the residuals later (O1).
- **Enter immediately or wait for confirmation?** Test both as pre-registered variants. Confirmation costs edge that decays in seconds (O2).
- **Trade the whole window?** Start with τ in [15 s, 285 s]. The TWAP structure points to the last ~90 s as the likeliest place for mispricing, but spreads and adverse selection peak there too. E3 and E4 by τ bucket decide.
- **Patterns specific to Polymarket?** The candidates are in §2.3; E0b and E3 test them.
- **Separate models for BTC and SOL?** Same form, separate parameters (H10).

**Probability and data**
- **Baseline?** B0, the market mid, is the benchmark. B1 is the TWAP-aware digital. B2 blends them.
- **What history exists?** The HF dataset (Aug 21 – Dec 18), Gamma labels, Binance public data, and our own forward recording.
- **How much is enough?** The development period has about 26k windows per coin. Showing a 2¢ edge needs about 5.6k independent bets (§2.2).
- **Look-ahead bias and leakage?** See §6.6.
- **Calibration?** Platt scaling or isotonic regression fitted walk-forward; reliability per slice.
- **Does order-book data help?** Unknown. It is plausible for very short moves and unproven for 5-minute outcomes (H6, E3b).

**Trading and execution**
- **Minimum net edge?** Pre-registered from E4, starting near 2¢ for BTC after all costs.
- **Order type?** Taker: FAK limit. Maker (later): post-only with fast cancels.
- **Hold or exit early?** Hold to settlement in V1. Early exit needs its own model.
- **Non-linear fees and slippage?** Exact fee per fill, volume-weighted price over depth, and a latency drift reserve.
- **Duplicates, stale decisions and failures?** See §9.3.

**Architecture**
- **What should Monte do?** Optionally record data and simulate maker queues. It is not the V1 runtime.
- **What do we build?** Rollover, the proxy reference (no Chainlink client, D5), model, decision, risk, executor, ledger, settlement and redemption.
- **ML in V1?** No. Statistical baseline first.
- **LangGraph?** No.
- **Simplest architecture that can grow?** Option C (§9).

**Evaluation**
- **Evidence before automation?** G1–G4, plus G0 for anything live, then G6 before increasing size.
- **Edge or randomness?** Pre-registration, day-block bootstrap, counting windows, a true hold-out, multiple-testing control, and the sample-size table.
- **Is it worth deploying?** Net PnL CI > 0 at realistic latency, skill over B0, and paper results that match the backtest.

---

## Appendix A: Formulas

| # | Item | Formula |
|---|---|---|
| A.1 | Taker fee (USDC) for `C` shares at price `p` | `C · r · p · (1 − p)`, with `r` = 0.05 (BTC 5m) or 0.01 (SOL) |
| A.2 | Break-even probability for a taker buy at `a` | `p* = a + r·a·(1 − a)` |
| A.3 | Net edge per share | `e = p − a − r·a·(1 − a) − reserve` |
| A.4 | Kelly fraction for a binary bought at total cost `c` | `f* = (p − c) / (1 − c)`; use ¼ of it, on the lower confidence bound of `p` |
| A.5 | Bets needed to show edge `e` (3 SE, payoff sd ≈ 0.5) | `n ≈ (1.5 / e)²` |
| A.6 | B2 blend | `logit p = β0 + β1·logit(B1) + β2·logit(B0)` |
| A.7 | Skill relative to the market | `1 − L_model / L_B0` |
| A.8 | Break-even under a 30% per-position gains tax with no loss offset (conditional) | `p·0.7·(1 − a) = (1 − p)·a`, so `p = a / (a + 0.7·(1 − a))` |

**A.9 Variance of the TWAP average.** Let `B` be a standard Brownian motion. Then `Var[(1/h)∫₀ʰ B(s) ds] = h/3`, and `Var[∫₀ʰ B(s) ds] = h³/3`.

**Case `τ ≥ 60`.** The averaging window has not started. The price first drifts for `τ − 60` seconds, then is averaged over 60 seconds:
- `Var = σ²(τ − 60) + σ²·60/3 = σ²(τ − 40)`.

**Case `τ < 60`.** We are inside the averaging window.
- Settlement: `A = (I + ∫ₜᵀ x(u) du) / 60`, where the elapsed part `I` is known.
- The remaining integral: `∫ₜᵀ x(u) du = τ·x(t) + σ·∫₀^τ B(s) ds`, whose variance is `σ²τ³/3`.
- So `sd(A) = σ·τ^1.5 / (60√3)`, with mean `(I + τ·x(t)) / 60`.
- At `τ = 60` both cases give `σ√20`, so they join continuously.

**Approximation.** The TWAP is taken in price, and we model in log price. Over 5 minutes, at moves of order 1e-3, the error is negligible. E1 confirms it.

## Appendix B: Sources

**Monte**
- Local clone `monte/` at commit `c08cd5c`. Files cited:
  - `crates/market_data/src/polymarket/mod.rs`
  - `crates/market_data/src/polymarket/config.rs`
  - `crates/market_data/src/config_refresh.rs`
  - `crates/venues/src/polymarket/mod.rs`
  - `crates/venues/src/polymarket/orders.rs`
  - `crates/runtime/src/polymarket.rs`
  - `crates/runtime/src/wallet_lock.rs`
  - `crates/config/src/lib.rs`
  - `crates/config/src/key_use.rs`
  - `crates/execution/src/fees.rs`
  - `crates/simulator/src/simulator.rs`
  - `docs/operations/signal-runner.md`
  - `docs/operations/external-feeds.md`
  - `docs/signals/external-scalar.md`
  - `docs/signals/expression.md`
  - `docs/venues/market-data/pyth.md`
  - `docs/venues/market-data/polymarket.md`
  - `docs/venues/order-entry/polymarket.md`
  - `docs/concepts/strategies/README.md`
  - `AGENTS.md`

**Polymarket documentation** (`docs.polymarket.com`, read 2026-12-18/19)
- `/trading/fees`
- `/trading/place-orders`
- `/concepts/order-lifecycle` (taker delay)
- `/trading/manage-orders` (heartbeats)
- `/trading/positions/manage` (redemption)
- `/api-reference/geoblock`
- The PolyBolt real-time data pages
- The 5-minute crypto market rules

**Polymarket APIs:** Gamma (`gamma-api.polymarket.com`), Data API (`data-api.polymarket.com`), CLOB (`clob.polymarket.com`).

**Dataset:** `huggingface.co/datasets/polydata5/polymarket-updown-5m-ws` (card and file tree).

**Our analysis:** `census.py` and `taker_study.py`, the 3-day census and 14-day taker study behind §2.1. They are kept in the session workspace, not in this repo yet.

**India (to be confirmed by professionals):**
- the virtual-digital-asset tax regime;
- the Promotion and Regulation of Online Gaming Act, 2025;
- reported MeitY blocking orders.
