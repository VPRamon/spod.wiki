Fleet and Constellation POD is the use case in which `spod` applies consistent orbit-determination workflows across multiple spacecraft.

The objective is to preserve the scientific and operational integrity of each individual spacecraft run while making the overall process manageable at fleet scale.

This use case answers the question:

> **How can the same controlled POD process be operated reliably across many spacecraft without losing per-spacecraft traceability?**

---

## User

Typical users include:

- constellation operators;
- Earth-observation fleets;
- multi-spacecraft missions;
- flight-dynamics and POD teams;
- ground-segment integrators;
- operations teams managing repeated processing across many vehicles.

These users need consistency across the fleet without turning every spacecraft into a separate bespoke processing system.

---

## Problem

A POD workflow that works for one spacecraft does not automatically scale operationally to dozens or hundreds.

At fleet scale, new concerns appear:

- configuration consistency;
- per-spacecraft differences;
- scheduling;
- failure isolation;
- retries;
- processing throughput;
- quality visibility;
- baseline rollout;
- provenance;
- aggregate monitoring.

A simple loop over spacecraft IDs is not sufficient once the workflow becomes operational.

The system needs to treat fleet processing as a coordinated collection of independent POD runs.

---

## Desired outcome

Given a fleet definition and a processing request, the user should receive:

```text id="fc1"
fleet request
     |
     v
   spod
     |
     +-- expand into spacecraft runs
     +-- apply correct mission configuration
     +-- execute independently
     +-- isolate failures
     +-- track quality
     +-- aggregate status
     |
     v
per-spacecraft orbit products
+
per-spacecraft provenance
+
fleet-level processing view
```

The fleet-level workflow should never hide the identity or quality of individual spacecraft results.

---

## Conceptual workflow

```text id="fc2"
fleet / constellation
        +
processing definition
        +
time interval
        |
        v
      spod
        |
        +-- spacecraft A -> POD run
        +-- spacecraft B -> POD run
        +-- spacecraft C -> POD run
        +-- spacecraft D -> POD run
        +-- ...
        |
        v
individual products
+
individual quality results
+
aggregate fleet status
```

Each spacecraft run should use the same fundamental POD concepts as a single-spacecraft workflow.

See [[Operational GNSS POD]].

---

## Fleet definition

A fleet may describe concepts such as:

- spacecraft membership;
- mission family;
- spacecraft-specific configuration;
- processing profile;
- operational grouping;
- activation state.

The fleet definition should make it possible to distinguish what is common across spacecraft from what is specific to each one.

Conceptually:

```text id="fc3"
constellation defaults
        |
        +-- spacecraft A overrides
        +-- spacecraft B overrides
        +-- spacecraft C overrides
```

This helps avoid duplicating entire configurations while still allowing legitimate spacecraft differences.

---

## Independent spacecraft identity

Every spacecraft must remain independently identifiable.

For each run, it should be possible to determine:

- which spacecraft was processed;
- which mission configuration applied;
- which data were used;
- which processing definition applied;
- which products were generated;
- what quality result was obtained.

Fleet aggregation should never replace per-spacecraft provenance.

---

## Failure isolation

One spacecraft failure should not automatically invalidate successful processing for the rest of the fleet.

For example:

```text id="fc4"
spacecraft A   PASS
spacecraft B   PASS
spacecraft C   FAILED
spacecraft D   WARNING
spacecraft E   PASS
```

The user should be able to:

- understand which spacecraft failed;
- preserve successful results;
- retry only affected runs;
- distinguish data problems from processing problems.

This is particularly important for large fleets where occasional isolated failures are expected.

---

## Configuration consistency

Fleet processing should make it possible to apply consistent processing intent across many spacecraft.

Examples include:

- common force-model strategy;
- common estimation policy;
- common product definitions;
- common quality rules;
- common processing baseline.

At the same time, legitimate spacecraft-specific differences must remain explicit.

Examples may include:

- mass;
- geometry;
- antenna metadata;
- operational state;
- spacecraft-specific calibration.

The product should therefore support consistency without pretending every spacecraft is identical.

---

## Processing baseline rollout

Constellations often need to introduce processing changes gradually and safely.

A new processing baseline may need to be:

