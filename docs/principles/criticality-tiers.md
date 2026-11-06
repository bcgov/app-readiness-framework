# Criticality Tiers

## Why the application tier matters

An application's tier helps the team decide how much resilience, recovery, security, and
operational preparation it needs. A service that many people depend on, or whose outage
could cause significant harm, generally needs stronger safeguards than a low-impact
internal tool.

The tier is one input to planning. Agree on the application's impact and recovery needs
with the relevant business and technical stakeholders; record the decision and rationale
in the project's readiness record.

## How to classify the application

Choose the **highest tier for which any statement is true**:

- **Tier 1 — Mission-critical:** the application is public or external-facing; an outage
  could cause legal, financial, safety, privacy, or significant reputational harm; it
  handles highly sensitive data; or the business cannot tolerate more than about an hour
  of downtime or meaningful data loss.
- **Tier 2 — Business-important:** an internal team's daily work depends on it; an outage
  is disruptive but can be tolerated for a few hours; or it holds moderately sensitive
  data.
- **Tier 3 — Supporting:** none of the above applies; the application has a limited
  audience and a brief outage would have low impact.

These are starting points, not substitutes for agreeing the application's actual
recovery and performance needs. When the impact is unclear, discuss the classification
with the appropriate project stakeholders before finalizing it.

## What the tiers mean

| | **Tier 1 — Mission-critical** | **Tier 2 — Business-important** | **Tier 3 — Supporting** |
|---|---|---|---|
| **Typical examples** | Public-facing services; core case / court / justice systems; anything where downtime causes legal, financial, safety, or reputational harm | Internal line-of-business apps that a team depends on daily | Internal tools, reporting utilities, low-usage apps |
| **Tolerable downtime (RTO)** | Minutes to ~1 hour | Hours (same business day) | A day or more |
| **Tolerable data loss (RPO)** | Near-zero | Minutes to hours | Up to a day |
| **Availability target** | High (e.g. ≥ 99.9%) | Moderate (e.g. ~99.5%) | Best-effort |
| **Support hours** | Up to 24×7 | Business hours + on-call escalation | Business hours, best-effort |
| **Audience** | Often public / external | Internal staff | Internal, small group |

**Recovery time objective (RTO)** is the target time to restore service after an
interruption. **Recovery point objective (RPO)** is the amount of data loss, measured in
time, that the business can tolerate. Agree actual targets for the application; they drive
design and cost.

## What changes by tier?

The tier affects which checklist items are mandatory, recommended, or optional. The
table summarizes how major expectations scale; use the generated checklist for the
requirements that apply to a particular application.

| Requirement area | Tier 3 | Tier 2 | Tier 1 |
|---|---|---|---|
| **CI/CD pipeline** with SAST, SCA, secret + image scanning | MUST | MUST | MUST |
| **Automated test coverage** | SHOULD (≥ 70%) | MUST (≥ 80%) | MUST (≥ 85%) |
| **SBOM + signed artifacts + provenance** | SHOULD | MUST | MUST |
| **Resilience patterns** (timeouts, retries, circuit breakers, graceful shutdown) | SHOULD | MUST | MUST |
| **Stateless / externalised session** | SHOULD | MUST | MUST |
| **Multiple replicas + PodDisruptionBudget** | MAY | MUST | MUST |
| **HA database / replication** | MAY | SHOULD | MUST |
| **Disaster recovery plan + tested restore** | SHOULD | MUST | MUST |
| **Observability** (metrics, logs, traces) + alerting | SHOULD | MUST | MUST |
| **SLIs/SLOs + error budget** | MAY | SHOULD | MUST |
| **Load / performance test evidence** | MAY | SHOULD | MUST |
| **Chaos / failover test evidence** | — | SHOULD | MUST |
| **Threat model + STRA/PIA** | Per Security & Privacy intake | MUST | MUST |
| **Runbook + on-call model** | SHOULD | MUST | MUST |
| **[Production Readiness Review](../readiness/production-readiness-review.md)** | Lightweight | MUST | MUST |

## What to do next

1. Discuss the application's impact and recovery needs with the relevant stakeholders.
2. Record the tier, rationale, and agreed recovery targets in the
   [readiness record](../reference/readiness-record.md).
3. [Build a checklist](../checklist/checklist-generator.md) using the application's
   characteristics. Use the generated list to plan the applicable work and evidence.

!!! note "Data classification is related but separate"
    Sensitivity/security classification (and whether the app is internal or
    public-facing) also determines which environment/cluster it belongs in and which
    privacy and security assessments are required. Capture it alongside the tier.
