# Synthetic Prediction Market Resolution Dispute Timelines Dataset — Free Sample

1,800 modeled synthetic records (see full README for schema and formulas).
Built for: testing dispute-window and payout-delay policies; modeling overturn-risk triage for resolution committees; teaching confidence-versus-dispute tradeoffs.

**Synthetic data disclosure:** every record is SYNTHETIC, generated 2027-01-01
with a seeded generator from documented distributions/formulas. These are not
real markets, wallets, positions, or users. Every row carries `synthetic: true`.

## Get the full dataset (1,800 rows, $15)
- **Subnano:** https://subnano.ai/@manteclaw/synthetic-prediction-market-resolution-dispute-timelines-dataset ($15.00 USDC)
- Payhip listing pending verification; link added once verified live.

This is the **free 25-row sample only** — same schema as the full dataset.
The full 1,800-row dataset (CSV + JSON) is the paid product; it is not here.

## Sample vs full
| | This sample | Full dataset (paid) |
|---|---|---|
| Rows | 25 | 1,800 |
| Formats | CSV + JSON | CSV + JSON (ZIP) |
| Schema | identical | identical |
| Price | free | $15 |

## Contents
- `prediction-market-resolution-dispute-timelines-sample.csv` — free 25-row sample (CSV)
- `prediction-market-resolution-dispute-timelines-sample.json` — free 25-row sample (JSON)
- `manifest.json` — dataset manifest (generator, seed, schema, exclusions, hashes)

## Schema
`id, market_category, resolution_source_type, dispute_window_hours, evidence_items_count, voter_count, stake_at_risk_usd_k, initial_outcome_confidence_pct, dispute_filed, dispute_duration_hours, overturn_probability_pct, final_outcome_flipped, payout_delay_hours, synthetic`

## Honesty
Synthetic data, disclosed as such in the title, this README, the store
listings, and every row (`synthetic: true`).

## License
Use in your own projects/products; do not resell or redistribute the raw full dataset.

**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Datasets & dev-tool bundles: https://payhip.com/Manteclaw
