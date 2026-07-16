---
name: topn-multi-pool-analysis
description: Run the trade-bot TopN multi-pool risk analysis for any selected three or four replay runs. Use when the user asks to compare multiple TopN replay runs, analyze three-pool or four-pool aggregation, concentration, cap tiers, tail risk, effective holdings, QQQ stress, or reproduce the NDX/Production/Universe multi-pool report.
---

# TopN Multi-Pool Analysis

Use this skill in `D:\code\trade-bot` when the user wants the established multi-pool TopN analysis on any selected three or four `backtests/topn_production_replay` run directories.

## Ground Rules

- Do not guess ambiguous run-to-pool mappings. If the user gives run names but not the matching `data_cache/<pool_name>` and publication mode, infer only when the directory names and `summary.json`/`metrics.json` make it unambiguous; otherwise ask.
- Read `data_cache/README.md` before running analysis so pool/cache layout stays aligned with the repo.
- Use replay run artifacts from `backtests/topn_production_replay/runs*`, especially `equity_curve.csv`, `daily_state.csv`, and `trades.csv`.
- Use data-cache replay inputs from `data_cache/<pool_name>/replay/market_bars_*.parquet` and `data_cache/<pool_name>/replay/publication_caches/<mode>/`.
- Preserve the established analysis semantics unless the user explicitly changes them.

## Default Three-Pool Study

When the user asks for the same/default study, use:

- `NDX`: pool `ndx_universe_2026`, publication mode `top3_dedup`, run `ndx-data-cache-top3-dedup-ef-off-mr-off-2014-2026`
- `Production`: pool `production_universe_v1`, publication mode `top3_dedup`, run `production_universe_v1-data-cache-top3_dedup-ef-off-mr-off-2014-2026`
- `Universe`: pool `universal_all_tickers`, publication mode `top3_nodedup`, run `universal_all_tickers-data-cache-top3_nodedup-ef-off-mr-off-2014-2026`

Run:

```powershell
.venv\Scripts\python.exe -m backtests.topn_production_replay multi-pool-analysis --output backtests\topn_production_replay\runs\multi_pool_analysis_data_cache_top3
```

## Custom Three/Four-Run Study

1. Confirm each sleeve has:
   - Display label
   - Replay run directory name
   - `data_cache` pool name
   - Publication cache mode, such as `top3_dedup` or `top3_nodedup`
2. Run with one `--sleeve` per selected run. Format: `--sleeve LABEL=POOL_NAME:PUBLICATION_MODE:RUN_NAME`. Provide exactly three or four sleeves. Example:```powershell
.venv\Scripts\python.exe -m backtests.topn_production_replay multi-pool-analysis `
  --sleeve NDX=ndx_universe_2026:top3_dedup:ndx-data-cache-top3-dedup-ef-off-mr-off-2014-2026 `
  --sleeve Production=production_universe_v1:top3_dedup:production_universe_v1-data-cache-top3_dedup-ef-off-mr-off-2014-2026 `
  --sleeve Universe=universal_all_tickers:top3_nodedup:universal_all_tickers-data-cache-top3_nodedup-ef-off-mr-off-2014-2026 `
  --output backtests\topn_production_replay\runs\multi_pool_analysis_custom
```
3. Run the analyzer into a new output directory named for the run set.
4. Return the report path and summarize only the decision-relevant metrics.

## Required Outputs

The output directory must include:

- `report.md`
- `summary.json`
- `performance.csv`
- `rebalance_overlap.csv`
- `concentration_events.csv`
- `pool_daily_returns.csv`
- `aggregate_daily_returns.csv`

## Analysis Contract

The report must include:

- Single-pool rows, independent aggregate, cap tiers, strict one-slot cap, and QQQ.
- Cap tiers with released capital held as cash: `Cap-25`, `Cap-20`, `Cap-15`, and `Strict` at `11.11%`.
- CAGR, MaxDD, MAR, worst day, worst 20-day average loss, 95% CVaR, effective holdings, turnover, trades, and cost.
- Pairwise full-sample correlations, QQQ down-day and QQQ <= -2% stress correlations, rolling 63-day correlation stats, and all-pools-down frequency.
- Rebalance overlap by ticker, industry, and theme/bucket.
- High concentration events where actual daily combined ticker weight is `>=25%`, including ticker, date range, pools, pool weights, industry, bucket, interval contribution, and MaxDD-window contribution.

## Interpretation Pattern

Lead with the practical decision:

- Whether independent aggregation improves MaxDD and tail losses versus the best single pool.
- Whether cap tiers show a stable risk/return gradient.
- Whether concentration events are acceptable or need a portfolio-level cap.
- Whether the global/capped variants preserve the useful signal from multiple pool agreement or just dilute returns.

Call out explicitly when actual daily drift produces higher concentration than rebalance target weights.
