# American Fox Trading Platform

Self-Evolving AI Trade Signals

American Fox® Trading Platform lets you compare strategy versions, performance statistics and historical results across five markets. Its AI-managed, self-evolving algorithms study market behavior and price dynamics. The plugin is read-only and cannot place trades.

## Investment disclosures

Market signals and results are for research only and do not constitute personalized investment advice. Past performance and algorithm updates do not guarantee future results.

American Fox Corporation receives no payment or other compensation for promoting the assets it covers. The company may hold positions in those assets for its own account. Simulated trades in the dashboard do not indicate the company's actual holdings.

## What you get

- An interactive dashboard inside Claude for CRYPTO, STOCKS, OPTIONS, FOREX and EVENTS.
- Overall results, Daily results for 7 or 15 days in your time zone, open Positions, Strategy versions with Active days, and detailed closed trades.
- Source timestamps and coverage. “No closes” means the source confirmed zero closed trades. Missing data remains unavailable.
- Two starter commands:
  - `/american-fox-trading-platform-public:daily-results-15-days`: Daily results for the last 15 days in your time zone.
  - `/american-fox-trading-platform-public:crypto-usd-stocks-versions`: CRYPTO results in USD and a comparison of STOCKS strategy versions.

## Install

**Claude and Claude Desktop:** open **Customize → Plugins**, choose **Add marketplace**, enter `anthonyuclvcfg/claude-trading-platform`, and install **American Fox Trading Platform**. Then open the plugin's **Connectors** tab and connect `american-fox-public-results`. No sign-in is needed.

**Claude Code:**

```
/plugin marketplace add anthonyuclvcfg/claude-trading-platform
/plugin install american-fox-trading-platform-public@american-fox
```

Ask, for example: *Show Daily results for the last 15 days using my timezone, preserving unknown periods.*

## How it works

The plugin adds one connector, `american-fox-public-results`, at `https://www.americanfox.org/signals/claude`. Its single tool, `view_strategies`, is read-only. It returns American Fox's approved public results and displays them in an interactive panel. The connector needs no account, sign-in or API key, and it cannot place orders, move funds, switch accounts, or reveal proprietary rules or credentials.

For 15 calendar days, call `view_strategies` with `{"section":"daily","daily_days":15}` and the requested market. The numeric `daily_days` setting accepts 7 or 15. The `limit` setting controls record count. Use the dates in `no_close_dates` to distinguish days without closes from gaps in coverage.

## Data and privacy

Requests go only to www.americanfox.org and can include the market, section, number of records, daily range and your time zone when known. See the privacy policy below.

## Links

- Website: https://americanfox.org/signals
- Support: https://americanfox.org/signals/support
- Privacy policy: https://americanfox.org/signals/privacy
- Terms of service: https://americanfox.org/signals/terms

## License

Proprietary. Copyright © 2026 American Fox Corporation. All rights reserved. See [LICENSE](LICENSE).
