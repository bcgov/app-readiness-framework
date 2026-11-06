# Readiness record

The readiness record is the project's place to bring together an application's
classification, decisions, evidence references, and review outcomes. It is not another
checklist: the generated checklist identifies applicable items, while the record helps
the project track decisions and evidence over the application's lifecycle.

The project should identify who maintains the record and who needs to review it. Create
or identify the record early, update it as decisions and evidence become available, and
use it to support the readiness review and handover.

!!! note "Where the record lives"
    This framework does not name a records system or replace government records
    management requirements. Confirm the official project file of record and retention
    practices with the responsible project or records-management owner.

## How it fits the lifecycle

```mermaid
graph LR
    A["Open the record at G1"] --> B["Set tier, RTO/RPO,<br/>data classification"]
    B --> C["Attach evidence through<br/>the build — G2/G3"]
    C --> D["Complete the PRR<br/>and sign off — G3"]
    D --> E["Approved — registered in the<br/>asset/config register · G4"]
```

## What to include

- **Identity** — application name, delivery team / vendor, product owner, assigned reviewer.
- **Classification** — [criticality tier](../principles/criticality-tiers.md) and justification, plus data classification.
- **Targets** — RTO/RPO and the key NFRs agreed at G1.
- **Evidence** — links to the artifacts each checklist item asks for (repo, PR, test report, STRA, runbook, …).
- **Review outcome** — the [Production Readiness Review](../readiness/production-readiness-review.md) decision and date, plus any outstanding items recorded through the applicable process.

The project decides how these references are stored in its official record. Follow the
applicable records-management requirements and confirm record ownership and approval
responsibilities for the project.
