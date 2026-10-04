<html><head></head><body><h1><span>SPOD</span></h1><h2><span>Operational Precise Orbit Determination</span></h2><p><strong><span>From tracking data to precise orbits, quality assessment, and reproducible results.</span></strong></p><p><code><span>spod</span></code><span> turns spacecraft tracking data, mission information, and supporting products into complete operational POD workflows, using </span><a href="https://github.com/Siderust/siderust"><span>Siderust</span></a><span> as its scientific foundation.</span></p><div><hr></div><h2><span>The idea</span></h2><p><span>A POD system is more than an estimator.</span></p><p><span>It must connect observations, mission knowledge, scientific models, quality assessment, products, and provenance into one coherent process.</span></p><pre><code><span>                      mission information
                              +
                      supporting products
                              +
                      tracking observations
                              |
                              v
                    ┌───────────────────┐
                    │                   │
                    │       spod        │
                    │                   │
                    │  operational POD  │
                    │                   │
                    └─────────┬─────────┘
                              |
            ┌─────────────────┼─────────────────┐
            |                 |                 |
            v                 v                 v
      precise orbit     quality result     provenance</span></code></pre><p><span>The goal is simple:</span></p><blockquote><p><strong><span>Provide the information needed for orbit determination and receive a precise orbit that can be understood, trusted, and reproduced.</span></strong></p></blockquote><div><hr></div><h2><span>spod + Siderust</span></h2><p><span>The two projects solve different parts of the same problem.</span></p>
Siderust | spod
-- | --
Astrodynamics | POD workflows
Propagation | Mission configuration
Force models | Processing orchestration
Observation models | Operational quality policy
Orbit estimation | Products and artifacts
Frames and time | Provenance
Standard formats | External interfaces
Scientific building blocks | Operational outcomes

<div><hr></div><h2><span>Explore the wiki</span></h2><h3><span>Product</span></h3><ul><li><p><span>[<span>[spod and Siderust]</span>]</span></p></li><li><p><span>[<span>[Users and Roles]</span>]</span></p></li></ul><h3><span>Core use cases</span></h3><ul><li><p><span>[<span>[Operational GNSS POD]</span>]</span></p></li><li><p><span>[<span>[Independent Orbit Validation]</span>]</span></p></li><li><p><span>[<span>[Mission Commissioning]</span>]</span></p></li><li><p><span>[<span>[Historical Reprocessing]</span>]</span></p></li><li><p><span>[<span>[Fleet and Constellation POD]</span>]</span></p></li><li><p><span>[<span>[Processing Classes]</span>]</span></p></li></ul><h3><span>Extensions</span></h3><ul><li><p><span>[<span>[Reference Use Cases]</span>]</span></p></li></ul><div><hr></div><h2><span>Project</span></h2><p><strong><span>Product goal</span></strong></p><blockquote><p><span>Make precise orbit determination operational, reproducible, and understandable.</span></p></blockquote><ul><li><p><a href="https://github.com/VPRamon/spod"><span>Source code</span></a></p></li><li><p><a href="https://github.com/Siderust/siderust"><span>Siderust</span></a></p></li></ul></body></html># spod

## Operational Precise Orbit Determination

**From tracking data to precise orbits, quality assessment, and reproducible results.**

