# AlertOnDown MCP Server & Universal Agent Skills

Official hosted **Streamable HTTP MCP server** (`https://alertondown.com/api/mcp`, v1.1.0) and cross-agent **SRE Skills** for [AlertOnDown.com](https://alertondown.com) — works across **Cursor, Claude Code, VS Code Copilot, Google Antigravity, Windsurf, OpenAI Codex, Gemini CLI, and Cline**.

## 1-Click & CLI Installation

### Universal Agent Skills (`skills.sh` — 30+ AI Coding Agents)
Installs `/alertondown-incident-triage` and `/alertondown-monitoring` into Claude Code, Cursor, Codex, Windsurf, Copilot, Gemini CLI, Cline, and Antigravity:

```bash
npx skills add dubeychandan996/alertondown-mcp
```

### Cursor (1-Click Deep Link)
[Click to add AlertOnDown MCP to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=alertondown&config=eyJ1cmwiOiJodHRwczovL2FsZXJ0b25kb3duLmNvbS9hcGkvbWNwIiwiaGVhZGVycyI6eyJBdXRob3JpemF0aW9uIjoiQmVhcmVyIFlPVVJfQUxFUlRPTkRPV05fQVBJX0tFWSJ9fQ%3D%3D) — then replace `YOUR_ALERTONDOWN_API_KEY` with a key from [alertondown.com/integrations](https://alertondown.com/integrations).

### Claude Code
```bash
claude mcp add --transport http alertondown https://alertondown.com/api/mcp \
  --header "Authorization: Bearer aod_mcp_your_key_here"
```

### Google Antigravity (Full Plugin Bundle)
```bash
agy plugin install https://github.com/dubeychandan996/alertondown-antigravity-plugin
```

### Gemini CLI
```bash
export ALERTONDOWN_API_KEY="aod_mcp_your_key_here"
gemini extensions install https://github.com/dubeychandan996/alertondown-mcp
```

### Raw MCP Config (VS Code / Windsurf / Cline / Any Streamable HTTP Client)
```json
{
  "mcpServers": {
    "alertondown": {
      "url": "https://alertondown.com/api/mcp",
      "headers": {
        "Authorization": "Bearer aod_mcp_your_key_here"
      }
    }
  }
}
```

> **Tip:** Generate an `aod_mcp_*` key (full triage & monitoring) or `aod_ro_*` key (strictly read-only diagnostics) for free at [alertondown.com/integrations](https://alertondown.com/integrations). Available starting on the Free tier (25 monitors).

## 12 Built-In MCP Tools

| Tool | Access | Description |
| --- | :---: | --- |
| `list_monitors` | Read | List workspace monitors with status, latency, and 24h/30d SLA uptime. |
| `get_monitor_detail` | Read | Inspect recent 5-stage HTTP waterfalls, SSL/domain expiry, and recent incidents. |
| `run_instant_check` | Read | Trigger an immediate non-destructive live probe (DNS, TCP, TLS, TTFB, transfer ms + SSL info). |
| `list_incidents` | Read | Review open, acknowledged, or resolved downtime incidents with root cause codes. |
| `list_status_pages` | Read | List public status pages, slugs, custom domains, monitor counts, and subscriber counts. |
| `list_maintenance_windows` | Read | Inspect scheduled and recurring maintenance windows and attached monitors. |
| `list_on_call_schedules` | Read | Check active on-call rotation schedules, escalation delays, and responders. |
| `create_monitor` | Write | Provision HTTP, Keyword, API, API Chain, WebSocket, Port, DNS, or Heartbeat monitors. |
| `set_monitor_paused` | Write | Pause or resume checks cleanly during planned deploys or migrations. |
| `update_incident` | Write | Acknowledge or resolve an active incident and append timeline notes. |
| `record_deploy` | Write | Log a CI/CD deployment annotation to correlate releases with latency or outages. |
| `post_status_announcement` | Write | Publish an incident or maintenance update to any workspace public status page. |

## Bundled Agent Skills

- **`alertondown-incident-triage`**: Structured outage investigation, 5-stage HTTP waterfall diagnosis, on-call responder lookup, and customer-safe status page drafting.
- **`alertondown-monitoring`**: Duplicate-safe monitor provisioning, deploy-safe pause/record/verify/resume, fleet SSL/domain expiry audits, and HMAC-SHA256 webhook verification.

## Machine-Readable Discovery & Ecosystem

- **Hosted MCP Endpoint**: `https://alertondown.com/api/mcp` (`2025-06-18`, `2025-03-26`, `2024-11-05`)
- **MCP Server Card**: `https://alertondown.com/.well-known/mcp/server-card.json`
- **OpenAPI 3.1 Spec**: `https://alertondown.com/openapi.json`
- **Official GitHub Action**: [dubeychandan996/alertondown-action](https://github.com/dubeychandan996/alertondown-action)
- **Google Antigravity Plugin**: [dubeychandan996/alertondown-antigravity-plugin](https://github.com/dubeychandan996/alertondown-antigravity-plugin)
- **Docs**: [alertondown.com/docs/api](https://alertondown.com/docs/api)
- **Glama Verified MCP Connector**: [glama.ai/mcp/connectors/io.github.dubeychandan996/alertondown](https://glama.ai/mcp/connectors/io.github.dubeychandan996/alertondown)
- **skills.sh Directory**: [alertondown-monitoring](https://www.skills.sh/dubeychandan996/alertondown-mcp/alertondown-monitoring) · [alertondown-incident-triage](https://www.skills.sh/dubeychandan996/alertondown-mcp/alertondown-incident-triage)
