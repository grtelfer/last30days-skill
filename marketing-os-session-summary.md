# Session Summary: Marketing Analytics Pipeline Replacement

**Date:** 2026-03-13

## Problem
- Current stack: Supermetrics → Google Sheets → Looker
- Supermetrics has data issues, not currently in use
- Looker is a mess
- Mixpanel used for product events (app, server, transactions) — stays as-is
- Currently tracking CAC monthly, want weekly
- Data sources: Meta Ads, Google Ads, Affiliates

## Decision
**Replace the whole Supermetrics/Sheets/Looker pipeline with:**

```
Meta Ads API ──┐
Google Ads API ─┼──→ Python script ──→ Confluence page (via API)
Affiliate data ─┘
```

## What Gets Built
1. **Python data pipeline** — pulls spend + conversions from Meta Ads API and Google Ads API, plus affiliate costs
2. **Weekly CAC computation** — blended CAC = (meta spend + google spend + affiliate payouts) / conversions, broken out by week
3. **Confluence publisher** — formats results as tables with trend indicators, pushes to a Confluence page automatically via REST API
4. **Scheduled to run weekly** (or more frequently as needed)

## Presentation Layer
- **Confluence** for weekly reports (tables, charts, team comments)
- **Mixpanel** stays for product/event analytics
- **Looker** deprioritized (can revisit later if cleaned up)

## Open Questions for Next Session
- Confluence Cloud or Server/Data Center?
- Meta/Google Ads API credentials — already set up?
- Which affiliate platform(s) and do they have an API?
- Where to run the scheduled script (cron, GitHub Actions, etc.)?

## Repo
- Marketing-os repo: `https://github.com/tonyflo79/marketing-os.git`
- Branch: `claude/marketing-os-setup-CY543`
