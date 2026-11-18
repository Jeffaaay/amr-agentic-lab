# Implementation milestones

> **Research priority update — 2026-11-18:** This repository preserves the legacy AMR F01 / MCU recovery-policy study. It is no longer the owner's primary personal research track. The current OpenArm fault-injection research plan and milestone status are maintained in [Cadenza Robotics](https://github.com/Jeffaaay/cadenza-robotics#research-milestones) (private repository; authorized access required). Reuse the fault catalog and independent-evaluation principles as appropriate; porting or completed experiments are not implied. Whether to finish F01 as a technical report remains undecided. Old execution dates and imperative handoff text below are historical, not current instructions to resume work. This update does not change company engineering or separately decide the status of P2/P3.

Historical schedule: dates below were the October 2026 plan (America/Los_Angeles). They are not current deadlines, and the recorded statuses below have not been upgraded by this documentation update.

| Milestone | Window | Acceptance | Current status |
| --- | --- | --- | --- |
| M0 Read-only source audit | Oct 23–24 | Source identities, builds, command path, CANopen/DS402/PDO, communication parameters, interlocks, unknowns and IP boundaries documented | In progress |
| M1 Trace Schema v1 freeze | Oct 25 | Reviewed schema, event vocabulary, causal matching, uncertainty model and validation tests | Draft preparation only; not frozen |
| M2 Isolated implementation and authorized measurements | Oct 26–Nov 1 | Virtual DS402 slave and fault injection; separate approved STM32 development branch/HIL; approved current-AMR braking session | Not started |

First SIL acceptance: deterministic F01_TPDO_DROPOUT against an independently checked controller/model, correlated trace, schema validation, reproducible evaluation report. This is not a hardware or research-validity claim.

P1 questions, baselines, related work and protocol writing is an evening task and must not interrupt infrastructure work. No additional papers.

Three mandatory requirements: measure real braking deceleration on the existing AMR using an approved controlled procedure; unify Jetson/CAN/STM32 traces with explicit clock domains; retain the Oct 23–Nov 1 execution order.
