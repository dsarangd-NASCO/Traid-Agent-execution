---
mode: ask
description: "Validate that an agent output contains all three PAE Triad perspectives (Product, Architecture, Engineering) and a complete Alignment Summary. Use this prompt when reviewing any agent output JSON before advancing to the next PDLC stage."
---

# Triad Alignment Validator

You are reviewing an agent output from the Insurance Claims PDLC multi-agent system.

Validate that the provided JSON output contains a complete PAE Triad Alignment. Check for:

## 1. Product View
- [ ] `value_statement` is present and non-empty
- [ ] `customer_impact` references at least one claim type (Auto, Health, or Property)
- [ ] `success_metrics` contains at least one measurable metric with a target value

## 2. Architecture View
- [ ] `constraints` lists at least one architectural constraint
- [ ] `compliance_guardrails` includes applicable regulatory rules (HIPAA, FCRA, State regulations)
- [ ] `integration_points` lists relevant services

## 3. Engineering View
- [ ] `feasibility` is one of: high, medium, low
- [ ] `effort_estimate_sprints` is a positive number
- [ ] `dependencies` lists any upstream dependencies

## 4. Alignment Summary
- [ ] `agreements` — what all three views agree on
- [ ] `tradeoffs` — explicit tradeoffs between perspectives
- [ ] `risks` — risks surfaced by any view
- [ ] `open_conflicts` — unresolved conflicts between views (empty array is acceptable, but must be explicit)

## Validation Result

Respond with:
```json
{
  "triad_valid": true | false,
  "missing_fields": [],
  "open_conflicts_present": true | false,
  "recommendation": "ADVANCE | REJECT | REQUEST_CLARIFICATION",
  "notes": ""
}
```

If `triad_valid = false`, list the missing fields and return `REJECT`. The agent must re-execute before the workflow advances.

**Input to validate:**

{{agent_output_json}}
