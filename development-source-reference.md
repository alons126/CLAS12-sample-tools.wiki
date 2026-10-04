> This page is generated from [docs/development/source-reference.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/docs/development/source-reference.md). Do not edit it directly; change the repository source and let automation publish the Wiki.

# Source and API map

This page maps implementation files to responsibilities. The [architecture guide](concepts-architecture) explains why those boundaries exist.

## Launcher and build

| Path | Responsibility |
| --- | --- |
| [`run.csh`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/run.csh) | Operational entry point; bare help and limited submission syntax checks, disposable-checkout refresh, and workflow selection |
| [`src/launcher/workflow.py`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/launcher/workflow.py) | `create-lund` build settings, CMake stages, executable selection, and exact child-argument forwarding |
| [`src/launcher/checkout/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/src/launcher/checkout) | Checked cleanup, reset, pull, and submodule synchronization |
| [`src/launcher/environment/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/src/launcher/environment) | Checkout and host preparation |
| [`src/launcher/presentation/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/src/launcher/presentation) | Shared colors, startup output, and success/stop artwork |
| [`CMakeLists.txt`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/CMakeLists.txt) | Dependencies, workflow switches, C++ standard, compiled provenance, and top-level install rules |
| [`cmake/Version.h.in`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/cmake/Version.h.in) | Generated project, Git, and target-header provenance |

[`config/run.json`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/config/run.json) controls only launcher build/run behavior. Sample definitions belong under [`config/samples/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/config/samples); detector resources belong under [`config/detector/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/config/detector).

## Shared LUND core

Paths in the following three LUND sections are relative to [`src/workflows/lund-creation/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/src/workflows/lund-creation). Paths in the submission section are relative to [`src/workflows/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/src/workflows).

| Path or type | Responsibility |
| --- | --- |
| [`core/config/RunConfig.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/config/RunConfig.h) | Merge defaults/profile/CLI, resolve automatic values, validate, and expose final settings |
| [`core/config/TargetCatalog.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/config/TargetCatalog.h) | Map target identity to $A$/$Z$ and compatible beam-dependent GEMC variation/geometry |
| [`core/geometry/TargetGeometry.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/geometry/TargetGeometry.h) | Sole project adapter to external [`targets.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/external/targets.h); vertex sampling and supported mass lookup |
| [`core/lund/Event.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/lund/Event.h) (`Particle` and `Event`) | Generator-independent in-memory record passed to the writer |
| [`core/lund/LundWriter.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/lund/LundWriter.h) | Guarded run replacement, file rotation, exact serialization, counts, manifest, and summaries |
| [`core/presentation/ProgressReporter.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/presentation/ProgressReporter.h) | Interactive throttled bar or complete redirected progress lines |

[`RunConfig::createFromCommandLine()`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/config/RunConfig.cpp#L283) is side-effect-free with respect to run output. `LundWriter` begins the output lifecycle. [`LundWriter::finalizeRun()`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/lund/LundWriter.cpp#L161) publishes the completion marker only after all required source-specific output succeeds.

## Uniform LUND creator

| Path | Responsibility |
| --- | --- |
| [`apps/uniform_lund_creator_main.cpp`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/apps/uniform_lund_creator_main.cpp) | CLI entry, configuration construction, final error boundary |
| [`uniform-lund-creator/UniformConfig.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/uniform-lund-creator/UniformConfig.h) | Typed hot-loop values and named channel/species choices |
| [`uniform-lund-creator/UniformGenerator.cpp`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/uniform-lund-creator/UniformGenerator.cpp) | RNG ownership, event construction, writer/monitoring order, completion |
| [`uniform-lund-creator/UniformMonitoring.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/uniform-lund-creator/UniformMonitoring.h) and [`.cpp`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/uniform-lund-creator/UniformMonitoring.cpp) | Histogram definitions, labels, ROOT storage, PDF/PNG rendering |

The uniform LUND creator owns scientific sampling. It creates one vertex per event, writes before monitoring, and publishes the manifest only after monitoring is saved.

## Physical LUND converter

| Path | Responsibility |
| --- | --- |
| [`apps/event_generator_to_lund_converter_main.cpp`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/apps/event_generator_to_lund_converter_main.cpp) | Stable physical-conversion CLI and error boundary |
| [`event-generator-to-lund-converter/PhysicalConverter.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/event-generator-to-lund-converter/PhysicalConverter.h) and [`.cpp`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/event-generator-to-lund-converter/PhysicalConverter.cpp) | Explicit adapter dispatch |
| [`event-generator-to-lund-converter/genie-gst/GenieConverterGST.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/event-generator-to-lund-converter/genie-gst/GenieConverterGST.h) and [`.cpp`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/event-generator-to-lund-converter/genie-gst/GenieConverterGST.cpp) | GST schema validation, event/process selection, particle translation, counts, and cutoff |

The GENIE adapter reads a `TChain("gst")` with typed `TTreeReader` values and arrays. It validates the current array sizes against `nf` before access and imposes no fixed particle buffer. It calls the common writer and creates no monitoring objects.

## Submission

| Path | Responsibility |
| --- | --- |
| [`slurm-submission/setup_and_submit.csh`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/slurm-submission/setup_and_submit.csh) | Sourced shell bridge, shared colors, argument forwarding, and return status |
| [`slurm-submission/resolve_inputs.py`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/slurm-submission/resolve_inputs.py) | CLI/config/manifest/default resolution and truth-conflict validation |
| [`slurm-submission/submit.py`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/slurm-submission/submit.py) | GEMC and COATJAVA module loading and verification, reports, path checks, preview/execute actions, `sbatch`, submission record |
| [`slurm-submission/external/submit_GEMC_sample.sh`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/slurm-submission/external/submit_GEMC_sample.sh) | Per-task GEMC then COATJAVA commands and scheduler directives |

Resolution completes for all selected samples before the coordinator changes output or submits the first array. Preview and execution use the same resolved data. The worker receives values through the Slurm environment and does not reimplement resolution.

## Shared workflow support

[`src/workflows/support/environment.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/support/environment.h) maps colors inherited from [`src/launcher/presentation/set_colors.csh`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/launcher/presentation/set_colors.csh) to C++ semantic constants. Workflows share the same success/stop lifecycle. Keep terminal escape definitions in the palette source rather than duplicating them in C++, Python, or CMake.

## Configuration resources

- [`config/samples/uniform-lund-creation/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/config/samples/uniform-lund-creation) contains complete beam/channel profiles.
- [`config/samples/physical-lund-creation/genie-gst.conf`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/config/samples/physical-lund-creation/genie-gst.conf) is the current physical example.
- [`config/submission.conf`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/config/submission.conf) is an optional submission example, not an automatic site file.
- [`config/detector/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/config/detector) contains protected GCARD and YAML snapshots.

The [LUND configuration reference](create-lund-configuration) owns accepted creation settings. The [submission configuration reference](submit-simulation-configuration) owns submission settings. Do not duplicate option defaults in implementation-overview prose unless the value is essential to understanding that component.
