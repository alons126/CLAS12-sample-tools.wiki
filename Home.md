> This page is generated from [docs/index.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/docs/index.md). Edit the repository source; automated publishing replaces direct wiki edits.

# CLAS12 sample generator documentation

This project has exactly two user-facing workflows. First create completed LUND files from uniform acceptance sampling or existing physical event-generator truth. Later, and only as a separate action, submit those LUND files to ifarm Slurm for GEMC detector simulation followed by CLAS12 reconstruction.

```mermaid
flowchart LR
    U[Uniform acceptance sampling] --> C[Create LUND files]
    P[Existing physical generator truth] --> C
    C --> L[Split LUND files and completion manifest]
    L --> S[Submit ifarm Slurm array]
    S --> G[CLAS12 simulation (GEMC)]
    G --> R[CLAS12 reconstruction (COATJAVA)]
    R --> H[Reconstructed HIPO]
```

The project does not run a physical event generator, derive acceptance maps, or perform physics analysis.

## Choose where to start

| Goal | Start here |
| --- | --- |
| Build the project and make a small sample | [Getting started](getting-started-overview) |
| Create uniform or physical LUND files | [Create LUND files](create-lund-overview) |
| Submit completed LUND files to ifarm | [Submit simulation](submit-simulation-overview) |
| Understand sampling, records, architecture, or provenance | [Concepts and data contracts](concepts-overview) |
| Modify, test, or extend the software | [Development guide](development-overview) |
| Understand compatibility and archived behavior | [History and migration](history-overview) |

## Common reader paths

- **New user:** [install and test](getting-started-installation) → [quickstart](getting-started-quickstart) → [output layout](getting-started-outputs).
- **Uniform-sample user:** [creation overview](create-lund-overview) → [uniform sampling](create-lund-uniform) → [examples](create-lund-examples).
- **Physical-sample user:** [creation overview](create-lund-overview) → [physical conversion](create-lund-physical) → [examples](create-lund-examples).
- **ifarm operator:** [submission overview](submit-simulation-overview) → [examples](submit-simulation-examples) → [full operational guide](submit-simulation-guide).
- **Adapter developer:** [architecture](concepts-architecture) → [adding an event generator](development-adding-event-generator) → [validation](development-validation).

## Safety and provenance

LUND creation reports the fully resolved run directory, then recursively replaces that exact directory when it already exists. Submission previews by default; `--execute` replaces simulation output directories while preserving LUND input. The ifarm checkout is intentionally disposable and is refreshed from Git before a real workflow. Read the relevant workflow page before using production paths.

Every successful LUND run publishes `lundfiles/lund-gen-monitoring/lund-gen-log.json`. That manifest is the handoff from creation to submission and records resolved settings, software provenance, scanned/written counts, and the exact LUND file inventory.
