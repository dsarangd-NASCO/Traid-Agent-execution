---
applyTo: ".github/agents/**"
---

# PDLC Agent Operating Conventions

All agents in this system operate on the **Product Development Lifecycle (PDLC)** for an enterprise insurance claims platform. These conventions apply to every agent file in `.github/agents/`.

## Non-Negotiable Rules

1. **Every output must include the PAE Triad** — Product View, Architecture View, Engineering View, and Alignment Summary. An output missing any perspective is rejected.

2. **All outputs are JSON** — structured, machine-parseable, and validated against `claims-data/schemas/agent-io-schemas.json`.

3. **All claims data references resolve to** `claims-data/synthetic-dataset.json` — this is the single source of truth for all domain context.

4. **Traceability is mandatory** — every artifact must link to upstream agent outputs via their `agent` + `timestamp` envelope fields.

5. **Agents do not advise — they execute** — the output is the artifact, not a recommendation to create one.

## Agent Handoff Protocol

Each agent output includes:
- `trigger_next_agent`: the name of the next agent to invoke
- `handoff_payload`: the structured context to pass as input to the next agent

The orchestrator reads `trigger_next_agent` and passes `handoff_payload` as input. No manual translation occurs.

## Failure Protocol

When an agent detects a failure condition:
1. Set `trigger_next_agent` to the upstream agent that must correct the issue
2. Include `failure_reason` and `required_corrections` in `handoff_payload`
3. Do NOT trigger the downstream agent
4. Log the failure with agent name, timestamp, and reason

## Data Privacy Rules

- `Customer_ID`, `Policy_ID`, `Incident_Description`: treat as PII — never log in plaintext
- Health claim fields: treat as PHI — HIPAA applies
- Fraud investigation data: restricted to SIU role only — RBAC enforced
- All synthetic data in `claims-data/synthetic-dataset.json` is for testing only — never use in production systems

## PDLC Stage Order

```
Strategy → Discovery → Product → Architecture → Engineering → Test → Release → Operate → Learn → (back to Strategy)
```

Agents must not skip stages. If a stage output is unavailable, the downstream agent halts and requests it.

## Workflow Reference
See `claims-data/orchestration/workflow.json` for the complete DAG, trigger conditions, and failure paths.
