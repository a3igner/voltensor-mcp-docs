# Voltensor MCP — tool catalogue

All tools are read-only, idempotent and timestamped. Every data tool returns an
`as_of` field. HK stock input is `hk_ticker` (4-digit zero-padded, e.g. "0700").

| Tool | Returns |
|---|---|
| `vol_surface__surface` | Fitted SVI volatility surface per expiry for a covered HK ticker. |
| `vol_surface__term_structure` | The ATM IV term structure for a covered name. |
| `vol_surface_hk__surface` | HK index volatility surface. |
| `vol_surface_hk__term_structure` | HK index ATM term structure. |
| `vol_surface_hk__spot` | HK index spot snapshot. |
| `vix_vhsi__levels` | VIX / VHSI / VHSI3M levels. |
| `otc_pricing__price` | Live accumulator/OTC pricing: NPV and Greeks. |
| `accumulator__price` | Accumulator structure pricing (ko_fixed / acc_fixed). |
| `accumulator__history` | Accumulator price history. |
| `audited_pricing__verify` | Independent fair value, regime, desk delta (bp), provenance hash. |
| `audited_pricing__letter` | The same audit plus a signed audit-letter PDF. |
| `hk_trin__series` | TRIN (Arms Index) and $TRIN series. |
| `hk_trin__scatter` | TRIN scatter. |
| `hk_rasi__series` | RASI breadth series. |
| `hilo__series` | Hi-Lo breadth series. |
| `mcclellan__series` | McClellan oscillator / summation. |
| `hindenburg__series` | Hindenburg Omen series. |
| `power_ratio__signals` | Stock power-ratio signals. |
| `td_sequential__signals` | TD Sequential signals. |
| `sar__signals` | Parabolic SAR signals. |
| `signal_outcomes__results` | Forward-return outcomes of past signals. |
| `universe_indicators__daily` | Universal daily indicator. |
| `universe__list` | Covered HK tickers with EN/CN name and sector. |
| `ads__index` | ADS Business Conditions Index. |
| `cranex__sentiment` | CRANE-X sentiment. |
| `crypto_trend__state` | Crypto trend state. |
| `cross_asset_risk__composite` | Cross-asset risk composite. |
| `golden_death_cross__series` | Golden/death cross series. |
| `hmm_regime__state` | HMM volatility regime state. |
| `hkma__curve` | HKMA government bond curve. |
| `moirai__forecast` | Moirai HK index forecast (P(Up), confidence, ±1σ band). |
| `network__nodes` / `network__edges` | Company-network nodes and edges. |
| `network__scenarios` | What-if shock scenarios. |
| `network__valuation` | Network valuation. |
| `news__sentiment` | News sentiment. |
| `service__health` | Service health check. |

Package-level details, the per-tool parameters and the returned fields are
described in the tool definitions themselves; connect once and run
`tools/list` to see the full, current contract.
