# spod

**Operational Precise Orbit Determination infrastructure built on Siderust.**

`spod` turns tracking data, mission configuration, supporting datasets, and operational policy into **reproducible Precise Orbit Determination runs, standard orbit products, quality reports, and auditable provenance**.

It is not a second astrodynamics library.

Reusable scientific and numerical capabilities belong in [[Siderust](https://github.com/Siderust/siderust)](https://github.com/Siderust/siderust). `spod` builds an operational product on top of those capabilities.

---

## Product vision

The core product promise is:

> Given tracking data, supporting products, and a mission configuration, `spod` produces a controlled and auditable POD run with orbit products, diagnostics, quality status, and complete provenance.

The long-term target is a service that can be used locally, embedded in a ground segment, deployed in a container, or exposed through an API without changing its scientific execution model.

### North Star workflow

```text
onboard GNSS observations
        +
precise supporting products
        +
mission configuration
        |
        v
      spod
        |
        +-- resolve and validate inputs
        +-- construct the POD problem
        +-- orchestrate Siderust science
        +-- estimate the orbit
        +-- evaluate convergence and quality
        +-- generate standard products
        +-- record complete provenance
        |
        v
precise orbit + QC + artifacts + manifest
```

The first major product milestone is:

> **Real onboard GNSS observations → automated precise LEO orbit + QC + standard products + full provenance.**

See [[Operational GNSS POD]].

---

## spod and Siderust

The boundary between the two projects is intentional.

### Siderust

Siderust owns reusable scientific functionality:

- astrodynamics and force models;
- propagation and variational equations;
- observation models;
- orbit-estimation algorithms;
- frames, time, units, and physical primitives;
- standard space and geodesy formats;
- reusable scientific QC;
- standard product serialization.

### spod

`spod` owns operational product behavior:

- POD workflows;
- run and job configuration;
- mission profiles;
- input resolution and acquisition policy;
- orchestration of Siderust components;
- operational quality policy;
- artifact management;
- provenance and reproducibility;
- CLI and REST interfaces;
- reprocessing and fleet orchestration;
- observability and deployment.

The governing rule is:

> **Remove duplicated implementation, not product capability.**

If Siderust implements the required science, `spod` should consume it rather than duplicate it.

If Siderust does not yet provide the required semantics, `spod` must not silently downgrade or remove the product capability.

See [[Product Boundaries and Feature Parity]].

---

## What spod should be good at

A scientific library answers questions such as:

> How do I propagate this state?

> How do I parse this RINEX file?

> How do I build this observation model?

`spod` should answer a different question:

> **Run the supported POD workflow for this spacecraft and tell me whether the result is operationally acceptable.**

That means a successful `spod` run is more than a solver returning successfully.

It should produce:

```text
run.manifest.json
products/orbit.sp3
products/orbit.oem
residuals/residuals.csv
qc/qc.json
qc/qc.html
```

where applicable, together with enough metadata to explain exactly which data, configuration, software, models, and processing baseline produced the result.

---

## Core product use cases

### [[Operational GNSS POD]]

Generate precise LEO orbit products from onboard GNSS observations and supporting precise products.

This is the primary product workflow and current North Star.

### [[Independent Orbit Validation]]

Compare an operational orbit against an independent reference and generate reproducible RTN/RAC statistics, quality gates, and validation reports.

This can be useful even when `spod` is not the customer's primary POD engine.

### [[Mission Commissioning]]

Assess GNSS availability, timing, receiver behavior, residuals, convergence, and external-orbit agreement during early mission operations or after major configuration changes.

### [[Historical Reprocessing]]

Regenerate historical orbit products under a new processing baseline while preserving reproducibility, resumability, and campaign-level QC.

### [[Fleet and Constellation POD]]

Apply controlled POD workflows across many spacecraft with per-spacecraft provenance, retries, quality status, and fleet-level visibility.

### [[Processing and Latency Classes]]

Support explicit rapid, routine, and final processing policies with controlled input availability, fallback, priority, and publication behavior.

---

## Reference and extension use cases

Not every scientifically interesting mission belongs in the `spod` core.

Mission-specific work can demonstrate how the platform is extended without becoming permanent product surface.

For example, **LISA** is better treated as a reference use case rather than a `spod` Cargo feature. Its reusable scientific pieces already belong in Siderust; `spod` only needs mission-specific orchestration if there is a useful operational workflow to demonstrate.

See [[Reference Use Cases]].

---

## Product principles

1. **Capabilities matter more than module paths.** A local Rust module can disappear while the user-facing capability remains.

2. **No silent scientific downgrade.** Replacing an implementation requires equivalent semantics for the supported workflow.

3. **Every run is auditable.** Inputs, configuration, versions, outputs, and quality decisions must be traceable.

4. **Quality is an output.** Execution success and orbit-quality success are separate concepts.

5. **CLI and REST are interfaces to the same application.** They must not implement separate scientific workflows.

6. **Automation is part of the product.** Input resolution, retries, reprocessing, artifact publication, and QC should not depend on bespoke shell scripts.

7. **Mission-specific science is not automatically core product functionality.** It should be upstreamed, isolated as a reference example, or justified by a concrete operational use case.

---

## Current status

`spod` is currently an **engineering preview**.

The repository already has:

- a deterministic synthetic POD workflow;
- canonical Siderust-backed POD science;
- reproducible run manifests;
- standard orbit and residual products;
- CLI and experimental REST interfaces;
- Docker deployment;
- CI and service smoke coverage.

The major missing transition is from the current synthetic reference workflow to a validated **real-data operational POD workflow**.

See [[Roadmap]].

---

## Wiki navigation

### Product

- [[Product Vision]]
- [[Personas and Users]]
- [[Product Boundaries and Feature Parity]]
- [[Capabilities]]
- [[Roadmap]]

### Use cases

- [[Operational GNSS POD]]
- [[Independent Orbit Validation]]
- [[Mission Commissioning]]
- [[Historical Reprocessing]]
- [[Fleet and Constellation POD]]
- [[Processing and Latency Classes]]
- [[Reference Use Cases]]

### Architecture and operation

- [[Architecture]]
- [[Configuration and Mission Profiles]]
- [[Inputs and Data Resolution]]
- [[Artifacts and Provenance]]
- [[Quality Control and Reporting]]
- [[CLI and REST API]]
- [[Deployment and Observability]]

### Project

- [[Development and Contributions]]
- [[Verification and Acceptance]]
- [[Glossary]]

---

## Repository

Source code, issues, releases, and development activity:

https://github.com/VPRamon/spod

Reusable scientific functionality:

https://github.com/Siderust/siderust