Historical Reprocessing is the use case in which `spod` regenerates orbit products for past mission periods using a controlled and reproducible processing definition.

The objective is to make large-scale reprocessing reliable, resumable, and auditable.

This use case answers the question:

> **Can we regenerate historical orbit products consistently under a new processing definition and still understand exactly how each result was produced?**

---

## User

Typical users include:

- science-processing teams;
- flight-dynamics and POD teams;
- satellite operators;
- mission ground segments;
- archive-maintenance teams;
- organizations maintaining long-term mission products.

These users need to reprocess long historical intervals without relying on ad hoc scripts or manual bookkeeping.

---

## Problem

Orbit products may need to be regenerated when better information or improved processing becomes available.

Typical reasons include:

- updated force models;
- improved calibration;
- corrected spacecraft metadata;
- improved supporting datasets;
- revised processing standards;
- software improvements;
- changes in estimation strategy;
- correction of previously identified processing issues.

The scientific POD problem may be the same as in routine operations.

The operational problem is different.

Historical reprocessing requires controlled execution across many arcs, often over months or years of data.

Without a structured workflow, teams may struggle with:

- inconsistent configuration;
- incomplete processing coverage;
- duplicated work;
- difficulty resuming interrupted campaigns;
- unclear provenance;
- inconsistent quality evaluation;
- uncertainty over which products belong to which processing generation.

`spod` should make reprocessing a first-class operational workflow.

---

## Desired outcome

Given a mission, historical interval, and processing definition, the user should receive:

```text id="hr1"
historical interval
        +
processing definition
        |
        v
      spod
        |
        +-- determine required runs
        +-- process each interval consistently
        +-- preserve individual provenance
        +-- track campaign progress
        +-- evaluate results
        |
        v
regenerated orbit products
+
campaign status
+
quality assessment
+
reproducible history
```

The user should be able to determine:

- which intervals were processed;
- which succeeded;
- which failed;
- which were skipped or reused;
- which processing definition produced each result;
- how the new products compare with previous results.

---

## Processing baseline

Historical reprocessing requires a clear notion of a processing definition that can be applied consistently across many runs.

This may include:

- scientific model choices;
- estimation strategy;
- supporting-data policy;
- mission configuration;
- quality policy;
- software generation.

This concept can be represented as a **processing baseline**.

A baseline identifies the processing intent applied to a set of orbit products.

For example:

```text id="hr2"
mission archive
      |
      +-- baseline A
      |
      +-- baseline B
      |
      +-- baseline C
```

Different baselines may produce different orbit products from the same underlying mission observations.

See [[Processing Baseline]].

---

## Conceptual workflow

```text id="hr3"
mission
  +
historical time range
  +
processing baseline
        |
        v
      spod
        |
        +-- divide the campaign into POD runs
        +-- prepare required inputs
        +-- execute each run
        +-- record run provenance
        +-- evaluate quality
        +-- track campaign state
        |
        v
historical orbit archive
```

Each individual POD run should remain understandable on its own.

The campaign adds coordination around those runs.

---

## Deterministic campaign expansion

A historical campaign should expand predictably into individual processing units.

Conceptually:

```text id="hr4"
2026-01-01 -> run 001
2026-01-02 -> run 002
2026-01-03 -> run 003
...
```

The exact arc strategy may vary by mission.

The important principle is that the same campaign definition should lead to the same intended set of processing runs.

This makes it possible to reason about:

- completeness;
- retries;
- missing intervals;
- reproducibility;
- comparison between campaigns.

---

## Independent runs

Each run should remain an independent POD result.

A campaign should not erase the identity of the individual runs it contains.

For each interval, the user should still be able to determine:

- which observations were used;
- which supporting data were used;
- which processing baseline applied;
- what products were generated;
- what quality result was obtained.

The campaign provides coordination, not a replacement for per-run provenance.

---

## Resumability

Historical campaigns can be long-running.

Interruptions should not require restarting all previously successful work.

Conceptually:

