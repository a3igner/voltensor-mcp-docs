# Voltensor MCP — tool catalogue

All tools are read-only, idempotent and timestamped. Every data tool returns an
`as_of` field. HK stock input is `hk_ticker` (4-digit zero-padded, e.g. "0700").

This is the catalogue the live server publishes over MCP — 40 tools, listed
here from the server's own `tools/list` output. The REST surface serves the
same registry and returns the same numbers; it exposes 39 of these, because
`service__health` is MCP-only. A tool is not a second implementation of the
same calculation.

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
| `network__scenarios` | What-if shock scenarios. |
| `network__valuation` | Network valuation. |
| `news__sentiment` | News sentiment. |
| `service__health` | Service health check. |
| `hsi75__term_structure` | The HSI75 term-structure ratio: synthetic 3M vs 1M implied volatility built from constituent options, correlation-adjusted and cross-checked against VHSI, with coverage status. |
| `network__edges` | The weighted relationships between companies: type, dependency level and revenue exposure. |
| `network__nodes` | The supply-chain network node set: each company with its centrality and bottleneck scores. |
| `skew_25d__series` | The 25-delta put-minus-call skew for HSI by contract month, with the z-score against its own history and the regime it implies. |
| `vix_vix3m__ratio` | The VIX against VIX3M ratio with its component readings, near/medium VIX futures and front-month contango, per trading day. |

Package-level details, the per-tool parameters and the returned fields are
described in the tool definitions themselves; connect once and run
`tools/list` to see the full, current contract.
