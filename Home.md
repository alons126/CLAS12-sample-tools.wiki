> This page is generated from [docs/index.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/docs/index.md). Do not edit it directly; change the repository source and let automation publish the Wiki.

# CLAS12 sample generator documentation

This project prepares simulation samples for the [e4ν collaboration](https://e4nu.org)'s electron-scattering studies with the CLAS12 spectrometer<a name="citation-1"></a>[<sup>1</sup>](#reference-1) at Jefferson Lab. It currently has two user-facing workflows.

First, create LUND files from deliberately unphysical uniform acceptance sampling or existing physical event-generator truth-level output. The physical LUND converter currently supports [GENIE](https://github.com/GENIE-MC/Generator) GST input; its adapter boundary allows other event-generator formats to be added. When creation succeeds, it publishes `lund-creation-log.json`, which records the exact LUND file inventory, event counts, resolved settings, and provenance and marks the run as ready for submission. Later, and only as a separate action, submit that run's `lundfiles/` directory to ifarm Slurm for GEMC detector simulation<a name="citation-2"></a>[<sup>2</sup>](#reference-2) followed by CLAS12 reconstruction with COATJAVA<a name="citation-3"></a>[<sup>3</sup>](#reference-3). Future downstream workflows will join these as peers when they are implemented.

## 1. The LUND file creation workflow

```mermaid
flowchart TD
    BUILD["run.csh --workflow create-lund<br/>workflow.py builds the application<br/>RunConfig validates profile and CLI"]
    U["--source uniform<br/>uniform-lund-creator<br/>Sample configured acceptance kinematics"]
    P["--source physical<br/>event-generator-to-lund-converter<br/>Read and select existing GENIE GST truth"]
    SHARED["Shared target geometry, Event, Particle, and LundWriter<br/>Assign one vertex position per event, serialize, and split"]
    DONE["LUND files and completion manifest"]
    MONITORING["Uniform only<br/>ROOT, PDF, and PNG monitoring plots"]
    LOCAL["Creation can run locally<br/>It does not submit simulation jobs"]

    BUILD --> U
    BUILD --> P
    U --> SHARED
    P --> SHARED
    SHARED --> DONE
    U -.-> MONITORING
    SHARED -.-> LOCAL

    classDef endpoint fill:#183247,color:#ffffff,stroke:#183247,stroke-width:2px;
    classDef stage fill:#e8f1ef,color:#183247,stroke:#0f8492,stroke-width:2px;
    classDef note fill:#ffffff,color:#536879,stroke:#a6b4bd,stroke-dasharray:5 5;
    class BUILD,DONE endpoint;
    class U,P,SHARED stage;
    class MONITORING,LOCAL note;
```

**Code shown in the diagram:** [`run.csh`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/run.csh), [`workflow.py`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/launcher/workflow.py), [`RunConfig.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/config/RunConfig.h), and [`LundWriter.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/core/lund/LundWriter.h).

See [Create LUND files](create-lund-overview) for configuration, source-specific behavior, examples, and output contracts.

## 2. The Slurm submission workflow

```mermaid
flowchart TB
    subgraph PREPARE["1. Prepare and validate"]
        direction LR
        INPUTS["LUND files<br/>Completion manifest or explicit metadata<br/>GCARD, YAML, and optional overrides"] --> ENTRY["run.csh --workflow submit<br/>Validate arguments and refresh the disposable ifarm checkout"]
        ENTRY --> VALIDATE["setup_and_submit.csh calls submit.py<br/>resolve_inputs.py resolves every sample<br/>Validate ifarm and inspect both output paths"]
    end

    EXECUTE{"--execute?"}
    PREVIEW["Preview, by default<br/>Preserve existing output, explain execution actions,<br/>create and verify missing directories"]

    subgraph SIMULATE["2. Submit and simulate"]
        direction RL
        SUBMIT["Warn, clear, and recreate mchipo and reconhipo<br/>Preserve lundfiles and submit the sbatch array"] --> GEMC["GEMC<br/>Detector simulation"]
        GEMC --> RECON["COATJAVA reconstruction<br/>Reconstructed HIPO"]
    end

    PREPARE --> EXECUTE
    EXECUTE -->|No| PREVIEW
    EXECUTE -->|Yes| SIMULATE

    classDef decision fill:#183247,color:#ffffff,stroke:#183247,stroke-width:2px;
    classDef stage fill:#e8f1ef,color:#183247,stroke:#0f8492,stroke-width:2px;
    class EXECUTE decision;
    class INPUTS,ENTRY,VALIDATE,PREVIEW,SUBMIT,GEMC,RECON stage;
```

**Code shown in the diagram:** [`run.csh`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/run.csh), [`setup_and_submit.csh`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/slurm-submission/setup_and_submit.csh), [`submit.py`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/slurm-submission/submit.py), and [`resolve_inputs.py`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/slurm-submission/resolve_inputs.py).

See [Submit simulation](submit-simulation-overview) for preview, execution, environment, and worker details. The project does not run a physical event generator, derive acceptance maps, or perform physics analysis.

**Note:** Submission responsibility ends when `sbatch` accepts the array. The project does not monitor later Slurm task failures or validate reconstructed output. After the jobs finish, inspect the scheduler and job logs and use `hipo-utils -dump` on at least one file in `RUN/reconhipo/` to confirm that readable CLAS12 data banks are present.

## Choose where to start

| Goal | Start here |
| --- | --- |
| Build the project and make a small sample | [Getting started](getting-started-overview) |
| Create uniform or physical LUND files | [Create LUND files](create-lund-overview) |
| Submit a LUND run to ifarm | [Submit simulation](submit-simulation-overview) |
| Understand sampling, records, architecture, or provenance | [Concepts and data contracts](concepts-overview) |
| Modify or extend the software | [Contributing](development-contributing) and the [Development guide](development-overview) |

## Common reader paths

- **New user:** [install and build](getting-started-installation) → [quickstart](getting-started-quickstart) → [output layout](getting-started-outputs).
- **Uniform-sample user:** [creation overview](create-lund-overview) → [uniform sampling](create-lund-uniform) → [examples](create-lund-examples).
- **Physical-sample user:** [creation overview](create-lund-overview) → [physical conversion](create-lund-physical) → [examples](create-lund-examples).
- **ifarm operator:** [submission overview](submit-simulation-overview) → [examples](submit-simulation-examples) → [full operational guide](submit-simulation-guide).
- **Adapter developer:** [architecture](concepts-architecture) → [adding an event generator](development-adding-event-generator) → [scientific validation boundaries](development-validation).
- **Contributor:** [contribution guide](development-contributing) → [source reference](development-source-reference) → [validation boundaries](development-validation).

## Safety and provenance

LUND creation reports the fully resolved run directory, then recursively replaces that exact directory when it already exists. Both LUND sources prepare empty simulation output directories. Submission previews by default: it inspects both paths before changing either one, creates and verifies missing directories, preserves existing contents, and reports what execution would clear. With `--execute`, it warns before deleting existing simulation output and recreates both directories empty while preserving LUND input. The ifarm checkout is intentionally disposable and is refreshed from Git before a real workflow. Read the relevant workflow page before using production paths.

Every successful LUND run publishes `lundfiles/lund-creation-monitoring/lund-creation-log.json`. That manifest is the handoff from creation to submission and records resolved settings, software provenance, scanned/written counts, and the exact LUND file inventory.

## References

<a name="reference-1"></a>**1.** V. D. Burkert et al., “The CLAS12 Spectrometer at Jefferson Laboratory,” *Nucl. Instrum. Meth. A* **959**, 163419 (2020). [doi:10.1016/j.nima.2020.163419](https://doi.org/10.1016/j.nima.2020.163419) [&#8617;](#citation-1)

<a name="reference-2"></a>**2.** M. Ungaro et al., “The CLAS12 Geant4 simulation,” *Nucl. Instrum. Meth. A* **959**, 163422 (2020). [doi:10.1016/j.nima.2020.163422](https://doi.org/10.1016/j.nima.2020.163422) [&#8617;](#citation-2)

<a name="reference-3"></a>**3.** V. Ziegler et al., “The CLAS12 software framework and event reconstruction,” *Nucl. Instrum. Meth. A* **959**, 163472 (2020). [doi:10.1016/j.nima.2020.163472](https://doi.org/10.1016/j.nima.2020.163472) [&#8617;](#citation-3)
