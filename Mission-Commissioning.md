Mission Commissioning is the use case in which `spod` helps determine whether a newly launched spacecraft, a modified spacecraft configuration, or a changed ground-processing chain is ready for routine precise orbit determination.

The objective is broader than producing an orbit.

During commissioning, the key question is:

> **Is the complete tracking and POD chain behaving well enough to enter or resume operations?**

---

## User

Typical users include:

- mission operations teams;
- flight-dynamics and POD engineers;
- GNSS specialists;
- spacecraft engineers;
- ground-segment integrators;
- commissioning and acceptance teams.

These users need a shared operational view of whether tracking data, spacecraft metadata, scientific processing, and orbit quality are all behaving as expected.

---

## Problem

Early mission operations are rarely perfectly clean.

A newly commissioned spacecraft may show unexpected behaviour related to:

- GNSS availability;
- observation gaps;
- timing;
- receiver clock behaviour;
- spacecraft metadata;
- antenna configuration;
- center-of-mass information;
- attitude information;
- supporting products;
- estimation convergence;
- orbit quality.

Similar problems can also appear after major changes such as:

- GNSS receiver reconfiguration;
- antenna metadata updates;
- spacecraft configuration changes;
- ground-segment upgrades;
- changes in POD processing strategy;
- major software changes.

Without a structured workflow, commissioning often depends on a collection of one-off plots, scripts, and manual expert interpretation.

`spod` should help turn that analysis into a repeatable process.

---

## Desired outcome

Given representative tracking data and a mission definition, the user should receive:

```text id="29yrcs"
POD result
+
tracking-data assessment
+
processing diagnostics
+
quality findings
+
commissioning decision support
```

The purpose is not necessarily to reduce commissioning to a single automatic PASS or FAIL.

The product should instead make the evidence clear enough for a mission team to decide whether the tracking and POD chain is ready for operational use.

---

## Conceptual workflow

```text id="ez2bs4"
spacecraft tracking data
          +
mission information
          +
supporting products
          +
commissioning criteria
          |
          v
        spod
          |
          +-- inspect data availability
          +-- run the POD workflow
          +-- evaluate processing behaviour
          +-- assess orbit quality
          +-- compare independent evidence
          +-- summarize findings
          |
          v
commissioning assessment
+
orbit products
+
diagnostics
+
provenance
```

The normal POD process remains central.

Commissioning adds a broader assessment of whether the complete operational chain behaves as expected.

---

## Commissioning triggers

This use case may apply during:

### Launch and early orbit phase

The mission is establishing whether onboard tracking and ground processing work correctly for the first time.

### GNSS receiver changes

The spacecraft receiver configuration, firmware, tracking strategy, or observation output changes.

### Spacecraft metadata changes

Important information such as antenna or center-of-mass metadata is updated.

### Ground-processing changes

A significant change is introduced into the operational POD system.

### Anomaly investigation

The mission observes degraded orbit quality or unusual tracking behaviour and needs a structured assessment.

---

## Input data assessment

Before interpreting the orbit solution, the team needs confidence in the input data.

The commissioning workflow should help assess questions such as:

- Is tracking data present for the expected interval?
- Are there unexpected gaps?
- Is the observation rate consistent?
- Are expected GNSS constellations or signals available?
- Are time tags plausible and continuous?
- Are there obvious changes in receiver behaviour?
- Is the mission metadata consistent with the processing interval?

The purpose is not to turn `spod` into a general telemetry-analysis platform.

The focus is specifically on information relevant to the POD workflow.

---

## POD behaviour

The commissioning workflow should exercise the same fundamental POD process intended for routine operations.

Relevant evidence may include:

- whether the solution can be initialized;
- whether estimation converges;
- observation acceptance and rejection;
- residual behaviour;
- estimated parameter behaviour;
- continuity of the resulting trajectory;
- uncertainty information;
- sensitivity to expected mission conditions.

A special commissioning algorithm should not be required merely because the mission is in commissioning.

The value comes from applying the operational workflow with richer diagnostics and acceptance criteria.

---

## GNSS receiver behaviour

For onboard-GNSS missions, the quality of the orbit solution depends strongly on receiver behaviour.

Commissioning may therefore need to expose indicators related to:

