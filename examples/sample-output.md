# Sample Output (`SANDBOX_MODE=true`)

Sanitized output emitted at `Finalize SLA Enforcement Summary` during a sandbox test run:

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
  "dry_run_plans": [
    {
      "ticket_id": "30000000001",
      "subject": "zzz_TEST_Enterprise_SSO_Timeout",
      "company_name": "zzz_TEST_Apex_Enterprise",
      "entitlement_tier": "ENTERPRISE",
      "sla_policy": {
        "first_response_minutes": 15,
        "resolution_hours": 4,
        "response_due_iso": "2026-11-29T08:45:00.000Z",
        "resolution_due_iso": "2026-11-29T12:30:00.000Z",
        "response_overdue": true,
        "resolution_overdue": false
      },
      "priority_transition": {
        "previous_priority": "MEDIUM",
        "effective_priority": "URGENT",
        "changed": true
      },
      "escalation": {
        "required": true,
        "path": "P1_VP_ENGINEERING_AND_CSM_BREACH_ESCALATION"
      },
      "needs_hubspot_update": true,
      "desired_properties": {
        "hs_ticket_priority": "URGENT",
        "enforced_sla_tier": "ENTERPRISE",
        "sla_first_response_due_at": "2026-11-29T08:45:00.000Z",
        "sla_resolution_due_at": "2026-11-29T12:30:00.000Z",
        "sla_escalation_path": "P1_VP_ENGINEERING_AND_CSM_BREACH_ESCALATION",
        "sla_escalation_triggered": "true"
      }
    },
    {
      "ticket_id": "30000000002",
      "subject": "zzz_TEST_Bronze_CSV_Export_Question",
      "company_name": "zzz_TEST_Summit_Starter",
      "entitlement_tier": "BRONZE",
      "sla_policy": {
        "first_response_minutes": 1440,
        "resolution_hours": 72,
        "response_due_iso": "2026-11-30T08:30:00.000Z",
        "resolution_due_iso": "2026-12-02T08:30:00.000Z",
        "response_overdue": false,
        "resolution_overdue": false
      },
      "priority_transition": {
        "previous_priority": "MEDIUM",
        "effective_priority": "LOW",
        "changed": true
      },
      "escalation": {
        "required": false,
        "path": "STANDARD_SUPPORT_QUEUE"
      },
      "needs_hubspot_update": true,
      "desired_properties": {
        "hs_ticket_priority": "LOW",
        "enforced_sla_tier": "BRONZE",
        "sla_first_response_due_at": "2026-11-30T08:30:00.000Z",
        "sla_resolution_due_at": "2026-12-02T08:30:00.000Z",
        "sla_escalation_path": "STANDARD_SUPPORT_QUEUE",
        "sla_escalation_triggered": "false"
      }
    }
  ],
  "errors": [],
  "should_notify_slack": false,
  "slack_posted": false
}