---
name: alertondown-monitoring
description: >-
  Create and manage AlertOnDown uptime monitors, pause or resume checks around
  deployments, record CI/CD deploy markers, audit SSL and domain expiration across
  the workspace, and configure HMAC-SHA256 webhook verification. Use when setting up
  monitors, shipping a release, or auditing uptime and SLA health.
---

# AlertOnDown Monitoring & Release Operations

Use the AlertOnDown MCP tools to provision monitors, coordinate deployments, and audit fleet health.

## 1. Provisioning New Monitors

1. Call `list_monitors` first to verify whether the target URL is already monitored and avoid duplicates.
2. Call `create_monitor` with:
   - `friendlyName`: clear service + environment label (for example, `Checkout API (Prod)`).
   - `targetUrl`: public URL or host (private/loopback/metadata addresses are blocked by AlertOnDown's SSRF firewall).
   - `monitorType`: `http`, `keyword`, `api`, `api_chain`, `websocket`, `ping`, `port`, `udp`, `dns`, `heartbeat`, `visual`, or `smtp_email`.
   - `intervalSec`: optional interval meeting the workspace's plan minimum.
3. Report the created `monitorId`, initial live check status, and baseline latency.

## 2. Deploy-Safe Workflow

When shipping a release or running a risky migration:

1. If the user wants to suppress transient alerts during rollout, confirm which `monitorId`(s) to pause, then call `set_monitor_paused` (`paused: true`).
2. After deployment completes, call `record_deploy` with `title`, optional `version` (tag or commit SHA), `author`, and optional `monitorId`.
3. Call `run_instant_check` on the deployed service monitor(s) to confirm HTTP status and waterfall latency are healthy.
4. Resume paused monitors with `set_monitor_paused` (`paused: false`).

## 3. Fleet SLA, SSL & Domain Expiry Audit

1. Call `list_monitors` (`status: "all"`) to review 24h and 30d uptime percentages and identify the slowest endpoints.
2. For HTTPS/domain monitors of interest, call `get_monitor_detail` to inspect `sslAndDomain.sslValidUntil` and `sslAndDomain.domainExpiresAt`.
3. Flag any certificate expiring within 14 days, any domain expiring within 30 days, or any monitor below its target SLA.

## 4. CI/CD Deploy Markers & Webhook Verification

When helping developers wire AlertOnDown into their codebase or CI pipelines:

- **Deploy Marker Endpoint**: `POST https://alertondown.com/api/v1/deploys` with `Authorization: Bearer <API_KEY>` and JSON body `{"title":"...","version":"...","author":"CI"}`.
- **Signed Webhooks**: Verify `X-AlertOnDown-Signature` (format `t=<unix>,v1=<hex>`) using HMAC-SHA256 over `` `${t}.${rawBody}` `` with `crypto.timingSafeEqual`.
- **Public Status Feeds**: Any published status page exposes CORS-enabled JSON at `https://alertondown.com/s/<slug>/status.json` and RSS at `https://alertondown.com/s/<slug>/feed.xml`.

## Docs & Free Workspace

- **Platform**: [AlertOnDown](https://alertondown.com) — multi-ASN uptime monitoring, SSL/domain expiry, cron heartbeats, and zero-cookie status pages (25 monitors free forever).
- **MCP & API Reference**: [alertondown.com/docs/api](https://alertondown.com/docs/api)
