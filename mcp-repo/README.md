# Ad-Vanced DSP — MCP Server

A [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for [Ad-Vanced Media DSP](https://dsp.ad-vanced.media), enabling AI assistants like Claude to manage programmatic advertising campaigns, audiences, and ABM accounts through natural language.

## Overview

Ad-Vanced DSP is a global cross-channel programmatic advertising platform. This MCP server exposes core platform operations as tools that AI assistants can invoke on behalf of authenticated advertisers.

**Transport:** Streamable HTTP + SSE  
**Authentication:** OAuth 2.0 (Authorization Code + PKCE)  
**Endpoint:** `https://api.ad-vanced.media/mcp`

## Available Tools

| Tool | Description | Scope Required |
|------|-------------|----------------|
| `get_campaigns` | List all campaigns, optionally filtered by status | `campaigns:read` |
| `get_campaign_performance` | Get impressions, clicks, CTR, spend, and CPM for a campaign | `campaigns:read` |
| `create_campaign` | Create a new campaign as a draft | `campaigns:write` |
| `update_campaign_status` | Pause, resume, or complete a campaign | `campaigns:write` |
| `get_account_overview` | Account summary: active campaigns, total spend, top performers | `account:read` |
| `get_audiences` | List all audience segments with size and status | `audiences:read` |
| `get_abm_accounts` | View ABM target accounts with engagement scores | `abm:read` |

## Authentication

The server uses OAuth 2.0 with mandatory PKCE (S256). Users authenticate through the Ad-Vanced consent page and grant specific scopes to control which tools are available.

### OAuth Endpoints

| Endpoint | URL |
|----------|-----|
| Authorization | `https://api.ad-vanced.media/oauth/authorize` |
| Token | `https://api.ad-vanced.media/oauth/token` |

### Available Scopes

| Scope | Description |
|-------|-------------|
| `campaigns:read` | View campaigns and performance data |
| `campaigns:write` | Create campaigns and update status |
| `account:read` | View account overview and billing |
| `audiences:read` | View audience segments |
| `abm:read` | View ABM target accounts |

## Data Isolation

Every tool execution enforces absolute data isolation. The `account_id` is derived solely from the validated OAuth token — it is never accepted as a user-supplied parameter. This ensures advertisers can only access their own data.

## Example Interactions

### "Show me my active campaigns"

Claude calls `get_campaigns` with `{ "status": "active" }` and returns a formatted list of your running campaigns with budgets and dates.

### "How is my Q1 brand awareness campaign performing?"

Claude calls `get_campaign_performance` with the campaign ID and date range, returning impressions, clicks, CTR, spend, and average CPM.

### "Pause campaign X"

Claude calls `update_campaign_status` with `{ "campaign_id": "...", "status": "paused" }` and confirms the status change.

### "Give me an overview of my account"

Claude calls `get_account_overview` and summarizes total campaigns, active count, total spend vs. budget, and top 5 campaigns by budget.

## Setup for Claude

### Claude.ai (Web)

1. Go to **Settings → Integrations → Add MCP Server**
2. Enter the server URL: `https://api.ad-vanced.media/mcp`
3. Authenticate with your Ad-Vanced account credentials
4. Grant the requested scopes

### Claude Desktop

Add to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "advanced-dsp": {
      "url": "https://api.ad-vanced.media/mcp",
      "transport": "streamable-http"
    }
  }
}
```

## Documentation

Full documentation: [https://dsp.ad-vanced.media/docs/claude-mcp](https://dsp.ad-vanced.media/docs/claude-mcp)

## Security

- OAuth 2.0 with PKCE (S256) — no client secrets stored on-device
- Token-based data isolation — account context derived from token only
- Scoped access — users grant only the permissions they need
- 90-day token expiry with refresh support

## License

Proprietary — © 2026 Ad-Vanced Media. All rights reserved.
