# QuantumRandy Changelog

All notable research milestones and engineering changes are recorded here in reverse chronological order.

## 2026-11-29 — Open-source archival preparation

- Add MIT `LICENSE` (`Copyright (c) 2026 QuantumRandy contributors`).
- Rewrite `README.md` as a research archive summarizing Phase 0–2 results, stack boundaries, and ongoing forward observations.
- Fix `_find_sibling_repo` / `_find_workspace_root` fallback in `scripts/render_v*.py` for workspaces using `RandysLab/` instead of `RandysLab-STRICT4H/`.
- Configure `[tool.pytest.ini_options]` in `pyproject.toml`.

## 2026-11-05 — Phase 2 close-out & Phase 1 re-score

- **Phase 2a results** (`docs/PHASE2A_CROSS_SECTIONAL_RESULTS.md`): 11 factors on 922 Binance
  USD-M perpetuals; no holdout candidate; `taker_7d` is the one robust lead (net Sharpe 1.39,
  DSR 0.53 — below the 0.95 threshold under pre-committed convention A).
- **Phase 2b results** (`docs/PHASE2B_CROSS_SECTIONAL_RESULTS.md`): refined taker-flow family;
  `taker_14d` and `taker_30d` qualify under convention B (DSR 0.990, 0.998). Holdout opened
  once — both pass sign check on 55 bars (weak evidence, negative holdout rank IC).
- **Pre-registrations**: `taker_7d` forward observation started 2026-11-06; `taker_30d` forward
  observation started 2026-11-07. Both run daily via `scripts/xs_forward_taker.py`.
- **Phase 1 evidence re-score** (`docs/PHASE1_EVIDENCE_RESCORE.md`): mined vs. random comparison
  finalised; research verdict `no_edge`.

## 2026-07–08 — Research v1.3 paper observation

- `qr_v13_funding_range_norm_001` observed on BTCUSDT 4h from 2026-07-05.
- Hard stop fired 2026-08-19 at 268 fresh bars (insufficient event density).
- Observation declared complete 2026-08-24 (300 bars). Verdict:
  `research_v1_3_paper_observation_fail_return_to_research` (edge not demonstrated).
- See `docs/RESEARCH_V1_3_PAPER_OBSERVATION_REPORT.md`.

## 2026-07 — Research v1.3 (funding-adjacent scoped re-spec)

- Funding-adjacent candidate family after v1.1 and v1.2 clean negative non-funding results.
- Survivor family: `qr_v13_funding_range_norm_001`.
- Paper-observation protocol fixed and committed before observation began.

## 2026-06–07 — Research v1.0–v1.2

- **v1.0**: First Research 1.0 candidate replication gauntlet (v0.9d pending candidates);
  robustness failures, no admission.
- **v1.1**: Independent non-funding scoped family replication — clean negative result.
- **v1.2**: Failure-guided non-funding scoped candidate re-spec after v1.1 negative result —
  clean negative result.

## 2026-05–06 — Phase 1 evaluation spine and v0.9 candidates

- Phase 1 evaluation spine documented (`docs/PHASE1_EVALUATION_SPINE.md`): frozen holdout
  from 2026-09-06, sealed data policy, work-item status.
- v0.9a–d: scoped multi-factor bundle and strict candidate discovery on BTCUSDT 4h.
- Research 1.0 prerequisite verification: logic-error audit, crypto-native feature-readiness.

## Unreleased (pre-Phase 1 engineering updates)

### Factor-mining correctness

- Preserve rolling warm-up values as missing observations instead of replacing them with zero.
- Compute IC, rank IC, and directional win rate only from valid factor/forward-return pairs, and report `predictive_observations` for auditability.
- Validate operator arity and rolling-window semantics before an LLM proposal reaches the backtester.
- Preserve MCTS node indexes when purging rejected factors from the zoo and skip proposals already present in the search tree.
- Replace the uncentered raw RSI seed with a rolling z-scored RSI factor.
- Add regression tests for warm-up handling, formula validation, predictive samples, and MCTS purge integrity.

### Deterministic runtime server

