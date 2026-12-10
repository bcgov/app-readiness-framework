---
title: Home
hide:
  - toc
  - navigation
---

<div class="arr-hero" markdown>
<span class="arr-eyebrow">:material-shield-check: Draft · MVP for review</span>

# Application Development, Readiness &amp; Resilience Framework

<p class="arr-tagline">Practical expectations for building and running applications that are
<strong>supportable, secure, and resilient</strong> — for project teams, vendors, and support teams.</p>

[Choose your path](#choose-where-to-start){ .md-button .md-button--primary }
[How to use this framework](start-here.md){ .md-button }
</div>

## Choose where to start

<div class="grid cards" markdown>

-   __Starting a new application?__

    ---

    Use the checklist to identify expectations for planning, design, delivery, and
    production readiness.

    [:octicons-arrow-right-24: Start a new application checklist](checklist/checklist-generator.md?build=new#arr-gen)

-   __Is the application already in production?__

    ---

    Use the checklist as a gap assessment. Identify what is in place and what needs
    follow-up; it is not a new-build plan.

    [:octicons-arrow-right-24: Assess an existing application](checklist/checklist-generator.md?build=existing#arr-gen)

</div>

## What this framework does

It describes readiness expectations across an application's lifecycle. A generated
checklist helps a team see which items apply to its application, track progress, and
gather evidence for review. The checklist asks about the **application**—such as its
platform, audience, and delivery model—not the user's role or technical experience.

!!! tip "Use it throughout the work"
    Start early, revisit the checklist as the application changes, and use the Production
    Readiness Review to review readiness before go-live. For an application already in
    production, use the checklist to identify gaps and plan follow-up work.

## When to use it

| Stage | How the checklist helps |
|---|---|
| **Design** | Set the criticality tier and capture decisions and requirements before build starts. |
| **Build** | Confirm pipeline, security and resilience expectations as the application is delivered. |
| **Before go-live** | Gather evidence for the [Production Readiness Review](readiness/production-readiness-review.md). |
| **In production** | Run it as a gap assessment and plan follow-up. Tier terms follow the [criticality tiers](principles/criticality-tiers.md). |

For the readiness record format, see the [readiness record](reference/readiness-record.md).

---
<p style="text-align:center; color: var(--md-default-fg-color--light); font-size:.78rem;">
This is a living document. Propose changes via pull request · Last reviewed: see page footer / Git history.
</p>
