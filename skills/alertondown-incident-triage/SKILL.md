---
name: alertondown-incident-triage
description: >-
  Investigate downtime incidents, analyze 5-stage HTTP timing waterfalls and SSL/domain
  expiry, check on-call ownership, acknowledge or resolve incidents, and draft public
  status page updates in AlertOnDown. Use when a service is down, slow, degraded, or
  the user asks to triage AlertOnDown alerts or incidents.
---

# AlertOnDown Incident Triage

Follow this structured triage workflow using the AlertOnDown MCP tools.

## 1. Establish Current Blast Radius

Run these read-only checks first (in parallel when possible):

1. `list_monitors` (use `status: "down"` to isolate outages, or `status: "all"` for full workspace context).
2. `list_incidents` with `status: "open"` (and `status: "acknowledged"` if ongoing work exists).
3. `list_maintenance_windows` to verify whether a failing monitor is covered by a planned maintenance window.

## 2. Run Forensic Diagnostics

For each affected monitor:

1. Call `get_monitor_detail` with the numeric `monitorId` to inspect recent 5-stage waterfall timings (`dnsMs`, `tcpMs`, `tlsMs`, `ttfbMs`, `totalMs`), HTTP status codes, `lastErrorSummary`, and `sslAndDomain` expiry dates.
2. Call `run_instant_check` with `monitorId` to verify live status right now without mutating monitor history.
3. Classify the bottleneck from the waterfall:
   - **High `dnsMs` or DNS error**: DNS propagation, resolver failure, or expired domain.
   - **High `tcpMs` / connection timeout**: Origin unreachable, firewall/security group block, or overloaded load balancer.
   - **High `tlsMs` / SSL error**: Expired certificate, broken chain, or TLS handshake mismatch.
   - **High `ttfbMs` or HTTP 5xx**: Upstream application crash, database saturation, or bad recent release.
   - **High `transferMs`**: Large uncached payload or bandwidth throttling.

## 3. Identify Responders & Correlate Changes

- Call `list_on_call_schedules` to identify active rotation owners and escalation delays.
- Summarize root cause code, primary failing region, duration, live probe outcome, and recommended next action in a concise triage table.

## 4. Incident Lifecycle & Public Communication

- **Acknowledge**: Call `update_incident` with `action: "acknowledge"` and a short factual `comment` summarizing the initial finding.
- **Resolve**: Always confirm recovery with `run_instant_check` first, and ask for explicit user confirmation before calling `update_incident` with `action: "resolve"`.
- **Public Status Page Update**:
  1. Call `list_status_pages` to confirm the exact `slug` (never guess slugs).
  2. Draft the announcement (`title`, `body`, `status`: `investigating`, `identified`, `monitoring`, or `resolved`) and present it to the user for approval.
  3. Only call `post_status_announcement` after the user confirms the wording.

## Docs & Free Workspace

- **Platform**: [AlertOnDown](https://alertondown.com) — multi-ASN uptime monitoring, 5-stage HTTP waterfalls, on-call rotations, and zero-cookie status pages.
- **MCP & API Reference**: [alertondown.com/docs/api](https://alertondown.com/docs/api)
