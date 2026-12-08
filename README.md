# AMR Agentic Lab

Fault recovery and physics-grounded commissioning for autonomous mobile robots.

This personal research workspace brings **AMR-FaultBench** and **Agentic
Commissioning** together around one firmware baseline, trace contract and set of
offline checks. Agents may propose recovery policies or commissioning parameters;
independent evaluators assess them against fixed constraints.

## Paper-oriented research

AMR Agentic Lab and [Cadenza Humanoid](https://github.com/Jeffaaay/cadenza-humanoid)
are the owner's two main research tracks for future papers, confirmed on
2026-12-08. AMR work will build paper contributions around fault recovery,
agentic commissioning and independent evaluation, using this repository to
maintain the research questions, implementations, protocols, results and
eventual manuscripts.

A paper contribution must be supported by reproducible comparisons and measured
evidence. The exact experiment, contribution, venue and submission date remain
to be selected. Earlier notes that de-prioritized the legacy AMR study are
historical; this update establishes AMR as a core research track without
automatically restarting old schedules or claiming completed experiments.

## Research tracks

| Track | Question | Start here |
| --- | --- | --- |
| Fault recovery | Can a proposed policy recover from a defined fault without violating the control contract? | [F01 readiness](experiments/F01_READINESS.md), [fault catalog](faults/CATALOG_PROPOSAL.md), [evaluation protocol](evaluators/METRICS_PROTOCOL.md) |
| Agentic commissioning | Can proposed parameters satisfy measured physical constraints across payload variants? | [Commissioning](commissioning/README.md), [physics contract](commissioning/docs/PHYSICS_ORACLE_CONTRACT.md), [measurement preparation](commissioning/braking_tests/FIELD_HANDOFF.md) |

## Current state

The repository contains an application-source baseline, C host regressions,
trace schema/review tooling and synthetic contract tests. Commissioning contains
protocols and parameter templates; unknown measurements remain unknown.
An end-to-end agent campaign, a completed physics oracle and research hardware
results are not yet available. Consolidating the repositories does not change
those experiment statuses or restart historical deadlines.

## Offline checks

Run from this repository root with Python 3.10+:

```sh
python -m pip install -r requirements-dev.txt
python -m unittest discover -s tests
python code/verify_baseline.py
```

For the retained C host regressions, compiler requirements and source provenance,
see [the shared code baseline](code/README.md).

## Layout

- `code/`: one shared firmware snapshot, source manifest and host-test runners.
- `tools/`, `tests/`, `trace_schema_v1.json`: offline trace checks and fixtures.
- `faults/`, `policies/`, `evaluators/`, `experiments/`: recovery research contracts.
- `commissioning/`: payload templates, braking protocols and commissioning research.
- `docs/`: research records and [consolidation provenance](docs/CONSOLIDATION.md).

Existing experiment records retain their original assumptions and evidence.
Candidate agents do not own evaluators, hidden scenarios or safety constraints.
No live robot access or actuation is part of the offline checks.
