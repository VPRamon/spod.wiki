Operational onboard-GNSS Precise Orbit Determination is the primary use case for `spod`.

The objective is to turn spacecraft GNSS observations and supporting mission data into a **precise orbit solution with an explicit quality assessment and reproducible processing record**.

This use case represents the central product workflow around which the rest of `spod` should be designed.

---

## User

Typical users include:

- satellite operators;
- flight-dynamics and POD teams;
- Earth-observation missions;
- ground-segment integrators;
- constellation operators.

The common requirement is to obtain precise spacecraft orbits repeatedly without assembling a custom POD pipeline for every mission.

---

## Problem

A spacecraft carrying a GNSS receiver can generate observations suitable for precise orbit determination.

Producing an operational orbit from those observations requires more than running an estimator.

The processing workflow must bring together:

- onboard GNSS observations;
- precise GNSS reference products;
- spacecraft and antenna information;
- Earth-orientation and reference-system data;
- mission-specific processing configuration;
- physical and measurement models;
- orbit estimation;
- quality assessment;
- product generation;
- provenance.

Without an operational layer, these elements tend to become a collection of scripts, manual procedures, and mission-specific integration code.

`spod` should provide that operational layer.

---

## Desired outcome

Given the observations and information required for a supported mission, the user should be able to request a POD run and receive:

```text
precise spacecraft orbit
+
quality assessment
+
diagnostic information
+
processing provenance
```

The user should be able to determine both:

> Did the processing complete successfully?

and:

> Is the resulting orbit suitable for its intended use?

These are separate questions.

---

## Conceptual workflow

```text
onboard GNSS observations
          +
supporting GNSS products
          +
spacecraft / antenna information
          +
mission processing definition
          |
          v
        spod
          |
          +-- prepare the processing run
          +-- validate the required information
          +-- assemble the POD problem
          +-- perform orbit determination
          +-- evaluate the solution
          +-- generate orbit products
          +-- record processing provenance
          |
          v
 precise spacecraft orbit
          +
 quality assessment
          +
 reproducible run record
```

The details of the scientific algorithms are provided by Siderust.

`spod` defines how those capabilities are composed into an operational workflow.

See [[spod and Siderust]].

---

## Inputs

The exact input set depends on the mission and processing strategy, but an operational GNSS POD workflow will typically require several categories of information.

### Spacecraft observations

GNSS measurements collected by the spacecraft receiver.

These are the primary measurements used to estimate the spacecraft trajectory.

---

### GNSS reference information

The workflow may require precise information describing the transmitting GNSS satellites, such as:

- precise orbits;
- clock information;
- other supporting navigation products.

The processing strategy determines which products are acceptable.

---

### Spacecraft information

The POD process may require mission-specific information such as:

- spacecraft identity;
- mass and geometry;
- center-of-mass information;
- GNSS antenna characteristics;
- attitude information;
- relevant physical properties.

This information forms part of the mission definition rather than the observation data itself.

---

### Environmental and reference data

Orbit determination may require supporting information describing the environment and reference systems used during processing.

Examples include:

- Earth-orientation information;
- gravity models;
- ephemerides;
- atmospheric information;
- solar or geomagnetic information.

Which data is required depends on the selected processing model.

---

### Processing definition

The workflow also needs a definition of how the orbit should be estimated.

This may describe concepts such as:

- processing interval;
- initial state;
- force-model selection;
- estimated parameters;
- observation handling;
- convergence policy;
- quality criteria.

The user should express the processing intent without needing to manually assemble the underlying scientific components.

---

## Processing responsibilities

For this use case, `spod` should coordinate the complete processing lifecycle.

### Prepare

Determine which information is required for the requested run.

### Validate

Ensure that inputs are internally consistent and suitable for the requested processing interval.

Missing, unsupported, or inconsistent information should be reported explicitly.

### Construct

Translate the mission and processing definition into the corresponding scientific POD problem.

### Execute

Use Siderust scientific capabilities to perform the required propagation, observation modelling, and estimation.

### Evaluate

Determine whether the resulting solution satisfies the applicable scientific and operational quality expectations.

### Publish

Produce the orbit solution and the information required to understand and reproduce it.

---

## Orbit result

The central output is a precise spacecraft trajectory over the requested processing interval.

The orbit should be available in formats suitable for operational use and exchange with other mission systems.

The precise serialization is less important than the product contract:

> The orbit is an explicit product of a reproducible processing run.

It should never be necessary to infer the authoritative result from temporary files or intermediate solver state.

---

## Quality assessment

A completed estimation is not necessarily a good orbit.

The workflow should therefore provide an explicit assessment of solution quality.

Relevant indicators may include:

- estimator convergence;
- observation availability;
- accepted and rejected observations;
- measurement residuals;
- solution continuity;
- uncertainty information;
- comparison with independent orbit information;
- independent tracking validation.

The appropriate indicators and thresholds depend on the mission and intended use.

`spod` should allow quality criteria to be defined operationally without embedding mission-specific thresholds into reusable scientific algorithms.

See [[Quality and Validation]].

---

## Processing provenance

Every orbit solution should remain traceable to the processing that generated it.

Relevant provenance may include:

- mission identity;
- processing definition;
- observation interval;
- input datasets;
- software and model information;
- processing decisions;
- generated products;
- quality result.

The goal is to make it possible to answer:

> Which exact processing produced this orbit?

and, when necessary:

> Can this processing be reproduced?

See [[Provenance]].

---

## Failure behavior

Operational processing must distinguish different types of failure.

Examples include:

### Input failure

Required observations or supporting information are unavailable or incomplete.

### Configuration failure

The requested processing definition is invalid or unsupported.

### Scientific failure

The estimation cannot produce a valid solution.

### Quality failure

A solution is produced, but it does not satisfy the operational quality criteria.

### Product failure

The scientific solution exists, but required output products cannot be produced or delivered.

These outcomes should not be collapsed into a single generic "failed" state.

In particular:

```text
processing completed
```

does not necessarily imply:

```text
orbit accepted
```

---

## Repeated operation

This use case is intended to be operational rather than a one-time scientific experiment.

The same conceptual workflow should therefore be suitable for:

- individual processing runs;
- routine daily processing;
- scheduled operations;
- automated ground-segment integration;
- historical reprocessing;
- multi-spacecraft processing.

Those higher-level workflows should reuse the same fundamental POD process rather than define independent scientific pipelines.

See:

- [[Historical Reprocessing]]
- [[Fleet and Constellation POD]]
- [[Processing Classes]]

---

## Relationship to other use cases

### Independent Orbit Validation

An orbit produced by this workflow may subsequently be evaluated against independent information.

See [[Independent Orbit Validation]].

### Mission Commissioning

During commissioning, the same POD workflow may be used together with additional diagnostics to determine whether the complete GNSS and orbit-processing chain is healthy.

See [[Mission Commissioning]].

### Historical Reprocessing

The same workflow may be applied repeatedly to historical data under a controlled processing definition.

See [[Historical Reprocessing]].

### Fleet and Constellation POD

Multiple spacecraft can execute the same conceptual workflow while retaining their own mission configuration and processing history.

See [[Fleet and Constellation POD]].

---

## Product objective

This use case is successful when `spod` makes the following interaction natural:

> **Provide the spacecraft observations and mission processing definition; receive a precise orbit, understand its quality, and know exactly how it was produced.**

That is the core operational outcome `spod` is intended to deliver.