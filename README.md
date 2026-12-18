# Voltensor — HK Volatility Surfaces & Audited OTC Pricing

[![Voltensor — HK Volatility Surfaces & Audited OTC Pricing MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.voltensor/voltensor-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/com.voltensor/voltensor-mcp)
[![mcptry](https://mcptry.com/badge/com.voltensor/voltensor-mcp)](https://mcptry.com/servers/com.voltensor/voltensor-mcp)

Audit-grade volatility-surface and structured-product pricing for Hong Kong
listed equities, delivered over the Model Context Protocol — one
streamable-HTTP endpoint, installable in Claude Code, Hermes, ChatGPT,
Cursor, and any MCP-capable agent. Every output carries its snapshot time;
every valuation carries a provenance hash.

**Operator:** AINFER Limited · Hong Kong · Business Registration No. 81518145

## What it does

- Fits an arbitrage-free SVI volatility surface to the HKEX stock option
  chain, per expiry, with no-butterfly and calendar-monotonicity constraints
  enforced rather than assumed.
- Prices payoffs under a GMC plus Local Vol kernel, with BSM shown alongside
  for reference rather than substituted for it.
- Classifies every quote HIGH / MEDIUM / LOW / DEAD, so a reader can see where
  the data is solid and where it was reconstructed.
- Returns an independent fair value for a quoted OTC structure, the volatility
  regime it was priced in, the delta against the desk's quote, and a
  provenance hash binding the certificate to its inputs, model version and
  fitted parameters.

## What it serves

40 read-only, idempotent, timestamped tools across the catalogue:

- **Volatility surfaces** — SVI-fitted surfaces (per-stock and index), term
  structure, ATM spot, VHSI/VIX levels, 25Δ skew.
- **Breadth & signals** — TRIN/Arms Index, McClellan, RASI, Hi-Lo, power
  ratio, TD Sequential, Parabolic SAR, Hindenburg Omen, signal outcomes.
- **Macro & sentiment** — ADS Business Conditions Index, CRANE-X sentiment,
  HKMA curve, HMM regime, cross-asset risk.
- **Company network** — nodes, edges, and what-if shock scenarios.
- **On-demand pricing** — accumulator and OTC equity-derivative pricing with
  NPV and Greeks, computed live with the LV Monte Carlo engine.
- **Audited pricing** (Voltensor) — `audited_pricing__verify` and
  `audited_pricing__letter`: an independent fair value, the volatility regime,
  the desk delta in basis points, and a provenance hash; the letter issues a
  signed audit-letter PDF.

See [docs/tools.md](docs/tools.md) for the full catalogue.

## Connect

One endpoint — streamable HTTP:

```
https://api.voltensor.com/mcp
```

### Claude Code

```
claude mcp add voltensor --transport http --url https://api.voltensor.com/mcp --header "Authorization: Bearer vt_live_YOUR_KEY"
```

### Hermes Agent

```yaml
mcp_servers:
  voltensor:
    url: "https://api.voltensor.com/mcp"
    headers:
      Authorization: "Bearer vt_live_YOUR_KEY"
```

The tools appear prefixed `voltensor__<tool>` (Claude) / `mcp_voltensor_*`
(Hermes).

Get a key: sign in at https://voltensor.com, open your dashboard, issue a key.
The Free tier is 1,000 calls/month.

### The same kernel over REST and the SDK

The MCP server is one of three interfaces to the same calculations. The other
two read the same registry and return the same numbers:

- **REST API** — `https://api.voltensor.com/v1/...`, same bearer key.
  `GET /v1/tools` lists the catalogue; `GET /v1/{tool}` calls any tool. It
  serves 39 of the 40 tools here — `service__health` is MCP-only.
- **Python SDK** — `pip install voltensor`, a thin wrapper over the REST API
  that reads the catalogue from the server on first use.

Full reference: https://voltensor.com/api-docs/

## Coverage

- 83 Hong Kong listed names with a live fitted surface.
- Two refreshes per trading day (12:45 and 18:35 HKT); HKEX quotes delayed by
  at least 15 minutes.

## Not investment advice

Outputs are numerical calculations under stated model assumptions. They are
not offers, not executable prices, and not investment advice. The operator
holds no SFC licence and conducts no regulated activity.

## License

MIT
