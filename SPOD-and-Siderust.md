`spod` and [[Siderust](https://github.com/Siderust/siderust)](https://github.com/Siderust/siderust) are complementary parts of the same ecosystem.

Their roles are intentionally different:

> **Siderust provides reusable astrodynamics and orbit-determination science. `spod` turns those capabilities into operational POD workflows.**

This distinction allows both projects to evolve without duplicating responsibility.

---

## Siderust

Siderust is the scientific foundation.

It provides reusable building blocks that can be used by `spod`, by other applications, or directly by developers.

Typical responsibilities include:

- astrodynamics;
- orbit propagation;
- force models;
- observation models;
- orbit estimation;
- reference frames;
- time systems;
- physical quantities and units;
- standard space and geodesy formats;
- ephemerides;
- reusable quality-control calculations;
- orbit-product serialization.

These capabilities should remain useful independently of any particular operational POD system.

A developer may use Siderust to answer questions such as:

> How do I propagate this spacecraft state?

> How do I model this observation?

> How do I estimate these orbital parameters?

> How do I read this orbit product?

---

## spod

`spod` operates at a higher level.

It combines scientific capabilities with mission information, datasets, configuration, quality policy, and operational behavior.

A `spod` user should be able to ask questions such as:

> Run the appropriate POD workflow for this spacecraft.

> Tell me whether the resulting orbit is acceptable.

> Produce the required orbit products.

> Record everything needed to reproduce the result.

Typical `spod` responsibilities include:

- defining supported POD workflows;
- mission and processing configuration;
- preparing and validating run inputs;
- selecting and composing scientific capabilities;
- orchestrating processing;
- managing run lifecycle;
- generating products and reports;
- applying operational quality criteria;
- recording provenance;
- exposing workflows to users and external systems.

---

## The relationship

Conceptually:

```text
                    spod
       operational POD workflows
       configuration and policy
       quality and provenance
       products and interfaces
                    |
                    v
                 Siderust
       reusable scientific models
       propagation and estimation
       observations and formats
       frames, time and ephemerides
```

`spod` depends on Siderust for scientific capability.

Siderust does not depend on `spod` to define how that capability is used operationally.

---

## An example

Consider a workflow that determines the precise orbit of a LEO spacecraft from onboard GNSS observations.

Siderust may provide the scientific pieces required to:

- read the observations;
- read precise GNSS products;
- represent epochs and reference frames;
- evaluate force models;
- propagate the spacecraft state;
- model GNSS measurements;
- estimate orbital parameters;
- compute residual statistics;
- write standard orbit products.

`spod` provides the workflow around those pieces:

```text
mission configuration
        +
tracking observations
        +
supporting products
        |
        v
      spod
        |
        +-- prepare the run
        +-- validate required data
        +-- configure the POD problem
        +-- invoke Siderust
        +-- evaluate the solution
        +-- generate products
        +-- record provenance
        |
        v
operational orbit result
```

The scientific algorithms remain reusable.

The operational behavior remains product-specific.

---

## Why not put everything in spod?

Duplicating reusable scientific functionality inside `spod` would create several problems:

- scientific implementations would need to be maintained twice;
- behavior could diverge between projects;
- improvements in one implementation would not automatically benefit the other;
- it would become unclear which API is canonical;
- `spod` would gradually become another general-purpose astrodynamics library.

Instead, reusable science should have a single natural home.

`spod` can then focus on making that science useful operationally.

---

## Why not put everything in Siderust?

The opposite approach would also be problematic.

Operational concerns such as:

- job lifecycle;
- mission-specific configuration;
- processing policy;
- product publication;
- quality decisions;
- reprocessing;
- fleet operation;
- external service interfaces;

are not fundamental astrodynamics capabilities.

Embedding those decisions into Siderust would make the scientific library dependent on one particular application model.

Keeping them in `spod` allows Siderust to remain general while `spod` can evolve as a product.

---

## Product capabilities can use upstream science

A capability being implemented by Siderust does not mean that it stops being a `spod` capability.

For example:

> `spod` supports a workflow that consumes precise orbit products.

The parser for those products may live entirely in Siderust.

The resulting relationship is:

```text
spod product capability
        |
        v
spod workflow
        |
        v
Siderust format support
```

Users of `spod` interact with the workflow.

Developers of reusable scientific software interact with Siderust.

---

## Mission-specific functionality

Not every scientific use case should become part of either project's core API.

Highly specialized missions may be better represented as examples or reference use cases.

A mission-specific example can combine:

```text
Siderust science
        +
spod workflow concepts
        +
mission-specific configuration
```

without requiring permanent mission-specific functionality in the core product.

See [[Reference Use Cases]].

---

## Design principle

When deciding where a new capability belongs, the central question is:

> **Would this capability still be useful outside the spod application?**

If the answer is yes, it will generally belong in Siderust or another reusable ecosystem component.

If the capability instead describes how a POD service behaves operationally, it will generally belong in `spod`.

---

## In short

### Siderust

Provides the reusable scientific language of orbit determination.

### spod

Uses that language to deliver repeatable operational outcomes.

Together:

> **Siderust makes POD science reusable. `spod` makes POD workflows operational.**