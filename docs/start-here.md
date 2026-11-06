# Start here — for application teams

Use this page to find the next step for your application. The framework is for the whole
project team: different people may contribute based on their responsibilities and
experience. The checklist asks about the application, not the user's role.

## First, choose your path

- **New application:** use the checklist as you plan and build, then review the evidence
  before go-live.
- **Already in production:** use the checklist to identify gaps and organize follow-up
  work. You do not need to treat it as a new-build sequence.

In either case, [build a checklist](checklist/checklist-generator.md) using the
application's characteristics. The checklist is a working aid; the
[Production Readiness Review](readiness/production-readiness-review.md) is the review
before go-live.

!!! tip "The one thing to understand"
    These expectations are intended to be considered through the work, not only at
    handover. Starting early gives the team time to identify requirements and gather
    evidence before the readiness review.

## How to use this framework in four steps

```mermaid
graph LR
    S1[<b>1 · Classify</b><br/>pick your criticality tier] --> S2
    S2[<b>2 · Design</b><br/>NFRs · ADRs · resilience<br/>threat model] --> S3
    S3[<b>3 · Build</b><br/>standard pipeline<br/>tests · scans · SBOM] --> S4
    S4[<b>4 · Prove & hand over</b><br/>readiness review<br/>evidence + sign-off]
```

### Step 1 — Understand the application's impact
Go to **[Criticality Tiers](principles/criticality-tiers.md)** and assign your app a
**Tier 1 / 2 / 3** with the appropriate project stakeholders. The tier helps determine
which requirements apply to the application. When you need a technical or business
decision, involve the people responsible for that area.

### Step 2 — Plan the application
As the design takes shape:

- Capture **non-functional requirements** (how the application needs to perform and
  recover), including the **recovery time objective (RTO)** and **recovery point objective
  (RPO)**. Use the worksheet.
- Record key architecture decisions in **architecture decision records (ADRs)**.
- Plan for **resilience** from the start —
  for example, design so a restart or temporary dependency outage does not unnecessarily
  interrupt users.
- Plan security and privacy assessment activities with the people responsible for them:
  a **Security Threat and Risk Assessment (STRA)** and, where personal information is
  involved, a **Privacy Impact Assessment (PIA)**.

### Step 3 — Build to the guardrails (continuously)
- Use the **standard CI/CD pipeline template** — it brings together build, test, and
  security checks. **CI/CD** means the automated process used to build, test, and deliver
  changes.
- A **software bill of materials (SBOM)** is an inventory of software components; see
  which checklist items apply to the application's tier.
- Keep secrets out of source code and use the approved secrets service for the
  application's platform.
- Ship structured logs and metrics from day one — observability is not a go-live add-on.

### Step 4 — Prove it and hand it over (before go-live)
Work through the **[Production Readiness Review](readiness/production-readiness-review.md)**.
Every item asks for **evidence — a link, a report, a test result — not a yes/no claim.**
Use the [readiness record](reference/readiness-record.md) guidance when recording
readiness decisions and evidence.

---

## What does the team need to deliver?

The generated checklist is the current item-by-item list. It changes based on the
application's tier, platform, audience, delivery model, and whether it is new or already
in production. Use it to identify applicable work and the evidence to gather; avoid
relying on a separate, manually maintained deliverables list.

For vendor work, confirm contractual deliverables in the applicable agreement or
Statement of Work (SOW). The checklist does not replace that agreement.

## What if an item is not complete?

Record the gap and discuss it with the people responsible for the application and the
readiness review. The [Production Readiness Review](readiness/production-readiness-review.md)
describes the review and sign-off information currently available in this framework.
Use the project's applicable governance process for decisions about exceptions or risk
acceptance.

## Already in production?

Select **Existing app (retrofit)** when you
[build the checklist](checklist/checklist-generator.md). Use the results to see what is
already in place, identify gaps, and plan follow-up work. The checklist is a gap
assessment for an existing application, not a sequence of new-build steps.

---

<p style="text-align:center; color: var(--md-default-fg-color--light); font-size:.85rem;">
Questions about applying this to a specific project? Start with the project's
appropriate business, technical, security, and support contacts.
</p>