- tested on a subset of spacecraft;
- compared against the existing baseline;
- evaluated for quality;
- rolled out across the fleet.

Conceptually:

```text id="fc5"
new baseline
     |
     v
subset of fleet
     |
     v
validation
     |
     v
broader rollout
```

This allows processing changes to be treated as controlled operational changes rather than all-at-once modifications.

See [[Processing Baseline]].

---

## Fleet-level quality

The user needs more than a list of completed jobs.

Fleet processing should make it possible to identify patterns across spacecraft.

Examples include:

- spacecraft with repeated quality warnings;
- unusual residual behaviour;
- degraded tracking availability;
- orbit-quality outliers;
- processing failures concentrated in one spacecraft type;
- systematic changes after a baseline update.

Conceptually:

```text id="fc6"
individual quality results
          |
          v
fleet-level view
          |
          +-- healthy majority
          +-- warnings
          +-- outliers
          +-- failures
```

The aggregate view should help direct attention without hiding the underlying individual evidence.

---

## Retries

Failed processing should be retryable without reprocessing the entire fleet.

For example:

```text id="fc7"
initial cycle

A  DONE
B  DONE
C  FAILED
D  DONE

retry

C  DONE
```

Retries should preserve the relationship between:

- original request;
- failed attempt;
- subsequent attempt;
- final accepted result.

This keeps operational history understandable.

---

## Scale

Fleet processing may involve different kinds of scale.

### Spacecraft scale

More spacecraft processed during the same operational period.

### Time scale

Many historical intervals processed for every spacecraft.

### Processing scale

Several processing definitions or baselines evaluated across the fleet.

These dimensions may combine.

For example:

```text id="fc8"
100 spacecraft
x
365 daily arcs
=
36,500 POD runs
```

At that scale, deterministic orchestration, provenance, retries, and aggregate quality become essential product concerns.

---

## Fleet and historical reprocessing

Fleet processing and historical reprocessing naturally combine.

Conceptually:

```text id="fc9"
             time
              ->
spacecraft A  x x x x x x
spacecraft B  x x x x x x
spacecraft C  x x x x x x
spacecraft D  x x x x x x
```

Each cell represents an independent POD run.

A large reprocessing campaign may therefore need to coordinate across both:

- spacecraft;
- time.

See [[Historical Reprocessing]].

---

## Processing priorities

Not every spacecraft or product request necessarily has the same operational urgency.

For example:

- routine fleet processing;
- a spacecraft under anomaly investigation;
- rapid processing after an event;
- delayed final reprocessing.

Fleet orchestration should be able to coexist with different processing objectives.

See [[Processing Classes]].

---

## Observability

At fleet scale, operators need to understand both global and individual state.

A useful conceptual view might include:

```text id="fc10"
fleet
  |
  +-- processing health
  +-- completion
  +-- quality distribution
  +-- warnings
  +-- failures
       |
       v
individual spacecraft
       |
       +-- run history
       +-- diagnostics
       +-- products
       +-- provenance
```

The fleet-level view helps identify where attention is needed.

The spacecraft-level view explains why.

---

## Product boundaries

Fleet orchestration is an operational concern.

The scientific computation for an individual spacecraft should remain fundamentally the same as in a single-spacecraft POD workflow.

Conceptually:

```text id="fc11"
fleet orchestration
       |
       +--> POD run A
       +--> POD run B
       +--> POD run C
                  |
                  v
             Siderust science
```

No special "constellation science engine" is required merely because multiple spacecraft are being processed.

---

## Relationship to other use cases

### Operational GNSS POD

Each spacecraft executes the same underlying operational POD workflow.

See [[Operational GNSS POD]].

### Historical Reprocessing

A constellation may need to regenerate large historical periods across the entire fleet.

See [[Historical Reprocessing]].

### Independent Orbit Validation

Fleet-level processing changes may be validated by comparing results across baselines or against independent references.

See [[Independent Orbit Validation]].

### Processing Classes

Different spacecraft or processing requests may operate under different timeliness or product-quality objectives.

See [[Processing Classes]].

---

## Product objective

This use case is successful when `spod` makes the following interaction natural:

> **Request POD processing for a fleet, preserve each spacecraft as an independent reproducible run, isolate failures, and understand the overall processing and quality state of the constellation.**