> This page is generated from [docs/development/source-reference.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/docs/development/source-reference.md). Do not edit it directly; change the repository source and let automation publish the Wiki.

# Source and API map

Use this page to find the file that performs a particular task. CLI means command-line interface; API means the functions and types other code can use. The [architecture guide](concepts-architecture) explains how these files work together.

## Launcher and build

| Path | Responsibility |
| --- | --- |
| [`run.csh`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/run.csh) | Check early help and submission syntax, clean and update the ifarm checkout, then start the selected workflow |
| [`src/launcher/workflow.py`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/launcher/workflow.py) | Read build settings, run CMake, choose the LUND application, and pass its arguments unchanged |
| [`src/launcher/checkout/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/src/launcher/checkout) | Check the repository, delete disposable files, discard edits, pull code, and update submodules only when `.gitmodules` exists |
| [`src/launcher/environment/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/src/launcher/environment) | Find the checkout and check the host environment before running |
| [`src/launcher/presentation/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/src/launcher/presentation) | Shared colors, startup output, and success/stop artwork |
| [`CMakeLists.txt`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/CMakeLists.txt) | Select build dependencies, applications, and C++ standard; generate source-version information and define installation rules |
| [`cmake/Version.h.in`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/cmake/Version.h.in) | Template for code version, Git details, and the target-header hash compiled into the applications |

[`config/run.json`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/config/run.json) controls only launcher build/run behavior. Sample definitions belong under [`config/samples/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/config/samples); detector resources belong under [`config/detector/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/config/detector).

## Shared LUND core

Paths in the following three LUND sections are relative to [`src/workflows/lund-creation/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/src/workflows/lund-creation). Paths in the submission section are relative to [`src/workflows/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/src/workflows).

| Path or type | Responsibility |
| --- | --- |
| [`core/config/RunConfig.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/config/RunConfig.h) | Combine defaults, profile, and command line; calculate automatic values; check and return final settings |
| [`core/config/TargetCatalog.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/config/TargetCatalog.h) | Map target identity to $A$ / $Z$ and compatible beam-dependent GEMC variation/geometry |
| [`core/geometry/TargetGeometry.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/geometry/TargetGeometry.h) | Sole adapter in this repository to external [`targets.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/external/targets.h); vertex sampling and supported mass lookup |
| [`core/lund/Event.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/lund/Event.h) (`Particle` and `Event`) | Generator-independent in-memory record passed to the writer |
| [`core/lund/LundWriter.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/lund/LundWriter.h) | Check and replace the run directory, split and format LUND files, count events, and write the LUND creation log |
| [`core/presentation/ProgressReporter.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/presentation/ProgressReporter.h) | Update one progress bar in a terminal, or print occasional full lines when output is redirected |

[`RunConfig::createFromCommandLine()`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/config/RunConfig.cpp#L285) reads and checks settings without creating or deleting sample output. `LundWriter` then prepares the run directory and writes files. [`LundWriter::finalizeRun()`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/lund/LundWriter.cpp#L161) writes the final LUND creation log after the checked creation stages finish; see the [monitoring verification limit](concepts-lund-data-contract#completion-LUND creation log).

## Uniform LUND creator

| Path | Responsibility |
| --- | --- |
| [`apps/uniform_lund_creator_main.cpp`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/apps/uniform_lund_creator_main.cpp) | Read command-line settings, start uniform creation, and print the final error on failure |
| [`uniform-lund-creator/UniformConfig.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/uniform-lund-creator/UniformConfig.h) | Store typed settings used repeatedly in the event loop, including channel and particle choices |
| [`uniform-lund-creator/UniformGenerator.cpp`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/uniform-lund-creator/UniformGenerator.cpp) | Create random-number generators, build and write events, fill monitoring, and finish output |
| [`uniform-lund-creator/UniformMonitoring.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/uniform-lund-creator/UniformMonitoring.h) and [`.cpp`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/uniform-lund-creator/UniformMonitoring.cpp) | Histogram definitions, labels, ROOT storage, PDF/PNG rendering |

The uniform LUND creator chooses random momenta and angles. It samples one vertex position per event and writes the event before adding it to monitoring histograms. It writes the final LUND creation log after the monitoring routine returns; PDF/PNG export success is not independently checked.

## Physical LUND converter

| Path | Responsibility |
| --- | --- |
| [`apps/event_generator_to_lund_converter_main.cpp`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/apps/event_generator_to_lund_converter_main.cpp) | Read command-line settings, start physical conversion, and print the final error on failure |
| [`event-generator-to-lund-converter/PhysicalConverter.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/event-generator-to-lund-converter/PhysicalConverter.h) and [`.cpp`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/event-generator-to-lund-converter/PhysicalConverter.cpp) | Call the adapter selected by `event-generator` |
| [`event-generator-to-lund-converter/genie-gst/GenieConverterGST.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/event-generator-to-lund-converter/genie-gst/GenieConverterGST.h) and [`.cpp`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/event-generator-to-lund-converter/genie-gst/GenieConverterGST.cpp) | Check GST fields, select supported events and particles, count entries and output, and decide when to stop |

The GENIE adapter reads a [`TChain("gst")`](https://root.cern.ch/doc/master/classTChain.html) with typed `TTreeReader` values and arrays. It validates the current array sizes against `nf` before access and imposes no fixed particle buffer. It calls the common writer and creates no monitoring objects.

## Submission

| Path | Responsibility |
| --- | --- |
| [`slurm-submission/setup_and_submit.csh`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/slurm-submission/setup_and_submit.csh) | Sourced shell bridge, shared colors, argument forwarding, and return status |
| [`slurm-submission/resolve_inputs.py`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/slurm-submission/resolve_inputs.py) | Resolve CLI options, configuration, LUND creation log, and defaults; check truth-metadata conflicts |
| [`slurm-submission/submit.py`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/slurm-submission/submit.py) | GEMC and COATJAVA module loading and verification, reports, path checks, preview/execute actions, `sbatch`, Slurm submission log |
| [`slurm-submission/external/submit_GEMC_sample.sh`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/slurm-submission/external/submit_GEMC_sample.sh) | Per-task GEMC then COATJAVA commands and scheduler directives |

The submission program reads and checks settings for all selected samples before changing output or submitting the first array. Preview and execution use those same settings. Slurm passes them to the worker as environment variables; the worker does not calculate them again.

## Shared workflow support

[`src/workflows/support/environment.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/support/environment.h) maps colors inherited from [`src/launcher/presentation/set_colors.csh`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/launcher/presentation/set_colors.csh) to C++ semantic constants. Workflows share the same success/stop lifecycle. Keep terminal escape definitions in the palette source rather than duplicating them in C++, Python, or CMake.

## Configuration resources

- [`config/samples/uniform-lund-creation/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/config/samples/uniform-lund-creation) contains complete beam/channel profiles.
- [`config/samples/physical-lund-creation/genie-gst.conf`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/config/samples/physical-lund-creation/genie-gst.conf) is the current physical example.
- [`config/submission.conf`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/config/submission.conf) is an optional submission example, not an automatic site file.
- [`config/detector/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/config/detector) contains external GCARD and YAML snapshots.

Look up accepted creation settings in the [LUND configuration reference](create-lund-configuration), and submission settings in the [submission configuration reference](submit-simulation-configuration). Do not repeat option defaults in source-overview descriptions unless readers need the value to understand that component.
