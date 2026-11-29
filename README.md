# n8n-hubspot-support-tier-entitlement-sla-enforcer

Cross-references incoming HubSpot tickets against active contract SLAs (Bronze/Silver/Gold/Enterprise), dynamically adjusting ticket priority, response timers, and escalation paths.

```text
[15m Schedule / Webhook] ──► [Load & Validate SLA Policy Config] ──► [Fetch Recent Tickets & Company Entitlements]
                                                                                          │
                                                                                          ▼
[Finalize SLA Summary] ◄── [Should Post Slack Digest?] ◄── [Enforce SLA Properties] ◄── [Cross-Reference SLA & Timers]
```

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Support teams often treat incoming HubSpot tickets with static default priorities or manual triage, risking SLA breaches on Enterprise and Gold accounts while over-escalating routine Bronze requests. By cross-referencing each ticket against its associated HubSpot company's contract entitlement tier every 15 minutes (or on demand), this workflow calculates deterministic response and resolution deadlines, elevates ticket priority when warranted, and sets explicit escalation paths.

| Design Area | Problem in Static Ticket Triage | How This Workflow Solves It |
| :--- | :--- | :--- |
| **Reliability** | Transient HubSpot rate limits (`429`) or `5xx` errors can drop ticket lookups or fail enforcement sweeps. | Retries transient HTTP `429`, `5xx`, and network/status `0` responses up to `RETRY_MAX_ATTEMPTS` with exponential backoff (`RETRY_BASE_DELAY_MS * 2^(attempt - 1)`). |
| **Idempotency** | Re-patching unchanged tickets every 15 minutes wastes HubSpot API quota and pollutes ticket history. | Compares desired SLA properties against current ticket properties (`needs_hubspot_update`) and only patches tickets whose values actually change. |
| **Safety Gates** | Testing priority changes or escalation flags on live tickets can alert support leads prematurely. | Defaults to `SANDBOX_MODE=true` (and allows webhook payloads to force sandbox ON, never OFF), returning `dry_run_plans` without mutating tickets or posting to Slack. |
| **Observability** | Silent errors during batch lookups or ticket updates obscure which SLAs were enforced or breached. | Emits explicit run statuses (`COMPLETED` vs. `COMPLETED_WITH_ERRORS`), per-ticket error logs, escalation counts, and sandbox-gated Slack digests. |
| **Schema & Data Integrity** | Mixed tier casing, missing timestamps, or non-standard priority labels cause `NaN` dates or invalid updates. | Normalizes tier strings (`ENTERPRISE`, `GOLD`, `SILVER`, `BRONZE`), parses numeric/ISO timestamps safely, and maps priority aliases to canonical HubSpot values. |
| **Failure Modes** | Response and resolution deadlines ignore whether a customer holds Bronze, Silver, Gold, or Enterprise support. | Resolves the highest contract tier across associated HubSpot companies (`ENTERPRISE` > `GOLD` > `SILVER` > `BRONZE`) and computes `sla_first_response_due_at` and `sla_resolution_due_at`. |

## Architecture & Node Breakdown

![Workflow Overview](assets/workflow-overview.png)

### ASCII Execution Flow

```text
Every 15m Ticket SLA Sweep Schedule ──┐
                                      ├─► Load & Validate SLA Policy Config
On-Demand SLA Enforcement Webhook ────┘         │
                                                ▼
                        Fetch Recent Tickets & Company Entitlements
                                                │
                                                ▼
                        Cross-Reference Contract SLA & Timers
                                                │
                                                ▼
                        Enforce SLA Properties & Escalation State
                                                │
                                                ▼
                                Should Post SLA Escalation Digest?
                                  ├─► true  ─► Post Slack SLA Escalation Digest ───────┐
                                  └─► false ─► Skip Slack Digest (Sandbox/Quiet) ────┴─► Finalize SLA Enforcement Summary
```

### Mermaid Diagram