- Add a Linux-compatible, standard-library HTTP service for approved factor execution without any research or trading capability.
- Support push-based market ingestion, single-factor strategies, weighted multi-factor strategies, and atomic hot updates.
- Hard-cap simulated initial capital at USD 1,000 per strategy.
- Simulate deterministic latency, slippage jitter, adverse slippage, signal noise, missed fills, fees, and funding costs.
- Report current signals, simulated exposure, equity, PnL, costs, drawdown, Sharpe, turnover, and predictive metrics.

### Research validation

- Add walk-forward validation for fixed formulas with rolling train/validation/test windows and CSV/JSON/Markdown outputs.
- Add multi-asset robustness evaluation for applying the same formula set across repeated asset configs.

## 2026-05-20 — v0.7 "Funding Rate Renaissance"

### Problem
MCTS mining was producing 74% killed factors. Root cause analysis:

1. **Proposal templates ignored funding_rate** — only 1 of 15 local templates used it. Most hardcoded `close`, missing the most effective alpha source.
2. **FSA banned effective patterns** — `zscore(funding_rate,...)` became a frequent subtree and was banned, preventing further funding_rate exploration.
3. **Zoo bloat** — killed factors accumulated in zoo, making the homogeneity gate progressively stricter (malicious cycle).
4. **Templates didn't respond to dimension hints** — MCTS correctly identified weak dimensions, but templates generated unrelated random formulas.

### Changes

#### 1. Proposal templates overhaul (`proposals.py`)
- Split fields into `PRICE_FIELDS` (close/high/low — for ret/delta/rsi) and `ALL_FIELDS` (includes funding_rate/volume — for sma/ema/zscore/corr)
- Funding rate weighted at 35% in field selection (was equal 20%)
- Each dimension now has 5 templates (was 3), all dimension-relevant:
  - **effectiveness**: added `div(funding_rate, std(close))` and `corr(funding_rate, ret(close))`
  - **stability**: added `ema(funding_rate)`, funding rate EMA crossover
  - **turnover**: added ultra-slow funding rate, volume-normalized base formula
  - **diversity**: added `corr(funding_rate, volume)`, `div(funding_rate, sma(volume))`
  - **overfit_risk**: uses `{af}` (any field) broadly, added `rsi(price_field)`
- Result: funding_rate presence in proposals went from 14% → 46%

#### 2. FSA whitelist (`mcts.py`)
- Funding rate patterns are now whitelisted — `funding_rate` subtrees cannot be banned
- This prevents FSA from killing the most effective signal category

#### 3. Auto-purge (`research.py`, `mcts.py`)
- Research loop now auto-purges killed non-seed factors after each brutal filter pass
- Zoo capped at 50 non-seed entries (prevents homogeneity gate bloat)
- Manual "Purge Killed" button still available in dashboard

#### 4. Kill diagnosis (`lab.py`, `dashboard.py`)
- Added `kill_reasons()` — returns which of the 4 gates killed a factor
- `row_from_alpha()` now includes `kill_reasons` in leaderboard output
- Dashboard shows Kill Breakdown panel with per-gate kill counts
- Detail modal highlights which specific gates killed each factor
- Hover tooltip on KILL status shows gate names

#### 5. One-click backtest (`scripts/backtest_all.py`)
- New script: backtests ALL factors from any leaderboard.json
- Outputs consolidated CSV + JSON with train/val/blind metrics
- Supports --blind flag for 2026 out-of-sample validation
- Usage: `python scripts/backtest_all.py --leaderboard reports/research_live/leaderboard.json`

### Files Changed
| File | Change |
|------|--------|
| `quantumrandy/proposals.py` | Full rewrite — 25 templates with proper field typing |
| `quantumrandy/mcts.py` | FSA whitelist + zoo size cap |
| `quantumrandy/research.py` | Auto-purge in research loop |
| `quantumrandy/lab.py` | Added `kill_reasons()`, updated `row_from_alpha()` |
| `quantumrandy/dashboard.py` | Kill breakdown panel, simplified modal, tooltip |
| `scripts/backtest_all.py` | NEW — one-click factor backtest |
