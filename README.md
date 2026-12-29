# AMR Agentic Lab

Fault recovery and physics-grounded commissioning for autonomous mobile robots.

This personal research workspace brings **AMR-FaultBench** and **Agentic
Commissioning** together around one firmware baseline, trace contract and set of
offline checks. Agents may propose recovery policies or commissioning parameters;
independent evaluators assess them against fixed constraints.

## Research questions

**[Research topics and decisions · 论文选题与实验复盘](docs/RESEARCH_TOPICS.md)**

The mobile robot and piano studies ask how to distinguish different causes of the same observed error. Start with
[AMR calibration and sensor disagreement](docs/RESEARCH_TOPICS.md#amr) or the
[selected two-probe calibration study](docs/RESEARCH_TOPICS.md#two-probe).
[Project 89](https://github.com/Jeffaaay/project-89) maintains the bimanual simulator and trial records.

The AMR track covers fault recovery, commissioning and independent evaluation.
The AMR candidates still need validation on independent runs. The two-probe
results come from a piano simulation. No AMR hardware performance, paper
acceptance or submission date is claimed. Earlier schedules remain historical.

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

### Next checks

- Reconcile the firmware baseline with deployment records before interpreting vehicle traces. See the [readiness review](experiments/F01_READINESS.md).
- Evaluate commissioning proposals only when the [required physical inputs](commissioning/docs/PHYSICS_ORACLE_CONTRACT.md) are available. Missing measurements remain unknown.
- Track shared work in the [lab issue list](https://github.com/Jeffaaay/amr-agentic-lab/issues). Earlier calendar dates are historical.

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
