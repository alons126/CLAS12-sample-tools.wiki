> This page is generated from [README.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/README.md). Edit the repository source; automated publishing replaces direct wiki edits.

# CLAS12 sample generator

Create LUND event samples for CLAS12 and submit completed samples to Jefferson Lab's ifarm for GEMC detector simulation and reconstruction.

The project provides two separate user-facing workflows:

| Workflow | Purpose | Result |
| --- | --- | --- |
| `create-lund` | Create uniform acceptance samples or convert existing GENIE GST truth | LUND files, a completion manifest, and uniform-only monitoring |
| `submit` | Validate completed LUND output and submit GEMC followed by `recon-util` | An ifarm Slurm array and a submission log |

The uniform LUND creator deliberately samples unphysical acceptance coverage. The physical LUND converter copies supported truth-level content from existing event-generator output; it does not run GENIE or invent missing kinematics. Creating LUND files never submits simulation.

## Quick start

Building requires CMake 3.20 or later, a C++ compiler compatible with the selected ROOT installation, ROOT, and Python 3.9 or later. The sourced workflow launcher also requires csh or tcsh.

Replace `REPOSITORY_URL` with the HTTPS or SSH clone URL of the collaboration's fork.

```bash
git clone \
    REPOSITORY_URL
cd CLAS12-sample-generator
cmake \
    -S . \
    -B build/debug \
    -G "Unix Makefiles" \
    -DCMAKE_BUILD_TYPE=Debug
cmake \
    --build build/debug \
    --parallel 4
```

Create a 100-event uniform electron sample:

```bash
build/debug/apps/uniform-lund-creator \
    --config config/samples/uniform-lund-creation/uniform-1e-5986MeV.conf \
    --events 100 \
    --output runs/first-electron
```

The completed run is written to `runs/first-electron/Uniform__1e__5986MeV/`. If that resolved run directory already exists, creation warns, recursively removes that exact directory, and recreates it. Review the reported path before using a production output location.

The same operation through the supported checkout launcher is:

```tcsh
source run.csh \
    --workflow create-lund \
    --source uniform \
    --config config/samples/uniform-lund-creation/uniform-1e-5986MeV.conf \
    --events 100 \
    --output runs/first-electron
```

See the [quickstart](getting-started-quickstart) for physical GENIE GST conversion and an ifarm submission preview.

## Output and provenance

Every successful LUND run has this common boundary:

```text
RUN/
├── lundfiles/
│   ├── PREFIX_1.txt
│   └── lund-creation-monitoring/
│       └── lund-creation-log.json
├── mchipo/
└── reconhipo/
```

The completion manifest records resolved settings, output counts, source provenance, and the exact LUND file inventory. Uniform creation also writes ROOT, PDF, and PNG monitoring products. Physical conversion creates no monitoring histograms.

LUND event headers use the shared ten-field format documented in the [LUND data contract](concepts-lund-data-contract). Particle momentum, energy, mass, and vertex coordinates are written with five digits after the decimal point. Electron, proton, neutron, and charged-pion masses come from the imported target source; photons are massless.

## Submit simulation on ifarm

Submission consumes an already completed `lundfiles/` directory. It previews by default:

```tcsh
source run.csh \
    --workflow submit \
    --lund-dir /absolute/path/to/completed-run/lundfiles \
    --num-jobs 2
```

The preview validates the manifest, detector inputs, software environment, and resulting `sbatch` command. It preserves existing simulation output. Add `--execute` only after reviewing the report; execution replaces the selected run's `mchipo/` and `reconhipo/` contents while preserving `lundfiles/`.

On ifarm, the login environment must provide COATJAVA 10.0.7 as described in the [ifarm environment guide](submit-simulation-ifarm-environment). GEMC defaults to 5.14 because that release contains the RG-M Ar target and corrected one-foil C12 implementations used here.<a name="citation-1"></a>[<sup>1</sup>](#reference-1) GEMC 6.x with COATJAVA 11 still requires detector-level validation before replacing these defaults.

Submission responsibility ends when `sbatch` accepts the array. The project does not monitor later task failures or certify reconstructed output.

## Documentation

Start with the [documentation home](Home) or choose a task directly:

| Subject | Use it for |
| --- | --- |
| [Getting started](getting-started-overview) | Install, build, run a small sample, and understand outputs |
| [Create LUND files](create-lund-overview) | Uniform LUND creation, physical LUND conversion, configuration, examples, and monitoring |
| [Submit simulation](submit-simulation-overview) | Preview and submit ifarm GEMC/reconstruction jobs |
| [Concepts and contracts](concepts-overview) | Architecture, sampling, LUND records, provenance, and scientific scope |
| [Development](development-overview) | Contribute, validate changes, publish the wiki, or add an input adapter |

The [workflow examples](Workflow-Examples) contain longer production command lists. The [sample-profile inventory](Sample-Profiles) identifies reviewed and experimental configurations.

## Project boundaries

This repository prepares detector-simulation input and submits detector processing. It does not run a physical event generator, calculate acceptance maps, perform physics analysis, monitor completed Slurm jobs, or validate a production campaign's detector-level physics.

Two imported RG-M sources have narrow update boundaries: [`src/workflows/lund-creation/external/targets.h`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/lund-creation/external/targets.h) supplies target geometry and particle masses, while [`src/workflows/slurm-submission/external/submit_GEMC_sample.sh`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/src/workflows/slurm-submission/external/submit_GEMC_sample.sh) contains the worker payload adapted for this project. Their provenance and replacement rules are documented under [external inputs](concepts-external-inputs).

## Contributing

Read [CONTRIBUTING.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/CONTRIBUTING.md) before changing code or documentation. It lists the build and validation path, documentation expectations, protected external inputs, and the wiki publication flow.

## References

<a name="reference-1"></a>**1.** Alon Sportes, *Technical Note: Implementation of New RG-M Targets in GEMC*, CLAS12 Note 2026-001, Jefferson Lab, CLAS12, February 2026. [Note PDF](https://misportal.jlab.org/mis/physics/clas12/viewFile.cfm/2026-001.pdf?documentId=185) [&#8617;](#citation-1)
