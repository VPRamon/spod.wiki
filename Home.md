# SPOD

**Operational Precise Orbit Determination workflows built on Siderust.**

`spod` is a product for turning spacecraft tracking data, mission information, and supporting datasets into **precise orbit solutions with quality assessment and reproducible provenance**.

It builds on the scientific capabilities provided by [[Siderust](https://github.com/Siderust/siderust)](https://github.com/Siderust/siderust) and focuses on making Precise Orbit Determination usable as an operational workflow rather than as a collection of individual algorithms.

---

## What is spod?

Precise Orbit Determination involves much more than solving an estimation problem.

An operational POD process must bring together:

- spacecraft tracking observations;
- precise reference products and auxiliary data;
- mission-specific configuration;
- physical and measurement models;
- orbit estimation;
- quality assessment;
- orbit-product generation;
- provenance and reproducibility.

`spod` provides the layer that connects these elements into complete, repeatable workflows.

Conceptually:

```text
tracking data
     +
mission information
     +
supporting products
        |
        v
      spod
        |
        +-- prepare and validate the run
        +-- orchestrate POD processing
        +-- evaluate the solution
        +-- generate products
        +-- record provenance
        |
        v
precise orbit
quality assessment
products
reproducible run record
```

The goal is for users to work with **POD workflows and outcomes**, rather than having to assemble every scientific component themselves.

---

## spod and Siderust

`spod` and Siderust have complementary roles.

### Siderust

Siderust provides reusable scientific and numerical capabilities such as:

- astrodynamics;
- propagation;
- force models;
- observation models;
- orbit estimation;
- reference frames and time systems;
- standard space and geodesy formats;
- reusable quality-control calculations.

### spod

`spod` turns those capabilities into operational POD workflows.

Its concerns include:

- mission and run configuration;
- workflow orchestration;
- data preparation;
- quality policy;
- products and artifacts;
- provenance;
- repeatable execution;
- user and system interfaces.

In short:

> **Siderust provides the science. `spod` turns that science into an operational POD product.**

See [[spod and Siderust]].

---

## Who is spod for?

`spod` is intended for users and organizations that need repeatable, auditable orbit-determination workflows, including:

- satellite operators;
- Earth-observation missions;
- constellation operators;
- flight-dynamics and POD teams;
- ground-segment integrators;
- scientific missions;
- mission commissioning teams;
- independent orbit-validation activities.

See [[Users and Personas]].

---

## Core use cases

The product is defined primarily through its use cases.

### [[Operational GNSS POD]]

Use onboard GNSS observations and supporting precise products to generate a precise spacecraft orbit with quality assessment and provenance.

### [[Independent Orbit Validation]]

Evaluate an existing orbit solution against independent references and produce a reproducible assessment of its quality.

### [[Mission Commissioning]]

Use tracking and orbit-processing results to assess whether a newly commissioned spacecraft and its POD chain are behaving as expected.

### [[Historical Reprocessing]]

Reprocess historical mission data using a controlled processing definition while preserving reproducibility across long data spans.

### [[Fleet and Constellation POD]]

Apply consistent POD processing across multiple spacecraft while preserving the identity, configuration, products, and quality of each individual run.

### [[Processing Classes]]

Support different operational processing objectives, such as rapid and final orbit generation, while making their data and quality policies explicit.

---

## Reference use cases

Some missions or scientific scenarios are valuable demonstrations of how the platform can be extended without becoming part of the core product.

These are documented separately as reference use cases.

See [[Reference Use Cases]].

---

## Product principles

### Workflow over toolkit

`spod` should expose meaningful operational workflows rather than duplicate a general-purpose astrodynamics API.

### Reusable science belongs in Siderust

Scientific functionality that is useful independently of `spod` should be implemented in the appropriate reusable Siderust component.

### Quality is part of the result

Producing an orbit is not enough.

A POD workflow should also make it possible to understand whether that orbit is suitable for its intended purpose.

### Reproducibility matters

A result should be traceable to the data, configuration, models, and processing decisions that produced it.

### Unsupported behavior should be explicit

The product should not silently ignore unsupported inputs, configuration, or processing options.

### Mission-specific functionality should stay isolated

A specialized mission can be supported as a use case or extension without permanently enlarging the core product surface.

---

## About this wiki

This wiki describes the **intended product and its use cases**.

It is deliberately not a record of:

- current implementation status;
- open engineering work;
- repository internals;
- individual modules or dependencies;
- temporary architectural migrations.

Those belong in the repository, issues, pull requests, and technical documentation.

The wiki should remain useful even as the implementation evolves.

---

## Wiki

### Product

- [[What is spod]]
- [[spod and Siderust]]
- [[Users and Personas]]
- [[Product Principles]]

### Use cases

- [[Operational GNSS POD]]
- [[Independent Orbit Validation]]
- [[Mission Commissioning]]
- [[Historical Reprocessing]]
- [[Fleet and Constellation POD]]
- [[Processing Classes]]
- [[Reference Use Cases]]

### Concepts

- [[Mission]]
- [[POD Run]]
- [[Processing Baseline]]
- [[Orbit Products]]
- [[Quality and Validation]]
- [[Provenance]]

---

## Project

Source code and development:

https://github.com/VPRamon/spod

Scientific foundation:

https://github.com/Siderust/siderust