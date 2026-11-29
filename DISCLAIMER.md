```markdown
# Disclaimer & Liability Limitation

**Repository:** `n8n-hubspot-support-tier-entitlement-sla-enforcer`  
**Author / Publisher:** DH Robin Systems

## Educational & Architectural Demonstration Notice

Use at your own risk. The code, workflows, scripts, configuration templates, and documentation provided in this repository (`n8n-hubspot-support-tier-entitlement-sla-enforcer`) are provided on an "AS IS" and "AS AVAILABLE" basis for educational and architectural demonstration purposes only, without warranties of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, accuracy, completeness, or non-infringement.

## No Liability

The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, special, consequential, or punitive damages resulting from the use, misuse, inability to use, modification, or deployment of these scripts, configurations, and workflows. This includes, without limitation, inaccurate SLA deadline calculations, misclassified customer support tiers, unintended ticket priority changes or escalation flags, overwritten or corrupted CRM ticket records, API rate-limit exhaustion, or unintended or missed notifications.

## CRM Data, SLA Enforcement & Alerting Risks

Automating CRM ticket queries, company entitlement cross-referencing, priority transitions, SLA deadlines, escalation paths, and notification digests carries inherent operational risks. Misconfigured tier mappings, missing or incorrect custom properties, clock drift or timezone assumptions, stale tokens, bad API calls, or aggressive polling intervals can produce wrong SLA alerts, elevate or lower ticket priorities unexpectedly, overwrite CRM data, exhaust API rate limits, or flood Slack channels. Always verify behavior in `SANDBOX_MODE=true` and test against staging or synthetic records before running against live customer tickets or production environments.

## User Responsibility & Compliance

You are solely responsible for compliance with all applicable laws, regulations, internal policies, and contractual obligations, including data-protection and privacy laws (such as GDPR, CCPA, and CASL), contractual service-level agreements and customer commitments, employment and workplace-monitoring rules that may apply to support team or rep-level performance reporting, API rate limits and quota rules, credential and secret hygiene, and the terms of service of HubSpot, Slack, n8n, and any other third-party platform you connect. You are also solely responsible for proper testing in a safe or staging environment before connecting any workflow or script to production environments, live CRM data, or live notification channels.

Licensed under the MIT License. See [LICENSE](LICENSE) for full license terms.