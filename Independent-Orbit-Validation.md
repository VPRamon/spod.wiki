Independent Orbit Validation is the use case in which `spod` evaluates an existing orbit solution against independent reference information.

The objective is not necessarily to replace the customer's primary POD system.

Instead, `spod` provides an independent and reproducible way to answer:

> **How good is this orbit, and what evidence supports that conclusion?**

This makes orbit validation a distinct product use case in its own right.

---

## User

Typical users include:

- satellite operators;
- flight-dynamics and POD teams;
- mission acceptance teams;
- ground-segment integrators;
- external validation providers;
- engineering teams evaluating processing changes.

This use case is especially valuable when the organization already has an operational orbit solution but wants an independent assessment.

---

## Problem

An orbit solution can be generated successfully and still be wrong, degraded, discontinuous, or unsuitable for a particular operational purpose.

Validation is therefore more than checking whether a file exists or whether a solver converged.

A meaningful assessment may require comparison against:

- an independent orbit solution;
- a higher-quality reference product;
- independent tracking data;
- previous processing baselines;
- expected continuity and coverage;
- mission-specific quality criteria.

Without a controlled validation workflow, these comparisons often become ad hoc analysis scripts that are difficult to reproduce or compare over time.

`spod` should provide a consistent validation process.

---

## Desired outcome

Given a candidate orbit and suitable independent information, the user should receive:

```text
validation result
+
quality metrics
+
diagnostic evidence
+
comparison products
+
reproducible provenance
```

The result should make it possible to answer:

- Is the candidate orbit within the expected quality range?
- Where and when does it differ from the reference?
- Are the differences systematic?
- Is coverage sufficient?
- Has orbit quality changed relative to previous processing?
- What evidence was used to reach the conclusion?

---

## Conceptual workflow

```text
candidate orbit
      +
independent reference
      +
validation definition
      |
      v
    spod
      |
      +-- validate the inputs
      +-- align comparable intervals
      +-- compare the trajectories
      +-- derive quality metrics
      +-- apply validation criteria
      +-- produce diagnostics
      +-- record provenance
      |
      v
validation result
+
comparison evidence
+
quality assessment
```

The reusable scientific calculations belong in Siderust.

`spod` defines how they are assembled into a repeatable validation workflow.

---

## Validation inputs

The exact input set depends on the validation strategy.

### Candidate orbit

The orbit solution being evaluated.

This may come from:

- `spod`;
- another POD system;
- an onboard navigation solution;
- a third-party provider;
- a previous processing baseline.

The validation workflow should not assume that the candidate was produced by `spod`.

---

### Reference orbit

An independent orbit solution may be used as a reference.

Depending on the context, this could represent:

- a more precise solution;
- an independently generated product;
- an operational reference;
- a trusted external provider;
- a later or more complete processing solution.

The validity of the comparison depends on understanding what the reference represents.

---

### Independent tracking

Where available, orbit quality may also be evaluated using measurements that were not used to generate the candidate solution.

Examples may include:

- Satellite Laser Ranging;
- independent GNSS observations;
- other tracking techniques.

Independent tracking is particularly valuable because it can assess an orbit without relying exclusively on another estimated trajectory.

---

### Validation definition

The user may need to specify:

- comparison interval;
- reference frame;
- expected coverage;
- relevant metrics;
- quality thresholds;
- acceptable gaps;
- independent data sources.

These criteria define what "acceptable" means for the intended use.

---

## Orbit comparison

A common validation technique is to compare two trajectories over their common interval.

The comparison should make differences understandable in physically meaningful directions.

For an Earth-orbiting spacecraft, this commonly includes the local orbital frame:

```text
Radial
Along-track
Cross-track
```

or equivalent RTN/RAC terminology.

This helps distinguish different classes of orbit error.

For example:

- radial error may indicate one type of modelling or estimation problem;
- along-track error may reveal timing, drag, or propagation effects;
- cross-track error may indicate plane or attitude-related behaviour.

The workflow may also evaluate the full three-dimensional position difference.

---

## Quality metrics

Useful orbit-comparison indicators may include:

- RMS position difference;
- radial RMS;
- along-track RMS;
- cross-track RMS;
- maximum differences;
- percentiles;
- bias;
- temporal trends;
- common coverage;
- gaps;
- discontinuities.

The appropriate metrics depend on the validation objective.

A result might conceptually look like:

