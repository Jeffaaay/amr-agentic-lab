# Agentic commissioning

Paper 2: Agentic Commissioning. Research track consolidated into AMR Agentic Lab on 2026-12-08; initialized 2026-10-23, baseline published 2026-10-24. No experiment or hardware validation is claimed.

- [Frozen research plan](docs/RESEARCH_PLAN.md)
- [Implementation milestones](docs/MILESTONES.md)
- [Decisions and IP boundaries](docs/DECISIONS.md)
- [Audit status](docs/AUDIT_STATUS.md)
- [Experiment log](docs/EXPERIMENT_LOG.md)

## Baseline source code

Start with [shared code/](../code/README.md): current AMR PCB application source, offline C regressions, source hashes and update instructions. Includes the PD15 telemetry implementation. This is a source/test baseline; paper experiments and hardware acceptance remain pending.

## Structure

- `specifications/`
- `platforms/`
- `braking_tests/`
- `physics_oracle/`
- `sweeps/`
- `experiments/`
- `tests/`

## Execution boundary

Only allowlisted experimental policies may be edited by candidate-generating agents. Evaluators, hidden scenarios, baseline fixtures and safety constraints must be isolated. No live robot credentials, motion or flashing permissions. No safety-limit weakening.

Shared code and trace tooling now live at the parent repository root. Run their commands from that root. Historical October schedules in imported planning documents are not current execution instructions.

- [Research execution report](docs/RESEARCH_REPORT.md)
- [Prioritized GitHub backlog](docs/ISSUES.md)

The shared harness is an in-repository dependency; record the same full repository commit for both tracks when running an experiment. The earlier external pin is retained as historical provenance in [dependencies.lock.json](dependencies.lock.json). The harness still contains scaffolding and a draft trace contract, not a complete experiment runner. Fill all required evidence and authorization fields before a real experiment.

- [中文执行顺序与当前边界](docs/EXECUTION_ROADMAP.md)
- [功能基准登记](docs/BASELINE_REGISTER.md)

- [现场测量准备单](braking_tests/FIELD_HANDOFF.md)
- [600 kg 载荷模板](platforms/payload_600kg.yaml) · [1000 kg 载荷模板](platforms/payload_1000kg.yaml)
- [物理约束输入与拒绝条件](docs/PHYSICS_ORACLE_CONTRACT.md)