```mermaid
flowchart LR
  sch["Every 15m Schedule"] --> cfg["Load and Validate SLA Policy Config"]
  wh["On-Demand SLA Webhook"] --> cfg
  cfg --> hs["Fetch Recent Tickets and Company Entitlements"]
  hs --> rule["Cross-Reference Contract SLA and Timers"]
  rule --> app["Enforce SLA Properties and Escalation State"]
  app --> gate{"Should Post SLA Escalation Digest?"}
  gate -- "true" --> slk["Post Slack SLA Escalation Digest"]
  gate -- "false" --> skip["Skip Slack Digest"]
  slk --> fin["Finalize SLA Enforcement Summary"]
  skip --> fin
```

### Stage-by-Stage Breakdown

1. **Triggers & SLA Policy Matrix (`Every 15m Ticket SLA Sweep Schedule`, `On-Demand SLA Enforcement Webhook`, `Load & Validate SLA Policy Config`):**
   - Triggers every 15 minutes via `n8n-nodes-base.scheduleTrigger` (`typeVersion: 1.2`) or on demand via `POST /webhook/hubspot-sla-enforcer` protected by `headerAuth` (with optional single-ticket `ticket_id` override).
   - Builds the four-tier SLA policy matrix (`BRONZE`, `SILVER`, `GOLD`, `ENTERPRISE`) with configurable first-response minutes, resolution hours, default priority, and escalation paths, while enforcing `SANDBOX_MODE=true` by default.
2. **Ticket & Company Entitlement Extraction (`Fetch Recent Tickets & Company Entitlements`):**
   - Searches HubSpot Tickets modified within `TICKET_LOOKBACK_HOURS` (or batch-reads `ticket_id` when supplied via webhook), paginating via `paging.next.after` up to `HUBSPOT_MAX_PAGES`.
   - Batch-reads associated Companies in chunks of `100` via CRM v4 associations (`associations/tickets/companies/batch/read`) and CRM v3 batch read APIs with `250ms` pacing to inspect each company's support entitlement property (`HUBSPOT_SUPPORT_TIER_PROPERTY`).
3. **SLA Cross-Reference, Timer & Priority Rules (`Cross-Reference Contract SLA & Timers`):**
   - Skips closed tickets during scheduled sweeps unless a specific `ticket_id` was requested.
   - Resolves the highest associated entitlement tier (falling back to `DEFAULT_SUPPORT_TIER`), calculates `response_due_iso` and `resolution_due_iso`, checks whether response or resolution deadlines are overdue, determines `effective_priority` and `escalation.path`, and sets `needs_hubspot_update`.
4. **Ticket Enforcement & Guarded Digest (`Enforce SLA Properties & Escalation State`, `Should Post SLA Escalation Digest?`, `Post Slack SLA Escalation Digest`, `Skip Slack Digest (Sandbox or Quiet)`, `Finalize SLA Enforcement Summary`):**
   - In `SANDBOX_MODE=true`, emits `dry_run_plans` without calling `PATCH` on HubSpot tickets or posting to Slack.
   - In live mode (`SANDBOX_MODE=false`), patches only tickets where `needs_hubspot_update === true` with exponential backoff retries and optionally posts a Slack escalation digest.

## Prerequisites & Required Scopes / Credentials

- **n8n Instance:** Self-hosted or cloud n8n with `executionOrder: "v1"` and `$env` access enabled in Code nodes (`N8N_BLOCK_ENV_ACCESS_IN_NODE` must allow `$env`).
- **Webhook Credential:** If using `On-Demand SLA Enforcement Webhook`, attach a valid `Header Auth` credential in n8n to replace `YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`.
- **HubSpot Private App:** Read/write access to CRM Tickets (`tickets` read + write) and read access to CRM Companies (`crm.objects.companies.read`), plus the entitlement and SLA properties defined in `.env.example`.
- **Slack (Optional):** Incoming Webhook URL (`SLACK_WEBHOOK_URL`) targeting `YOUR_SLACK_CHANNEL_NAME`.

### Pre-Run Checklist

- [ ] Confirm `SANDBOX_MODE=true` and `SLACK_ENABLED=false` for initial dry-run testing.
- [ ] Create/verify custom SLA properties on HubSpot Tickets (`enforced_sla_tier`, `sla_first_response_due_at`, `sla_resolution_due_at`, `sla_escalation_path`, `sla_escalation_triggered`) and `support_tier` on HubSpot Companies.
- [ ] Replace `YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL` before calling the webhook endpoint.
- [ ] Test with a synthetic `zzz_TEST_` ticket first.