`spod` turns spacecraft tracking data, mission information, and supporting products into complete operational POD workflows, using [[Siderust](https://github.com/Siderust/siderust)](https://github.com/Siderust/siderust) as its scientific foundation.

---

## The idea

A POD system is more than an estimator.

It must connect observations, mission knowledge, scientific models, quality assessment, products, and provenance into one coherent process.

```text
                      mission information
                              +
                      supporting products
                              +
                      tracking observations
                              |
                              v
                    ┌───────────────────┐
                    │                   │
                    │       spod        │
                    │                   │
                    │  operational POD  │
                    │                   │
                    └─────────┬─────────┘
                              |
            ┌─────────────────┼─────────────────┐
            |                 |                 |
            v                 v                 v
      precise orbit     quality result     provenance
```

The goal is simple:

> **Provide the information needed for orbit determination and receive a precise orbit that can be understood, trusted, and reproduced.**

---

## spod + Siderust

The two projects solve different parts of the same problem.

| Siderust | spod |
|---|---|
| Astrodynamics | POD workflows |
| Propagation | Mission configuration |
| Force models | Processing orchestration |
| Observation models | Operational quality policy |
| Orbit estimation | Products and artifacts |
| Frames and time | Provenance |
| Standard formats | External interfaces |
| Scientific building blocks | Operational outcomes |

In short:

> **Siderust provides the science. `spod` turns that science into an operational POD product.**

See [[spod and Siderust]].

---

## The core workflow

The primary `spod` use case is precise orbit determination from onboard GNSS observations.

```text
 onboard GNSS
 observations
      |
      |        precise GNSS products
      |               |
      |        mission information
      |               |
      └───────┬───────┘
              |
              v
         ┌─────────┐
         │  spod   │
         └────┬────┘
              |
      ┌───────┼────────┐
      |       |        |
      v       v        v
    orbit   quality  provenance
```

The user should not have to manually assemble every parser, model, estimator, quality check, and output convention around the scientific engine.

See [[Operational GNSS POD]].

---

## Use cases

`spod` is defined by the operational problems it is intended to solve.

| Use case | Goal |
|---|---|
| [[Operational GNSS POD]] | Turn onboard GNSS observations into precise spacecraft orbits with explicit quality and provenance. |
| [[Independent Orbit Validation]] | Evaluate an existing orbit against independent references and produce reproducible evidence of its quality. |
| [[Mission Commissioning]] | Determine whether tracking, receiver behaviour, processing, and orbit quality are ready for operations. |
| [[Historical Reprocessing]] | Regenerate historical orbit products consistently under a controlled processing definition. |
| [[Fleet and Constellation POD]] | Apply the same POD principles across many spacecraft without losing per-spacecraft traceability. |
| [[Processing Classes]] | Make trade-offs between timeliness, data availability, and product quality explicit. |
| [[Reference Use Cases]] | Explore specialized missions and extension patterns without turning every experiment into core product functionality. |

---

## Who is it for?

`spod` is designed around operational roles rather than around library users.

| Role | Primary concern |
|---|---|
| Satellite operator | Is there a usable orbit available? |
| Flight dynamics / POD engineer | Why does this solution have this quality? |
| Ground-segment integrator | Can POD be integrated as a predictable processing service? |
| Mission commissioning team | Is the tracking and POD chain behaving correctly? |
| Constellation operator | Can the same workflow scale across many spacecraft? |
| Independent validator | How good is this orbit, and what evidence supports that conclusion? |

See [[Users and Roles]].

---

## What makes spod different?

`spod` is not intended to be another general-purpose astrodynamics toolkit.

Its focus is the layer around the science:

```text
                    scientific capability
                           Siderust
                              |
                              v
                     ┌────────────────┐
                     │                │
                     │      spod      │
                     │                │
                     └───────┬────────┘
                             |
          ┌──────────────────┼──────────────────┐
          |                  |                  |
          v                  v                  v
      repeatable          explicit          operational
      workflows           quality           integration
```

Three ideas are central.

### Workflow over toolkit

Users should work with meaningful POD workflows and outcomes, rather than manually composing every scientific primitive.

### Quality is part of the result

A successfully computed orbit is not automatically an acceptable orbit.

`spod` should make that distinction visible.

```text
processing       SUCCEEDED
estimation       CONVERGED
orbit quality    PASS / WARNING / FAIL
```

### Reproducibility is part of correctness

An orbit product should remain connected to the observations, mission information, processing definition, and scientific choices that produced it.

---

## Core product boundaries

`spod` should remain focused.

| Not the goal | Instead |
|---|---|
| Another astrodynamics library | Reuse Siderust |
| A mirror of every Siderust API | Expose meaningful workflows |
| A home for every mission experiment | Use reference use cases |
| A collection of bespoke POD scripts | Build reusable operational processes |
| A black box that only emits an orbit | Emit quality and provenance with the result |

---

## Explore the wiki

### Product

- [[spod and Siderust]]
- [[Users and Roles]]

### Core use cases

- [[Operational GNSS POD]]
- [[Independent Orbit Validation]]
- [[Mission Commissioning]]
- [[Historical Reprocessing]]
- [[Fleet and Constellation POD]]
- [[Processing Classes]]

### Extensions

- [[Reference Use Cases]]

---

## Project

**Product goal**

> Make precise orbit determination operational, reproducible, and understandable.

- [[Source code](https://github.com/VPRamon/spod)](https://github.com/VPRamon/spod)
- [[Siderust](https://github.com/Siderust/siderust)](https://github.com/Siderust/siderust)