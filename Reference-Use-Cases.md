Reference Use Cases document specialized or exploratory applications of `spod` that are valuable for demonstrating the platform but are not necessarily part of the core product.

Their purpose is to show how the same principles used for operational POD can be extended to unusual missions, measurement types, or processing scenarios.

A reference use case is not automatically a permanent product feature.

---

## Why reference use cases exist

Some missions are scientifically interesting but too specialized to define the core product.

Examples may involve:

- unusual orbit regimes;
- mission-specific observation types;
- experimental estimation strategies;
- non-standard spacecraft configurations;
- inter-spacecraft measurements;
- specialized scientific campaigns.

Supporting these cases can still be valuable.

They can demonstrate:

- the flexibility of Siderust;
- how `spod` workflows can be adapted;
- whether a missing abstraction is genuinely reusable;
- how mission-specific logic can remain isolated from the core product.

---

## Core product vs reference use case

The distinction is based on product relevance, not scientific complexity.

A capability belongs in the core product when it supports a recurring operational need shared by meaningful classes of users.

A reference use case is more appropriate when the requirement is primarily specific to one mission or experiment.

Conceptually:

```text id="ru1"
common operational need
        |
        v
core spod use case
```

while:

```text id="ru2"
specialized mission need
        |
        v
reference use case
```

A reference use case may later become core if broader product demand emerges.

---

## What a reference use case should demonstrate

A useful reference use case should explain:

- the mission or scenario;
- the problem being solved;
- which reusable scientific capabilities it needs;
- which parts are mission-specific;
- how those pieces fit into a `spod`-style workflow;
- what result the user expects.

It should focus on the architecture of the use case rather than reproducing every scientific implementation detail.

---

## Separation of concerns

Reference use cases should preserve the same relationship between `spod` and Siderust as core workflows.

Conceptually:

```text id="ru3"
mission-specific scenario
         |
         v
mission adaptation
         |
         v
spod workflow concepts
         |
         v
Siderust scientific capabilities
```

Reusable scientific functionality should remain reusable.

Mission-specific assumptions should remain isolated.

This prevents examples from gradually turning into permanent special cases inside the core product.

---

# LISA

The Laser Interferometer Space Antenna (LISA) is a good example of a reference use case.

LISA differs significantly from the primary Earth-orbiting GNSS POD scenario.

Its architecture involves multiple spacecraft in heliocentric formation and measurements between spacecraft.

This makes it useful for demonstrating that the underlying scientific and workflow concepts can extend beyond conventional LEO POD.

---

## Scenario

A simplified LISA-related orbit-determination scenario may involve:

- several spacecraft;
- tabulated reference trajectories;
- heliocentric dynamics;
- inter-spacecraft range-like observations;
- estimation of spacecraft states or related parameters.

Conceptually:

```text id="ru4"
spacecraft A
     \
      \ measurement
       \
        spacecraft B
       /
      / measurement
     /
spacecraft C
```

This is substantially different from:

```text id="ru5"
GNSS satellites
      |
      v
LEO spacecraft
```

but many of the underlying ideas remain reusable.

---

## Reusable scientific components

A LISA workflow may use general scientific capabilities such as:

- ephemerides;
- interpolation of tabulated trajectories;
- time systems;
- reference frames;
- observation modelling;
- light-time calculations;
- parameter estimation;
- residual analysis.

These capabilities are not specific to LISA and therefore belong naturally in Siderust.

---

## Mission-specific components

Other concepts may be specific to the mission, such as:

- spacecraft identifiers;
- formation topology;
- mission-specific input adaptation;
- particular observation selection;
- experiment-specific configuration.

These should not automatically become generic `spod` functionality.

They can remain part of the reference example.

---

## Conceptual LISA workflow

```text id="ru6"
LISA mission data
       +
mission-specific configuration
       |
       v
reference workflow
       |
       +-- prepare spacecraft trajectories
       +-- construct inter-spacecraft observations
       +-- configure estimation
       +-- execute reusable science
       +-- evaluate residuals / solution
       |
       v
demonstrated POD / estimation result
```

The purpose is to show how reusable components can support a mission outside the primary operational product focus.

---

## Why LISA is not a core spod feature

LISA is a highly specialized mission architecture.

Making it a permanent core product feature would risk introducing mission-specific assumptions into a product intended to remain broadly useful.

Instead, LISA is better used to demonstrate:

> `spod` can support specialized workflows without making every specialized workflow part of its core API or product model.

This keeps the product focused while preserving extensibility.

---

# Other possible reference use cases

Future reference use cases may explore scenarios such as:

- non-GNSS tracking architectures;
- unusual orbit regimes;
- inter-satellite ranging;
- specialized scientific missions;
- alternative observation combinations;
- experimental estimation strategies.

They should only be documented when they help explain or validate a meaningful extension pattern.

The wiki should not become a catalog of every possible experiment.

---

## When a reference use case should become core

A reference use case may justify promotion into the core product if:

- multiple users or missions require it;
- the operational workflow is broadly reusable;
- the required abstractions are stable;
- supporting it materially improves the product;
- the behavior can be maintained without introducing excessive mission-specific complexity.

The transition should be driven by product need rather than by the existence of an implementation.

---

## Product objective

Reference use cases are successful when they demonstrate:

> **Specialized missions can reuse the same scientific and workflow foundations without forcing mission-specific complexity into the core `spod` product.**