## Quick Start & Staged Go-Live Steps

### Step 1: Import and Keep Inactive

Save `workflow.json` and import it into n8n via **Import from File**. Keep the workflow **Inactive** (`active: false`) while configuring settings and testing.

### Step 2: Configure Sandbox Environment

Copy `.env.example` into your environment configuration with `SANDBOX_MODE=true`:

```dotenv
HUBSPOT_ACCESS_TOKEN=YOUR_HUBSPOT_TOKEN
SANDBOX_MODE=true
TICKET_LOOKBACK_HOURS=48
DEFAULT_SUPPORT_TIER=BRONZE
SLA_ENTERPRISE_FIRST_RESPONSE_MINS=15
SLA_ENTERPRISE_RESOLUTION_HRS=4
SLA_GOLD_FIRST_RESPONSE_MINS=60
SLA_GOLD_RESOLUTION_HRS=12
SLA_SILVER_FIRST_RESPONSE_MINS=240
SLA_SILVER_RESOLUTION_HRS=24
SLA_BRONZE_FIRST_RESPONSE_MINS=1440
SLA_BRONZE_RESOLUTION_HRS=72
SLACK_ENABLED=false
```

### Step 3: Run a Sandbox Webhook Test

Trigger the webhook for a test ticket while forcing `sandbox_mode: true`:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-sla-enforcer" \
  -H "Content-Type: application/json" \
  -H "X-Custom-Auth: YOUR_WEBHOOK_HEADER_AUTH_TOKEN" \
  -d '{
    "run_id": "zzz_TEST_sla_dry_run_01",
    "ticket_id": "30000000001",
    "sandbox_mode": true
  }'
