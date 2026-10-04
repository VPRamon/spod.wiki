# Product Vision

`spod` is an operational Precise Orbit Determination product built on top of the Siderust scientific ecosystem.

Its purpose is not to provide another collection of astrodynamics algorithms.

Its purpose is to turn scientific capabilities, mission configuration, external datasets, and operational policy into **repeatable, verifiable, deployable POD workflows**.

---

## The problem

Precise Orbit Determination is not only a numerical estimation problem.

An operational POD system also has to answer questions such as:

- Which observations and supporting products should be used?
- Are those inputs complete and valid for the requested arc?
- Which mission configuration and processing baseline apply?
- Which scientific models should be enabled?
- Did the estimator actually converge?
- Is the resulting orbit good enough for its intended use?
- Which exact inputs and software versions produced the result?
- Can the run be reproduced later?
- Can the same process operate reliably every day or across a fleet?
- Can another system submit work and retrieve products programmatically?

Scientific libraries provide the primitives required to answer parts of these questions.

`spod` should provide the **operational system around those primitives**.

---

## Product promise

> Given tracking data, supporting products, and a mission configuration, `spod` produces a controlled and auditable POD run with standard orbit products, diagnostics, operational quality status, and complete provenance.

A user should not need to manually assemble parsers, propagators, observation models, estimators, QC scripts, product writers, and filesystem conventions for every mission.

The supported workflow should already define how those components are composed.

---

## North Star

The initial North Star is:

> **Onboard GNSS observations → automated precise LEO orbit + QC + standard products + full provenance.**

Conceptually:

```text
onboard GNSS
     +
precise GNSS products
     +
antenna / EOP / mission data
     +
mission profile
     |
     v
   spod
     |
     +-- resolve inputs
     +-- validate coverage
     +-- construct the POD problem
     +-- execute Siderust science
     +-- estimate the orbit
     +-- evaluate quality
     +-- generate products
     +-- publish provenance
     |
     v
 precise orbit products
 residuals
 QC report
 run manifest
```

This workflow should behave consistently whether invoked through:

- the CLI;
- the REST API;
- a containerized deployment;
- a future scheduler or fleet-processing system.

The interface may change. The scientific and operational contract should not.

See [[Operational GNSS POD]].

---

## Why spod exists if Siderust already exists

Siderust and `spod` solve different classes of problem.

### Siderust is a scientific platform

A developer may use Siderust to:

- parse a RINEX or SP3 file;
- propagate an orbit;
- evaluate force models;
- construct an observation model;
- solve an estimation problem;
- compare two orbit solutions;
- serialize an orbit product.

These capabilities should remain reusable and independent of any particular operational application.

### spod is a product

A user of `spod` should be able to ask:

> Run the supported POD workflow for this spacecraft and tell me whether the resulting orbit is usable.

`spod` therefore owns concepts such as:

- workflows;
- jobs;
- mission profiles;
- processing baselines;
- dataset resolution;
- operational policy;
- artifacts;
- quality gates;
- provenance;
- status;
- retries;
- reporting;
- APIs;
- deployment.

The distinction is fundamental.

See [[Product Boundaries and Feature Parity]].

---

## Target users

The initial product is primarily aimed at organizations that require reliable POD capability but do not necessarily want to build and maintain a complete custom POD infrastructure stack.

Examples include:

- LEO and Earth-observation satellite operators;
- constellation operators;
- ground-segment integrators;
- flight-dynamics and POD teams;
- scientific missions;
- mission commissioning teams;
- independent orbit-validation providers.

Different users interact with different parts of the product, but they should all depend on the same underlying workflows and run model.

See [[Personas and Users]].

---

## Product differentiation

`spod` should not try to differentiate itself through the number of scientific algorithms it owns.

The desired differentiation is:

> **headless, API-first, reproducible, container-native operational POD.**

Important product characteristics include:

### Reproducibility

Every run should preserve enough information to explain and reproduce its result:

- effective configuration;
- mission-profile version;
- processing baseline;
- exact input datasets;
- hashes;
- relevant model choices;
- software versions;
- generated artifacts;
- quality result.

### Operational quality

A process exiting successfully does not automatically mean the resulting orbit is acceptable.

`spod` should distinguish between:

```text
execution status
scientific convergence
operational quality
```

For example:

```text
execution    SUCCEEDED
estimation   CONVERGED
quality      WARNING
```

with machine-readable reasons.

### Automation

Routine operation should not depend on handwritten shell scripts.

Capabilities such as:

- input resolution;
- waiting for products;
- reprocessing;
- retries;
- fleet execution;
- quality aggregation;

belong in the product.

### Integration

The service should expose stable machine-oriented interfaces and deterministic artifacts so it can become a component of a larger ground segment.

### Auditability

An operator should always be able to answer:

