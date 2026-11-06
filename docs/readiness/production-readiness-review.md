# Production Readiness Review (PRR)

The Production Readiness Review (PRR) is a review of whether an application is ready to
go live and be supported. It brings together evidence gathered while the application is
planned, built, and prepared for operation; it is not intended to be a second checklist
that duplicates that work.

## Choose the path that fits

### New application

Use the checklist while planning and building. Before go-live, the project team brings
the applicable evidence to the readiness review. The review is the checkpoint before
production operation, not a request to recreate all the evidence at the end.

### Application already in production

Use the checklist as a gap assessment. Identify what is already in place, record gaps,
and plan follow-up work. This path is an assessment of an existing service, not a new
application's go-live sequence.

## Who participates?

The project should involve the people responsible for the application and the areas
being reviewed. The sign-off table below identifies the roles currently shown in this
framework. Participants should review the evidence relevant to their area and record
their decision through the applicable project process.

!!! info "How it's run"
    The [readiness record](../reference/readiness-record.md) guidance describes how
    readiness information and evidence can be tracked over time. The depth of review
    scales by [criticality tier](../principles/criticality-tiers.md).

## Get your review checklist

The review checklist is generated from the shared checklist items, rather than
maintained separately on this page. Its contents depend on the application's tier,
platform, audience, delivery model, and whether it is new or already in production.

[:octicons-arrow-right-24: Build your readiness checklist](../checklist/checklist-generator.md){ .md-button .md-button--primary }

Answer the application questions to see the items that apply across **design, build,
resilience, data and recovery, observability, security, operability**, and (for
vendor-built applications) contractual deliverables. Add evidence references as work is
completed. A checked item records progress; it is not an independent verification of
the evidence.

---

## Sign-off

Use the project's applicable process to record review decisions. The framework lists
these participant roles but does not define project-specific decision authority.

| Role | Name | Decision | Date |
|---|---|---|---|
| Product owner | | Approve / Conditional / Reject | |
| Architecture | | | |
| Operations / SRE | | | |
| Security & Privacy | | | |

**Outstanding items:** record unresolved items and their follow-up through the applicable
project process. This framework does not specify who may approve an exception or risk
acceptance; confirm that authority with the project's governance owner.
