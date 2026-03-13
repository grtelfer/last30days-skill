# Session Summary: Marketing Analytics Pipeline Replacement

**Date:** 2026-03-13

## Problem
- Current stack: Supermetrics → Google Sheets → Looker
- Supermetrics has data issues, not currently in use
- Looker is a mess
- Mixpanel used for product events (app, server, transactions) — stays as-is
- Currently tracking CAC monthly, want weekly
- Data sources: Meta Ads, Google Ads, Affiliates

## Reporting/Presentation Layer — Options Evaluated

| Option | Pros | Cons | Verdict |
|--------|------|------|---------|
| **Looker** | Already have it, team knows it, connects to everything | Complex, slow to change, current setup is a mess | Deprioritize — revisit if cleaned up |
| **Mixpanel** | Great for product/event data already tracked there | Not designed for ad spend / CAC reporting | Keep for product analytics only |
| **Static HTML reports** | Simple, can be built end-to-end, no vendor lock-in | No interactivity, needs hosting | Viable but less collaborative |
| **Lightweight web app** | Interactive, filterable, fully custom | Needs hosting, more to maintain | Overkill for weekly CAC |
| **Confluence** | Everyone has access, built-in tables/charts/macros, page history = versioning, comments for team discussion, supports embedded HTML/iframes | Charts are basic, not as interactive as Looker | **Selected** |

### Why Confluence Won
- Team already uses it — no new tool to adopt
- REST API supports programmatic page creation/updates
- Built-in collaboration (comments, reactions) for discussing the data
- Page history gives automatic report versioning
- "Good enough beats perfect" — weekly CAC in a place the team actually looks > a fancy dashboard nobody maintains

### Hosting Options Considered (if we had gone HTML route)
- GitHub Pages (free, private repos supported)
- Cloudflare Pages (free tier, simple)
- S3 + CloudFront (if already on AWS)
- Email as attachment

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

## Confluence Report Design
- Script pushes formatted tables to a Confluence page via REST API
- Each week: either **updates the same page** (rolling dashboard) or **creates a child page** under "Weekly Reports" parent (for history)
- Content: weekly spend by channel, conversions, blended CAC, week-over-week trends
- Team can comment directly on the data (e.g., "why did CAC spike week of 3/3?")
- Can embed Chart.js or similar for basic visualizations

## Tool Roles Going Forward
- **Confluence** — weekly CAC/spend reports (new)
- **Mixpanel** — product event analytics (stays as-is)
- **Looker** — deprioritized, revisit if cleaned up

## Open Questions for Next Session
- Confluence Cloud or Server/Data Center?
- Meta/Google Ads API credentials — already set up?
- Which affiliate platform(s) and do they have an API?
- Where to run the scheduled script (cron, GitHub Actions, etc.)?

## Repo
- Marketing-os repo: `https://github.com/tonyflo79/marketing-os.git`
- Branch: `claude/marketing-os-setup-CY543`
