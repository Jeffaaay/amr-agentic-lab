# Repository consolidation — 2026-12-08

AMR Agentic Lab combines the two personal research workspaces. It retains
fault recovery at the root and imports commissioning under `commissioning/`.

| Original repository | Imported commit | Destination |
| --- | --- | --- |
| `Jeffaaay/amr-faultbench` | `df37d8ac65b0c0588f1709f20422cb428e8a0f21` | Existing root and Git history |
| `Jeffaaay/amr-agentic-commissioning` | `719c33e085965fb7e2cd6bd8cc30f9e76a9e8974` | `commissioning/`; original repository retained privately with its full history |

The 91 duplicated `code/` files were compared directly from Git objects
and match byte for byte. They are maintained once in root `code/`. The distinct
commissioning source guide remains under `commissioning/code/README.md`.
The [import manifest](commissioning_import.json) records every imported path and
its original hash. README navigation, the source guide and dependency/experiment
templates are adapted for the shared repository; no firmware bytes are changed.

The old external harness pin is preserved as historical provenance. New runs
must use one full repository commit for both tracks. The original research plans,
reports and old dates are historical records; this consolidation does not claim
new experiment results or restart their schedules.

Before and after the consolidation, the 40 existing synthetic trace tests pass
and all 82 baseline source files match the unchanged source manifest. No firmware
build, device connection or hardware experiment is part of this organization change.
