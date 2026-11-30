# QuantumRandy — Research Archive

> **Status: Archived.**
> This repository records a complete quantitative research programme on crypto perpetuals.
> Phase 0–1 (LLM + MCTS formula mining) produced no edge versus an equal-budget random search.
> Phase 2 identified taker-flow as a robust cross-sectional lead; two variants are under ongoing
> forward paper observation (started 2026-11-06 and 2026-11-07, results not yet conclusive).

Work that depends on this codebase continues in
[RandysLab](https://github.com/FeFHOG/RandysLab-STRICT4H) and
[RandyPremia](https://github.com/FeFHOG/RandyPremia).

---

> llm进步， idea几乎失效 ，代码屎山 ，不维护了

## Repository Layout

```
quantumrandy/          Python package
  xsection/            Cross-sectional panel, evaluation, sequential tests, and forward runner (used by RandyPremia)
  expression.py        DSL parser
  evaluator.py         Formula evaluator
  mcts.py              MCTS formula search
  llm.py               LLM proposal engine
  proposals.py         Template proposal engine
  random_search.py     Random-search baseline (equal-budget comparison)
  backtest.py          Single-asset backtest
  stats.py             Multiple-testing statistics (DSR, PBO, HAC)
  ...
scripts/               Research scripts
  xs_phase2a.py              Phase 2a cross-sectional study
  xs_phase2b.py              Phase 2b refined family study
  xs_forward_taker.py        Daily forward observation runner (taker_7d, taker_30d)
  rescore_phase1.py          Phase 1 evidence re-score
  render_v*.py               Report renderers
configs/               Research configs (data paths: ../RandysLab-STRICT4H/data/)
docs/                  Full research record — start with docs/README.md
preregistrations/      Machine-readable pre-registration files (SHA-256 verified)
tests/                 211 tests (209 pass; 2 loopback socket tests fail under sandbox restrictions)
```

---

## Research Summary

### Phase 0–1 · LLM + MCTS formula mining on BTC/USDT 4h

The core experiment: use an LLM to propose algebraic signal formulas, refine them with MCTS,
and judge surviving candidates against an equal-budget random search with the same DSL and shape
limits under RandysLab's strict judge.

**Verdict: no edge.**

| | Mined (214) | Random (214) |
|---|---:|---:|
| Median validation Sharpe | −0.15 | −0.13 |
| 90th-percentile validation Sharpe | 0.70 | 0.43 |
| Best validation Sharpe | 1.56 | 1.45 |
| Deflated Sharpe of the best | 0.20 (N=694) | 0.34 (N=214) |
| Expected best Sharpe from pure noise | 2.22 | 1.82 |

The best mined Sharpe (1.56) sits below the noise benchmark (2.22).
The top validation Sharpes are trend exposure, not prediction (rank IC ≈ 0).
Four follow-up scoped studies (v1.0–v1.3) each returned a clean negative or inconclusive result;
the v1.3 paper observation was declared `fail_return_to_research` on 2026-11-05.

Full results: [`docs/PHASE1_EVIDENCE_RESCORE.md`](docs/PHASE1_EVIDENCE_RESCORE.md)

---

### Phase 2a · Cross-sectional baseline on 922 Binance USD-M perpetuals

922 Binance USD-M USDT perpetuals (367 crypto contracts enter the daily top-50 universe).
Development window: 2020-11-03 → 2026-09-05 (2,133 days).
Dollar-neutral quintile books, 4 bps fee + 5 bps slippage per unit of turnover.

**Verdict: no holdout candidate; taker-flow is the one robust lead.**

| Factor | Rank IC | IC t (HAC) | Net Sharpe | Net Sharpe 2× costs | DSR (N=11) |
|---|---:|---:|---:|---:|---:|
| `taker_7d` | +0.014 | +3.65 | **1.39** | **0.97** | 0.53 |
| `carry_3d` | +0.009 | +2.22 | 0.79 | 0.32 | 0.08 |
| `carry_7d` | +0.007 | +1.64 | 0.74 | 0.44 | 0.06 |
| `mom_30d` | −0.019 | −4.11 | 0.53 | 0.24 | 0.02 |
| `lowvol_30d` | +0.092 | +16.98 | −0.32 | −0.43 | 0.00 |

`taker_7d` meets four of five pre-committed holdout-candidate criteria and fails only Deflated
Sharpe (0.53 vs. the required 0.95 under convention A). The holdout stayed sealed.

`taker_7d` entered forward paper observation on 2026-11-06
([pre-registration](docs/PHASE2A_TAKER_FORWARD_PREREGISTRATION.md)).

Full results: [`docs/PHASE2A_CROSS_SECTIONAL_RESULTS.md`](docs/PHASE2A_CROSS_SECTIONAL_RESULTS.md)

---

### Phase 2b · Refined taker-flow family

Same universe and cost model. Protocol fixed and committed before any trial was evaluated.
DSR convention B (null sampling variance) chosen by the owner before the run.

**Verdict: two holdout candidates; both pass the holdout sign check (weak evidence).**

| Trial | Net Sharpe | 2× costs | Turnover/day | DSR B | Candidate |
|---|---:|---:|---:|---:|:---:|
| `taker_30d` | **1.77** | **1.60** | 0.16 | **0.998** | ✓ |
| `taker_14d` | **1.60** | **1.34** | 0.24 | **0.990** | ✓ |
| `taker_3d` | 0.67 | −0.06 | 0.65 | 0.50 | — |
| `smart_minus_retail_7d` | 0.39 | 0.19 | 0.14 | 0.23 | — |

The holdout (55 bars, 2026-09-06 → 2026-10-31) was opened once on 2026-11-05.
All three candidates (`taker_14d`, `taker_30d`, composite) pass the sign check; mean holdout rank
IC is negative for all three. Evidence is weak. Neither candidate qualifies under convention A
(DSR 0.45 and 0.62). Both candidates are closely correlated with `taker_7d` and are not
independent confirmation of the effect.

`taker_30d` entered forward paper observation on 2026-11-07, owner's choice
([pre-registration](docs/PHASE2B_TAKER_30D_FORWARD_PREREGISTRATION.md)).
`taker_14d` and the composite are parked without a test, not retired.

Full results: [`docs/PHASE2B_CROSS_SECTIONAL_RESULTS.md`](docs/PHASE2B_CROSS_SECTIONAL_RESULTS.md)

---

## Forward Observations (ongoing)

| Factor | Started | Runner | Status |
|---|---|---|---|
| `taker_7d` | 2026-11-06 | `scripts/xs_forward_taker.py` | Collecting |
| `taker_30d` | 2026-11-07 | `scripts/xs_forward_taker.py` | Collecting |

The runner fetches from the Binance public data archive (no live exchange API).
No result will be available until enough bars accumulate for the anytime-valid test to reach a
pre-committed evidence threshold or hard stop. See the pre-registration documents for stopping rules.

---

## Stack Boundary

QuantumRandy is the **factor research layer** in the Randy quant stack.

```
RandysLab       Strict backtest judge, accounting core, data fetching
  ↑ imports
QuantumRandy    Factor research: DSL, MCTS, LLM proposals, xsection evaluation (this repo)
  ↑ xsection.*
RandyPremia     Structural premia research (depends on quantumrandy.xsection)
```

The `quantumrandy.xsection` interface is stable and in active use by RandyPremia.
See [`docs/RANDY_STACK_TARGET_ARCHITECTURE.md`](docs/RANDY_STACK_TARGET_ARCHITECTURE.md)
for interface contracts.

---

## Reproducibility

Data layout as originally set up (sibling directories):

```
quant/toy/
  RandysLab-STRICT4H/   (or RandysLab/ — renamed locally)
  QuantumRandy/
```

```bash
# Install
uv sync
# or: pip install -e . -e ../RandysLab-STRICT4H

# Re-run Phase 2a cross-sectional study (requires RandysLab data)
python scripts/xs_phase2a.py

# Re-run Phase 2b refined family study
python scripts/xs_phase2b.py

# Run forward observation (fetches today's data from Binance public archive)
python scripts/xs_forward_taker.py
```

`configs/*.yaml` reference `../../RandysLab-STRICT4H/data/` as the original data root.
Pass `--data-root` or set the env var documented in each script to override.

---

## Tests

```bash
pytest -q
```

- 211 tests total; 209 pass in normal runs.
- 2 tests (`tests/test_paper_trial.py::test_run_paper_trial_smoke_writes_report_without_mutating_source_manifest`
  and `tests/test_runtime.py::test_http_server_requires_ingest_token`) bind/connect to a local
  loopback HTTP socket and may fail with a socket permission error in sandboxed environments.

---

## License

MIT — see [LICENSE](LICENSE).

Copyright (c) 2026 QuantumRandy contributors.
