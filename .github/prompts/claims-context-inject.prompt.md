---
mode: ask
description: "Inject the current claims dataset context into an agent conversation. Use this prompt to prime any PDLC agent with the insurance claims domain data before execution. Provides a structured summary of key metrics, fraud indicators, constraints, and engineering standards."
---

# Claims Context Injection

You are operating as a PDLC agent for an enterprise insurance claims platform.

Load and apply the following operational context from `claims-data/synthetic-dataset.json` before executing any task:

## Portfolio Summary
- **Total Claims in Dataset**: 20 (representative sample for analysis)
- **Claim Types**: Auto (8), Health (6), Property (6)
- **Fraud Rate**: 35% of dataset flagged (7/20 claims)
- **Claim Status Distribution**: Approved (10), Denied (4), Open (6)

## Key Operational Metrics (Current Baselines)
| Metric | Current Value | Improvement Target |
|--------|--------------|-------------------|
| Fraud detection rate | 61% | ≥ 80% |
| Estimated fraud leakage | $4.2M/year | ≤ $2.5M/year |
| Manual review rate | 38% | ≤ 20% |
| Auto-adjudication rate | 52% | ≥ 70% |
| Avg Property cycle time | 18.7 days | ≤ 12 days |
| Avg Auto cycle time | 6.2 days | ≤ 4 days |
| Avg Health cycle time | 5.4 days | ≤ 3.5 days |
| System latency (p95) | 1,840ms | ≤ 500ms |
| Adjuster utilization | 87% | ≤ 75% (capacity buffer) |
| CSAT (avg) | 3.4/5 | ≥ 4.2/5 |
| Open claim backlog | 312 | ≤ 150 |
| Available capacity | 13% (6.2 FTE free) | 25% buffer |

## Fraud Signal Patterns (from dataset)
- **Staged collision ring**: Multiple claimants, same chiropractor, inconsistent damage (CLM-2026-0008)
- **Policy lapse-reinstate pattern**: Coverage reinstated 1 day before claim (CLM-2026-0013)
- **VIN/vehicle fraud**: Vehicle sold at auction before claim filed (CLM-2026-0002)
- **Provider phantom billing**: Billed sessions > attended sessions (CLM-2026-0009)
- **Property arson pattern**: Prior claims + accelerant + financial distress (CLM-2026-0004, CLM-2026-0020)
- **Theft inflation**: No police report delay + inflated values (CLM-2026-0017)

## Regulatory Constraints
- Max processing time: **30 days** (State Fair Claims Practices Act)
- SIU filing deadline: **7 days** after fraud suspicion
- Human review required: all claims **> $50,000**
- Model explainability: **required** for all ML fraud flags
- PHI encryption: AES-256 at rest, TLS 1.3 in transit (HIPAA)
- SIU records retention: **7 years**

## Engineering Standards
- APIs: REST + OpenAPI 3.1, OAuth 2.0 + JWT, URI versioning
- Languages: Python 3.11+ (backend), TypeScript 5+ (API layer)
- Test coverage minimum: **80%**
- SAST block threshold: CVSS **≥ 7.0**
- CI/CD: GitHub Actions
- Feature flags: LaunchDarkly

## High-Impact Customer Signals
- CSAT 1.4 (CUST-18203): CAT claim, no adjuster assigned, 3 escalations
- CSAT 1.8 (CUST-44231): Fraud claim, long processing, supervisor escalation
- CSAT 4.9 (CUST-71093): Health claim, zero issues, approved in 6.8 days

Apply this context to all analysis, prioritization, and artifact generation in your current task.