```text id="hr5"
campaign

run A  DONE
run B  DONE
run C  FAILED
run D  PENDING
run E  PENDING
```

A resumed campaign should be able to continue from the appropriate state.

This is particularly important when processing:

- long mission archives;
- expensive high-fidelity models;
- large constellations;
- limited compute resources.

---

## Reuse of previous results

Some runs may already exist under the same processing definition.

Where appropriate, the workflow should be able to recognize compatible completed results rather than recompute them unnecessarily.

The decision to reuse a result must remain explicit and traceable.

Conceptually:

```text id="hr6"
requested run
     |
     +-- compatible result exists -> reuse
     |
     +-- no compatible result -> process
```

Reproducibility must not be sacrificed for efficiency.

---

## Supporting data

Historical processing often requires reconstructing the data environment that applied to a past interval.

This may include:

- historical GNSS products;
- Earth-orientation information;
- ephemerides;
- antenna calibration;
- atmospheric information;
- mission metadata valid for that time.

The workflow should treat the selection of these inputs as part of the reproducible processing definition.

A regenerated orbit should not depend on undocumented manual choices.

---

## Campaign status

The user needs visibility into the campaign as a whole.

Useful information may include:

- total number of intended runs;
- completed runs;
- failed runs;
- blocked runs;
- remaining runs;
- coverage of the requested interval;
- quality summary.

For example:

```text id="hr7"
campaign coverage      98.7%
completed              542
failed                 4
blocked                3
remaining              0
quality warnings       7
```

The exact presentation may vary.

The important product concept is that the user should not need to inspect a directory tree to determine campaign state.

---

## Campaign quality

A reprocessing campaign should provide more than a count of successfully executed jobs.

The user may also need to understand:

- quality distribution across the archive;
- intervals that fail quality criteria;
- unusual discontinuities;
- systematic changes over time;
- differences against a previous baseline.

This may reveal issues that are difficult to identify from individual runs alone.

---

## Baseline comparison

A common objective is to determine how a new processing baseline changes the historical orbit archive.

Conceptually:

```text id="hr8"
historical observations
       |
       +--> baseline A --> orbit archive A
       |
       +--> baseline B --> orbit archive B
                              |
                              v
                     independent comparison
```

The comparison may evaluate:

- orbit differences;
- quality metrics;
- processing coverage;
- previously failed intervals;
- independent validation evidence.

See [[Independent Orbit Validation]].

---

## Failure handling

A long campaign should expect that some individual runs may fail.

Examples include:

- missing historical inputs;
- invalid mission metadata for a period;
- corrupted observations;
- scientific convergence failure;
- quality failure.

One failed interval should not necessarily invalidate the entire campaign.

The workflow should preserve enough information to allow:

- diagnosis;
- correction;
- targeted retry.

---

## Reproducibility

Historical reprocessing places especially strong requirements on provenance.

The user should be able to identify:

```text id="hr9"
mission
+
time interval
+
processing baseline
+
concrete inputs
+
processing result
```

for every generated orbit.

This allows a historical archive to remain scientifically and operationally interpretable long after the original campaign completed.

See [[Provenance]].

---

## Relationship to routine POD

Historical reprocessing should reuse the same fundamental POD workflow used in operational processing.

Conceptually:

```text id="hr10"
                 POD workflow
                /            \
               /              \
      routine operation   reprocessing
```

Reprocessing introduces campaign orchestration around the workflow.

It should not introduce a separate scientific POD implementation.

See [[Operational GNSS POD]].

---

## Relationship to fleet processing

Historical reprocessing and fleet processing are complementary dimensions.

A campaign may span:

```text id="hr11"
one spacecraft
x
many historical intervals
```

while fleet processing may span:

```text id="hr12"
many spacecraft
x
one processing cycle
```

A large constellation archive may require both dimensions at the same time.

See [[Fleet and Constellation POD]].

---

## Product objective

This use case is successful when `spod` makes the following interaction natural:

> **Select a mission, historical period, and processing baseline; regenerate the required orbit products consistently, resume safely when interrupted, and retain a complete record of what was produced and why.**