```

Inspect `dry_run_plans`, `entitlement_tier`, `sla_policy`, `priority_transition`, and `escalation` at `Finalize SLA Enforcement Summary`.

### Step 4: Go Live on Schedule

1. Confirm dry-run tier mapping, deadline math, and escalation paths on staging tickets.
2. Set `SANDBOX_MODE=false` (and optionally `SLACK_ENABLED=true` with `SLACK_WEBHOOK_URL`).
3. Activate the workflow in n8n to sweep every 15 minutes or trigger on demand via webhook.

## Configuration / Environment Variables & Parameters

### SLA Matrix, Lookback & Tier Defaults

| Variable | Type | Default | Operational Behavior |
| :--- | :--- | :--- | :--- |
| `HUBSPOT_ACCESS_TOKEN` | string | required | HubSpot Private App bearer token with ticket read/write and company read access. |
| `SANDBOX_MODE` | boolean | `true` | Prevents HubSpot ticket `PATCH` mutations and Slack digests when `true`. |
| `TICKET_LOOKBACK_HOURS` | number (`1-720`) | `48` | Lookback window in hours for searching recently modified HubSpot tickets. |
| `DEFAULT_SUPPORT_TIER` | string | `BRONZE` | Fallback entitlement tier (`BRONZE`, `SILVER`, `GOLD`, `ENTERPRISE`) when no company tier is set. |
| `SLA_ENTERPRISE_FIRST_RESPONSE_MINS` | number (`1-10080`) | `15` | First-response SLA window in minutes for `ENTERPRISE` accounts. |
| `SLA_ENTERPRISE_RESOLUTION_HRS` | number (`0.25-720`) | `4` | Resolution SLA window in hours for `ENTERPRISE` accounts. |
| `SLA_GOLD_FIRST_RESPONSE_MINS` | number (`1-10080`) | `60` | First-response SLA window in minutes for `GOLD` accounts. |
| `SLA_GOLD_RESOLUTION_HRS` | number (`0.5-720`) | `12` | Resolution SLA window in hours for `GOLD` accounts. |
| `SLA_SILVER_FIRST_RESPONSE_MINS` | number (`1-10080`) | `240` | First-response SLA window in minutes for `SILVER` accounts. |
| `SLA_SILVER_RESOLUTION_HRS` | number (`1-720`) | `24` | Resolution SLA window in hours for `SILVER` accounts. |
| `SLA_BRONZE_FIRST_RESPONSE_MINS` | number (`1-10080`) | `1440` | First-response SLA window in minutes for `BRONZE` accounts. |
| `SLA_BRONZE_RESOLUTION_HRS` | number (`1-720`) | `72` | Resolution SLA window in hours for `BRONZE` accounts. |

### Escalation Paths, HubSpot Properties, Retries & Slack

| Variable | Type | Default | Operational Behavior |
| :--- | :--- | :--- | :--- |
| `ESCALATION_PATH_ENTERPRISE` | string | `P1_VP_ENGINEERING_AND_CSM` | Base escalation path for Enterprise tickets (appends `_BREACH_ESCALATION` if resolution is overdue). |
| `ESCALATION_PATH_GOLD` | string | `P2_SUPPORT_LEAD_AND_CSM` | Base escalation path for Gold tickets. |
| `ESCALATION_PATH_SILVER` | string | `SUPPORT_QUEUE_TIER2` | Base escalation path for Silver tickets. |
| `ESCALATION_PATH_BRONZE` | string | `STANDARD_SUPPORT_QUEUE` | Base escalation path for Bronze tickets. |
| `HUBSPOT_SUPPORT_TIER_PROPERTY` | string | `support_tier` | HubSpot company property holding the active contract support tier. |
| `HUBSPOT_SLA_TIER_APPLIED_PROPERTY` | string | `enforced_sla_tier` | HubSpot ticket property recording the enforced tier. |
| `HUBSPOT_RESPONSE_DUE_PROPERTY` | string | `sla_first_response_due_at` | HubSpot ticket property recording the ISO first-response deadline. |
| `HUBSPOT_RESOLUTION_DUE_PROPERTY` | string | `sla_resolution_due_at` | HubSpot ticket property recording the ISO resolution deadline. |
| `HUBSPOT_ESCALATION_PATH_PROPERTY` | string | `sla_escalation_path` | HubSpot ticket property recording the assigned escalation path. |
| `HUBSPOT_ESCALATION_FLAG_PROPERTY` | string | `sla_escalation_triggered` | HubSpot ticket boolean string property (`true`/`false`). |
| `HUBSPOT_PAGE_LIMIT` | number (`1-100`) | `100` | Page size for HubSpot ticket search pagination. |
| `HUBSPOT_MAX_PAGES` | number (`1-200`) | `15` | Maximum ticket search pages fetched per execution. |
| `RETRY_MAX_ATTEMPTS` | number (`1-8`) | `3` | Retry attempts for HTTP `429`, `5xx`, or status `0` errors. |
| `RETRY_BASE_DELAY_MS` | number (`250-15000`) | `1500` | Base delay in milliseconds for exponential backoff retries (`base * 2^(attempt - 1)`). |
| `SLACK_ENABLED` | boolean | `false` | Enables Slack escalation digest posting when `SANDBOX_MODE=false`. |
| `ALERT_ONLY_EXCEPTIONS` | boolean | `true` | When `true`, posts to Slack when errors or escalations occur. |
| `SLACK_WEBHOOK_URL` | string | optional | Slack incoming webhook URL for SLA digests. |

## Data / Payload / Field / Assertion Reference

### Default Tier Matrix Summary

| Tier | First Response SLA | Resolution SLA | Default Priority | Base Escalation Path |
| :--- | :--- | :--- | :--- | :--- |
| `ENTERPRISE` | 15 mins | 4 hrs | `URGENT` | `P1_VP_ENGINEERING_AND_CSM` |
| `GOLD` | 60 mins | 12 hrs | `HIGH` | `P2_SUPPORT_LEAD_AND_CSM` |
| `SILVER` | 240 mins (4 hrs) | 24 hrs | `MEDIUM` | `SUPPORT_QUEUE_TIER2` |
| `BRONZE` | 1440 mins (24 hrs) | 72 hrs | `LOW` | `STANDARD_SUPPORT_QUEUE` |

### Final Summary Schema (`Finalize SLA Enforcement Summary`)

```json
{
  "run_id": "sla_2026-11-29T09-00-00-000Z",
  "generated_at": "2026-11-29T09:00:01.720Z",
  "sandbox_mode": true,
  "mode": "SANDBOX_MODE",
  "status": "COMPLETED",
  "counts": {
    "evaluated_tickets": 2,
    "skipped_closed_tickets": 0,
    "updated_live": 0,
    "dry_run_plans": 2,
    "unchanged_tickets": 0,
    "escalations_flagged": 1,
    "total_errors": 0
  },
  "updated_live": [],
  "dry_run_plans": [],
  "errors": [],
  "should_notify_slack": false,
  "slack_posted": false
}
```

## Error Handling, Rate Limits & Edge Cases

- **Retry & Backoff:** All HubSpot read and `PATCH` requests retry up to `RETRY_MAX_ATTEMPTS` on HTTP `429`, HTTP `5xx`, or status `0` using exponential backoff (`RETRY_BASE_DELAY_MS * 2^(attempt - 1)`).
- **Per-Ticket Error Isolation:** If updating a single ticket fails in live mode, the error is appended to `errors` and remaining tickets continue processing.
- **Unassigned or Multi-Company Tickets:** If a ticket has no associated company or no recognized tier on `HUBSPOT_SUPPORT_TIER_PROPERTY`, it defaults to `DEFAULT_SUPPORT_TIER` (`BRONZE`). If associated with multiple companies, the highest tier (`ENTERPRISE` > `GOLD` > `SILVER` > `BRONZE`) wins.
- **Rollback:** To revert live ticket changes on a test ticket, restore its prior `hs_ticket_priority` and clear the enforced SLA custom properties in HubSpot.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| Ticket resolves to `BRONZE` despite being linked to an Enterprise company | Company `support_tier` property is blank or uses an unrecognized label. | Set `support_tier` to `ENTERPRISE`, `GOLD`, `SILVER`, or `BRONZE` on the company or update `HUBSPOT_SUPPORT_TIER_PROPERTY`. |
| `needs_hubspot_update` is `false` on a test ticket | Ticket already has the exact target priority, deadlines, and escalation path. | Modify `hs_ticket_priority` or `createdate` on the test ticket or pass a fresh `ticket_id` to observe a transition. |
| Live `PATCH` fails with HTTP 403 | HubSpot Private App lacks ticket write scope. | Enable ticket write permission on your HubSpot Private App and refresh `HUBSPOT_ACCESS_TOKEN`. |
| `evaluated_tickets` is `0` on scheduled runs | No tickets were modified within `TICKET_LOOKBACK_HOURS` and are still open. | Pass an explicit `ticket_id` in the webhook payload or increase `TICKET_LOOKBACK_HOURS`. |
| Slack digest does not post | `SANDBOX_MODE` is `true`, `SLACK_ENABLED` is `false`, or `ALERT_ONLY_EXCEPTIONS` is `true` with zero escalations/errors. | Set `SANDBOX_MODE=false`, `SLACK_ENABLED=true`, and configure a valid `SLACK_WEBHOOK_URL`. |

## Repository Layout

```text
n8n-hubspot-support-tier-entitlement-sla-enforcer/
├── workflow.json          # Importable n8n workflow with 15m schedule/webhook triggers, SLA tier policy matrix, and ticket patcher
├── README.md              # Architecture, setup, SLA policy rules, environment variables, troubleshooting, and operational guide
├── DISCLAIMER.md          # Standalone liability limitation and automation risk disclaimer
├── LICENSE                # MIT License (Copyright 2026 dhRobin Systems)
├── CHANGELOG.md           # Version history in Keep a Changelog format starting at v1.0.0
├── .env.example           # Environment variable template with safe placeholders
├── .gitignore             # Git ignore patterns for secrets, credentials, test outputs, and OS/IDE artifacts
└── examples/
    └── sample-output.md   # Sanitized example JSON output from a SANDBOX_MODE=true run
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-support-tier-entitlement-sla-enforcer`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
