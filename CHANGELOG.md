# Changelog

All notable changes to `n8n-hubspot-support-tier-entitlement-sla-enforcer` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-29

### Added
- Fifteen-minute schedule trigger and authenticated `POST` webhook (`/webhook/hubspot-sla-enforcer`) with optional single-ticket `ticket_id` override.
- Configuration validator (`Load & Validate SLA Policy Config`) enforcing `SANDBOX_MODE=true` by default and building the Bronze/Silver/Gold/Enterprise SLA policy matrix.
- Paginated HubSpot ticket search and batch-read company entitlement loader (`Fetch Recent Tickets & Company Entitlements`).
- Entitlement cross-referencing, response/resolution deadline calculation, dynamic priority elevation, and escalation path assignment (`Cross-Reference Contract SLA & Timers`).
- Diff-aware sandbox-safe HubSpot ticket updater (`Enforce SLA Properties & Escalation State`) with exponential backoff retries.
- Sandbox-gated Slack SLA escalation digest (`Post Slack SLA Escalation Digest`) and structured final summary (`Finalize SLA Enforcement Summary`).
- Complete repository documentation (`README.md`, `DISCLAIMER.md`, `LICENSE`, `CHANGELOG.md`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).