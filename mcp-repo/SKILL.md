# Ad-Vanced DSP

Manage programmatic advertising campaigns, audience segments, and ABM accounts through natural language. Monitor performance metrics, pause or resume campaigns, and get account overviews — all from Claude.

## What You Can Do

- **Campaign Management** — List, create, pause, resume, and monitor campaigns across channels.
- **Performance Analytics** — Get impressions, clicks, CTR, spend, and CPM for any campaign with optional date ranges.
- **Audience Insights** — View audience segments with sizes and statuses.
- **ABM Monitoring** — Review Account-Based Marketing target accounts ranked by engagement score.
- **Account Overview** — Summarize total spend, active campaigns, budgets, and top performers at a glance.

## Tools

### get_campaigns
List all campaigns for your account, optionally filtered by status (`active`, `paused`, `draft`, `completed`).

### get_campaign_performance
Get detailed metrics for a specific campaign: impressions, clicks, CTR, total spend, and average CPM. Supports date range filtering.

### create_campaign
Create a new campaign as a draft with name, budget, start date, and end date. Review and activate in the Ad-Vanced dashboard.

### update_campaign_status
Change a campaign's status — pause active campaigns, resume paused ones, or mark as completed.

### get_account_overview
Get a high-level summary of your advertising account: total campaigns, active count, total spend vs. budget, and top 5 campaigns by budget.

### get_audiences
List all audience segments with names, descriptions, sizes, and statuses.

### get_abm_accounts
View your ABM target account list with engagement scores, visit counts, priority levels, and last activity. Filter by priority.

## Authentication

This server uses **OAuth 2.0** with PKCE. When you connect, you'll authenticate with your Ad-Vanced account and choose which permissions to grant. Your data is strictly isolated — only your account's data is ever accessible.

## Setup

**Server URL:** `https://api.ad-vanced.media/mcp`  
**Transport:** Streamable HTTP + SSE  
**Auth:** OAuth 2.0 (Dynamic Client Registration with PKCE)
