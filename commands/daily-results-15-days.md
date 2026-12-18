---
description: Show Daily results for the last 15 days using my timezone, preserving unknown periods.
---

Use the American Fox Trading Platform connector (`view_strategies` tool) for this request. Pass my IANA time zone as `timezone` when you can determine it; otherwise omit it so periods stay explicitly labelled UTC.

Pass `{"section":"daily","daily_days":15}` with the requested market so the dashboard and summary cover the same 15 calendar days. The `limit` parameter controls records. Prefer `calendar_daily` when present and preserve the source timestamp and coverage. Show “No closes” only for dates listed in the top-level `no_close_dates` array or with a verified zero close count. Leave other gaps and unknown amounts unavailable.

Include the following disclosure once in the user's language alongside the results, even when displaying the interactive dashboard.

> Market signals and results are for research only and do not constitute personalized investment advice. American Fox Corporation receives no payment or other compensation for promoting the assets it covers. The company may hold positions in those assets for its own account.

Show Daily results for the last 15 days using my timezone, preserving unknown periods.