```text
overall                PASS
3D RMS                 0.03 m
radial RMS             0.01 m
along-track RMS        0.02 m
cross-track RMS        0.02 m
coverage               PASS
independent tracking   PASS
```

The values and thresholds above are illustrative, not universal product defaults.

---

## Time-series evidence

Aggregate statistics are useful, but they can hide important behaviour.

Validation should also make it possible to understand how the differences evolve with time.

For example:

```text
difference
   ^
   |       /\                 /\
   |______/  \_______________/  \____
   |
   +---------------------------------> time
```

A similar overall RMS may correspond to very different operational situations:

- stable random differences;
- a constant bias;
- a growing drift;
- isolated discontinuities;
- periodic behaviour;
- short intervals of severe degradation.

The validation result should retain enough evidence to distinguish these cases.

---

## Coverage

Orbit quality cannot be assessed meaningfully without adequate overlap.

The workflow should therefore treat coverage as part of the validation result.

Relevant considerations include:

- common start and end time;
- gaps in either solution;
- interpolation requirements;
- sampling differences;
- excluded intervals;
- duration of valid comparison.

A low numerical difference over a small or unrepresentative interval should not automatically imply a successful validation.

---

## Independent tracking validation

When independent tracking is available, it can provide evidence that is complementary to orbit-to-orbit comparison.

Conceptually:

```text
candidate orbit
      |
      v
predicted observation
      |
      v
compare with
independent measurement
      |
      v
measurement residual
```

The resulting residuals can help answer whether the candidate orbit is consistent with measurements not used during its generation.

This can strengthen confidence in the validation result.

---

## Quality decision

The output should distinguish raw metrics from the operational interpretation of those metrics.

For example:

```text
metrics
   |
   v
validation criteria
   |
   v
PASS / WARNING / FAIL
```

This distinction allows the same comparison calculations to support different missions or operational contexts.

A mission may accept an orbit that would be insufficient for a more demanding application.

The scientific metric and the product decision should therefore remain conceptually separate.

---

## Failure behavior

Validation can fail or become inconclusive for several reasons.

### Invalid inputs

The candidate or reference orbit cannot be interpreted correctly.

### Insufficient overlap

There is not enough common coverage to perform a meaningful comparison.

### Incompatible representations

Frames, epochs, time systems, or other assumptions cannot be reconciled reliably.

### Missing independent data

A requested validation method cannot be performed because the required reference information is unavailable.

### Quality failure

The comparison completes successfully, but the candidate does not satisfy the configured validation criteria.

These outcomes should remain distinct.

In particular:

> **Validation execution succeeded** does not imply **orbit validation passed**.

---

## Reproducibility

A validation result should remain traceable to:

- the candidate orbit;
- the reference orbit;
- independent measurements used;
- comparison interval;
- validation criteria;
- transformations or alignment applied;
- generated metrics;
- final quality decision.

This makes validation suitable for:

- mission acceptance;
- supplier assessment;
- audit;
- anomaly investigation;
- processing regression analysis.

---

## Processing change validation

One important application is evaluating whether a change to the POD system affected orbit quality.

Conceptually:

```text
baseline processing
        |
        v
   orbit A

new processing
        |
        v
   orbit B

orbit A + orbit B + independent evidence
        |
        v
      spod
        |
        v
quality comparison
```

This may be used when changing:

- models;
- calibration;
- software;
- processing configuration;
- supporting datasets;
- estimation strategy.

The objective is to determine whether the new processing is equivalent, better, or degraded.

---

## Commercial role

Independent validation is useful even for organizations that do not use `spod` as their primary POD engine.

This makes it a natural standalone use case:

```text
existing POD system
        |
        v
candidate orbit
        |
        v
      spod
        |
        v
independent validation
```

A customer can therefore obtain value from `spod` without replacing an established orbit-determination system.

---

## Relationship to other use cases

### Operational GNSS POD

An orbit generated by `spod` can be passed directly into the same validation workflow.

See [[Operational GNSS POD]].

### Mission Commissioning

Independent orbit and tracking comparisons are important tools during commissioning.

See [[Mission Commissioning]].

### Historical Reprocessing

Two processing baselines may be compared as part of a reprocessing campaign.

See [[Historical Reprocessing]].

---

## Product objective

This use case is successful when `spod` makes the following interaction natural:

> **Provide an orbit and independent reference information; receive a reproducible assessment explaining whether the orbit is acceptable and why.**