> Why did this run produce this result?

---

## Product surfaces

The same underlying product may eventually be packaged in several ways.

### spod Engine

A self-hosted POD engine exposed through:

- CLI;
- REST;
- containers;
- local or ground-segment infrastructure.

### spod Validate

An independent orbit-validation capability for customers that already have their own operational orbit solution.

Typical outputs may include:

- RTN/RAC differences;
- orbit RMS statistics;
- coverage analysis;
- SLR validation;
- QC reports;
- processing-baseline comparisons.

See [[Independent Orbit Validation]].

### Managed service

A future managed deployment could provide POD processing through an API without requiring customers to operate the infrastructure themselves.

This requires substantial additional concerns—security, tenancy, durable queues, storage, SLAs—and is not an immediate core repository goal.

---

## Product use cases

Core use cases currently envisioned are:

### Operational GNSS POD

Generate precise LEO orbit products from onboard GNSS observations.

See [[Operational GNSS POD]].

### Independent Orbit Validation

Evaluate an orbit product against independent references and configured quality requirements.

See [[Independent Orbit Validation]].

### Mission Commissioning

Assess tracking availability, timing, residuals, convergence, and orbit quality during commissioning or major system changes.

See [[Mission Commissioning]].

### Historical Reprocessing

Regenerate long periods of orbit products under a new controlled processing baseline.

See [[Historical Reprocessing]].

### Fleet and Constellation POD

Operate the same controlled POD workflow across multiple spacecraft.

See [[Fleet and Constellation POD]].

### Processing and Latency Classes

Support explicit policies for rapid, routine, and final processing.

See [[Processing and Latency Classes]].

---

## Core versus reference use cases

Not every scientifically interesting application should become a permanent `spod` feature.

A capability should become core when it represents a meaningful recurring operational product requirement.

Mission-specific experiments can instead exist as **reference use cases**.

For example, LISA is valuable for demonstrating:

- mission-specific configuration;
- tabulated ephemerides;
- inter-spacecraft measurements;
- extension of the common processing architecture.

But LISA-specific science should not become a permanent `spod` Cargo feature merely because the example exists.

Reusable scientific components belong upstream in Siderust.

See [[Reference Use Cases]].

---

## Product principles

### 1. Preserve capabilities, not historical code structure

Refactoring may remove modules, dependencies, or old Rust APIs without removing the underlying product capability.

### 2. Reusable science belongs upstream

If functionality is scientifically reusable outside `spod`, Siderust or another appropriate ecosystem crate should normally own it.

### 3. No silent downgrade

A migration is not complete merely because new code compiles.

If the replacement changes scientific semantics required by a supported workflow, the old capability must remain until parity exists or an explicit product decision retires it.

### 4. Quality is first-class output

A POD product should describe not only what orbit was generated but whether it satisfies the configured operational requirements.

### 5. Provenance is part of correctness

A result that cannot be traced to its inputs and configuration is incomplete.

### 6. Interfaces should share one application model

CLI, REST, batch processing, and future fleet orchestration should invoke the same underlying service workflows.

### 7. Unsupported behavior must be explicit

A configuration option must never be silently ignored.

Unsupported models, datasets, or combinations should produce clear errors or explicit degraded-mode status.

### 8. Use cases define product behavior

End-to-end use cases act as living specifications.

They define:

- users;
- inputs;
- workflows;
- outputs;
- failure behavior;
- quality requirements;
- verification evidence.

Implementation should satisfy those contracts rather than the contracts being rewritten to match whatever the implementation happens to do.

---

## What spod is not

`spod` is not intended to become:

- a second general astrodynamics library;
- a mirror of the Siderust API;
- a desktop mission-design environment;
- a generic orbital visualization tool;
- a repository for every mission-specific scientific experiment;
- a compatibility façade for historical module paths.

Those capabilities may exist elsewhere in the Siderust ecosystem without being part of the `spod` product.

---

## Product maturity

`spod` is currently an **engineering preview**.

The current repository demonstrates important foundations:

- a deterministic synthetic POD workflow;
- service-oriented orchestration;
- standard orbit/residual/QC artifacts;
- reproducible run manifests;
- CLI;
- experimental REST API;
- Docker deployment;
- automated CI and smoke validation.

The critical next step is demonstrating the same architecture with real tracking data.

The transition is:

```text
synthetic reference workflow
            |
            v
real onboard-GNSS workflow
            |
            v
validated operational POD
            |
            v
repeatable mission operations
            |
            v
fleet / reprocessing scale
```

See [[Roadmap]].

---

## Success criterion

The project should ultimately make this statement true:

> An operator can provide mission configuration and tracking data to `spod`, receive a precise orbit and an explicit quality result, reproduce exactly how that result was produced, and operate that workflow repeatedly without building their own POD infrastructure around the scientific engine.