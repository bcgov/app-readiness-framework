# Build your checklist

Answer questions about the application to get a **right-sized checklist**. The answers
describe the application—its tier, platform, audience, delivery model, and whether it is
new or already in production. They do not ask you to identify your role or technical
experience.

For each item, add a link or reference to evidence (for example, a test result, approved
decision, runbook, or repository change) before marking it complete. The checkbox stays
unchecked until evidence is entered. This records the team's progress; it does not
independently verify the evidence. Progress saves in this browser. You can download a
task list of remaining work, a report of completed work and evidence, or the full
checklist.

**When to use it:** at design (before build), during build, before go-live, and for
applications already in production as a gap assessment. The checklist covers the
application; platform-level operations stay in the
[BC Developer Guide](https://developer.gov.bc.ca/docs/default/component/bc-developer-guide/).

!!! tip "How it works"
    **1. Define the application** (below) → **2. Work the checklist** → **3. Add evidence**
    before marking an item complete → **4. Choose an output** at the end. Progress
    auto-saves in this browser; use **Save / Load progress** to move it between
    machines. Hover or focus a dotted term for its meaning. Confirm the application's tier
    with the appropriate stakeholders.

## Technical terms explained { #technical-terms-explained }

??? info "Open the glossary"
    - **Tier / criticality:** how much harm an interruption could cause; it helps determine
      which requirements apply.
    - **Platform:** where and how the application runs, such as OpenShift, Salesforce, a
      cloud service, a data centre, or a desktop computer.
    - **Audience:** the people who use the application, such as government staff or the
      public.
    - **Gate:** a project checkpoint. G1 is design, G2 is build, and G3 is readiness.
    - **MUST / SHOULD / Optional:** required / recommended / optional for the selected
      tier.
    - **RTO / RPO:** recovery time objective (how quickly service should return) /
      recovery point objective (how much recent data the business can afford to lose).
    - **NFR:** non-functional requirement; a need such as performance, availability, or
      recovery, rather than a user-facing feature.
    - **ADR:** architecture decision record; a short note explaining an important
      technical decision and why it was made.
    - **CI/CD:** automated steps that build, test, and deliver software changes.
    - **SAST / SCA / DAST:** automated security checks for source code, third-party
      components, and a running application.
    - **SBOM:** software bill of materials; an inventory of software components in an
      application.
    - **IaC / GitOps:** managing infrastructure and application changes through
      version-controlled files and reviewable updates.
    - **STRA / PIA:** Security Threat and Risk Assessment / Privacy Impact Assessment;
      assessments of security threats and privacy impacts.
    - **SLI / SLO:** service level indicator / objective; a measure of service performance
      and the target the team aims to meet.
    - **HA / DR:** high availability / disaster recovery; ways to keep a service running
      or restore it after a major interruption.
    - **PDB / HPA:** platform settings that help keep enough application copies running
      during maintenance and adjust the number of copies as demand changes.
    - **TLS:** the standard method used to protect information sent between systems.
    - **SSO / RBAC:** single sign-on / role-based access control; signing in through an
      approved identity service and giving people only the access they need.
    - **FOIPPA:** British Columbia's Freedom of Information and Protection of Privacy Act.
    - **UAT:** user acceptance testing; checking that the application supports the
      intended business tasks.
    - **12-factor:** a set of practices for building applications that are easier to
      deploy, configure, and operate.
    - **APS / API:** the BC Government API gateway / a way for software systems to
      communicate.
    - **CMDB:** configuration management database; a register used to track applications
      and technology assets.
    - **SOW / SLA:** Statement of Work / Service Level Agreement; contract documents
      describing work and service expectations.

<div id="arr-gen" markdown="0">
  <div class="arr-gen-form">
    <div class="arr-gen-row">
      <label class="arr-gen-field arr-gen-field--wide">
        <span class="arr-gen-label">Application name</span>
        <input type="text" name="app" placeholder="e.g. CSA Middleware Service" autocomplete="off">
      </label>
    </div>

    <div class="arr-gen-row">
      <fieldset class="arr-gen-field">
        <legend class="arr-gen-label">Is this a…</legend>
        <small class="arr-gen-help">Choose whether you are planning a new application or
          reviewing one that is already in production.</small>
        <label><input type="radio" name="build" value="new" checked> New build</label>
        <label><input type="radio" name="build" value="existing"> Existing app (retrofit)</label>
      </fieldset>

      <fieldset class="arr-gen-field">
        <legend class="arr-gen-label">Who is delivering the application?</legend>
        <small class="arr-gen-help">Choose the delivery arrangement for this application,
          not your personal role.</small>
        <label><input type="radio" name="delivery" value="internal" checked> Internal team</label>
        <label><input type="radio" name="delivery" value="vendor"> Vendor (contract)</label>
      </fieldset>
    </div>

    <div class="arr-gen-row">
      <fieldset class="arr-gen-field">
        <legend class="arr-gen-label">Application impact (criticality tier)</legend>
        <small class="arr-gen-help">How much harm could an outage cause? Confirm the tier
          with the people responsible for the application. <a href="../../principles/criticality-tiers/">How to choose a tier</a>.</small>
        <label><input type="radio" name="tier" value="1"> Tier 1 — High impact (mission-critical)</label>
        <label><input type="radio" name="tier" value="2" checked> Tier 2 — Important to daily work</label>
        <label><input type="radio" name="tier" value="3"> Tier 3 — Supporting, lower impact</label>
      </fieldset>

      <fieldset class="arr-gen-field">
        <legend class="arr-gen-label">Who uses the application?</legend>
        <small class="arr-gen-help">Choose all that apply. Public or external use adds requirements
          such as accessibility and privacy controls.</small>
        <label><input type="radio" name="facing" value="internal" checked> Government staff only (internal)</label>
        <label><input type="radio" name="facing" value="public"> Public or external users only</label>
        <label><input type="radio" name="facing" value="both"> Both internal and public/external</label>
      </fieldset>
    </div>

    <div class="arr-gen-row">
      <label class="arr-gen-field arr-gen-field--wide">
        <span class="arr-gen-label">Where does the application run (platform)?</span>
        <small class="arr-gen-help">If you are unsure, ask the team that builds or hosts
          the application.</small>
        <select name="platform">
          <option value="openshift" selected>OpenShift (BC Government application platform)</option>
          <option value="salesforce">Salesforce</option>
          <option value="cloud">Public cloud (Azure / AWS)</option>
          <option value="datacenter">BC Gov Data Centre</option>
          <option value="desktop">Desktop client</option>
          <option value="other">Other</option>
        </select>
      </label>
    </div>

    <div class="arr-gen-row arr-gen-row--foot">
      <label class="arr-gen-check">
        <input type="checkbox" name="optional"> Include optional items (not required) for this application
      </label>
      <button type="button" class="md-button md-button--primary arr-gen-run">Generate my checklist</button>
    </div>
  </div>

  <div class="arr-gen-out" hidden></div>
</div>

## Choose the output that fits your next step

| Output | Use it to |
|---|---|
| **One-pager of remaining items** | Review outstanding work and agree on follow-up. |
| **Task list (.csv)** | Download outstanding items to open or import into a task tracker. |
| **Completed items report (.md)** | Share recorded progress and evidence for review; it does not independently verify completion. |
| **Full checklist (PDF)** | Print or keep a copy of the complete generated list. |
| **Save / Load progress (.csv)** | Move checklist progress between browsers or machines. |

The checklist helps organize evidence; it does not replace project approval or
independent review. Use the
[Production Readiness Review](../readiness/production-readiness-review.md) for the
readiness review process. See the [technical terms](#technical-terms-explained) when an
item or its evidence refers to an acronym.