- observation availability;
- tracked satellites;
- signal continuity;
- receiver clock behaviour;
- systematic residual patterns;
- unexpected measurement rejection.

These indicators can help distinguish:

```text id="m8b2ky"
spacecraft / receiver issue
```

from:

```text id="3suy1t"
POD modelling or processing issue
```

This distinction is often essential during commissioning.

---

## Orbit quality

A converged solution should still be evaluated independently where possible.

Relevant evidence may include:

- comparison with an onboard navigation solution;
- comparison with another ground-generated orbit;
- comparison with a trusted external product;
- independent tracking validation;
- continuity between consecutive arcs.

This helps determine whether the POD result is merely numerically stable or genuinely accurate.

See [[Independent Orbit Validation]].

---

## Commissioning findings

The workflow should summarize findings in terms that are useful to a mission team.

For example:

```text id="4cz3pr"
GNSS availability        PASS
observation continuity   WARNING
time consistency         PASS
receiver clock           WARNING
POD convergence          PASS
measurement residuals    PASS
orbit continuity         PASS
independent validation   NOT AVAILABLE
```

These categories are illustrative.

The important product concept is that the user receives a structured explanation rather than only raw numerical output.

---

## PASS, WARNING, and FAIL

Commissioning is naturally suited to graded findings.

### PASS

Observed behaviour is consistent with the expected operational state.

### WARNING

Processing succeeds, but something deserves investigation or continued monitoring.

### FAIL

The condition prevents reliable operational use or violates an important commissioning requirement.

### NOT AVAILABLE

A relevant assessment cannot be performed because the required information is unavailable.

For example, the absence of independent tracking should not necessarily cause the complete commissioning process to fail.

It should instead be reported explicitly.

---

## Acceptance criteria

Commissioning criteria depend on the mission.

Different spacecraft may have different expectations for:

- tracking availability;
- allowable gaps;
- residual levels;
- convergence;
- orbit agreement;
- uncertainty;
- continuity.

`spod` should support mission-specific acceptance definitions while keeping the underlying scientific calculations reusable.

Conceptually:

```text id="4neek6"
measurements and diagnostics
           |
           v
mission commissioning criteria
           |
           v
PASS / WARNING / FAIL
```

---

## Human interpretation

Commissioning is not necessarily a fully autonomous process.

Experts may need to interpret unusual behaviour, correlate it with spacecraft events, or decide whether a warning is operationally acceptable.

`spod` should therefore support human decision-making rather than attempt to hide all complexity behind a single score.

The objective is:

> Present the relevant evidence consistently and reproducibly.

---

## Reproducibility

A commissioning assessment should remain traceable to:

- mission configuration;
- observation data;
- supporting products;
- processing definition;
- generated orbit;
- diagnostics;
- quality criteria;
- findings.

This allows teams to compare assessments across:

- different days;
- configuration changes;
- receiver changes;
- software changes;
- different phases of commissioning.

---

## Transition to routine operations

Commissioning should connect naturally to normal processing.

Conceptually:

```text id="g6xeq5"
commissioning
     |
     | same fundamental POD workflow
     v
routine operation
```

The workflow used to prove the system is ready should not be fundamentally different from the workflow used once routine operations begin.

Commissioning may add diagnostics and stricter review, but it should exercise the real operational processing chain.

---

## Recommissioning

Commissioning is not limited to the first days of a mission.

The same use case may be valuable after major changes.

For example:

```text id="8t2km6"
receiver firmware update
        |
        v
recommissioning assessment
        |
        v
return to routine processing
```

This provides a controlled way to verify that important modifications have not degraded tracking or orbit determination.

---

## Relationship to other use cases

### Operational GNSS POD

Commissioning relies on the same POD workflow intended for routine operations.

See [[Operational GNSS POD]].

### Independent Orbit Validation

Independent comparisons provide strong evidence during commissioning.

See [[Independent Orbit Validation]].

### Processing Classes

A commissioning campaign may use different data-availability or processing policies from routine operational processing.

See [[Processing Classes]].

---

## Product objective

This use case is successful when `spod` makes the following interaction natural:

> **Process representative mission data, expose whether the tracking and POD chain behaves as expected, and provide enough reproducible evidence for the mission team to decide whether the system is ready for operations.**