> This page is generated from [README.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/README.md). Do not edit it directly; change the repository source and let automation publish the Wiki.

# CLAS12 sample generator

This project prepares CLAS12<a name="citation-1"></a>[<sup>1</sup>](#reference-1) simulation samples for the [e4ν collaboration](https://e4nu.org). It prepares truth-level particles as LUND files and submits them for GEMC detector simulation and COATJAVA reconstruction, with explicit sample and detector settings. The project provides two workflows: creating LUND files and submitting CLAS12 detector simulation and reconstruction jobs.

| Workflow | What it does | Main result |
| --- | --- | --- |
| `create-lund` | Creates [LUND](https://gemc.jlab.org/gemc/html/documentation/generator/lund.html) input from random acceptance-test kinematics or converts existing event-generator truth-level data | LUND files and a completion manifest log |
| `submit` | Submit simulation and reconstruction jobs to Jefferson Lab’s computing farm (ifarm), using the Slurm job scheduler | GEMC<a name="citation-2"></a>[<sup>2</sup>](#reference-2) detector simulation followed by COATJAVA<a name="citation-3"></a>[<sup>3</sup>](#reference-3) reconstruction |

The **uniform LUND creator** makes deliberately unphysical samples that cover configured momentum and angle ranges. The **physical LUND converter** preserves supported particles from existing event-generator output; it currently reads [GENIE](https://github.com/GENIE-MC/Generator) GST [ROOT](https://github.com/root-project/root) trees and does not run GENIE. Both paths use the same target geometry, LUND writer, file splitting, provenance, and completion rules where their meanings agree.

The workflows stop at reconstructed [HIPO](https://github.com/gavalian/hipo) output, which can be analyzed with [CLAS12ROOT](https://github.com/JeffersonLab/clas12root/tree/master). They do not generate physical interactions, calculate detector acceptance, skim reconstructed data, or perform physics analysis.

**For the legacy code:** see `legacy-code-archive` tag.

## Start here

The [code Wiki](Home) is the user and developer manual. Its [home page](Home) gives separate reading paths for running the software and extending it.

For a small uniform run on the ifarm, use the [`uniform-1e-5986MeV.conf`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/config/samples/uniform-lund-creation/uniform-1e-5986MeV.conf):

```tcsh
source run.csh \
    --workflow create-lund \
    --source uniform \
    --config config/samples/uniform-lund-creation/uniform-1e-5986MeV.conf \
    --events 100 \
    --output /path/to/quickstart-output
```

[`run.csh`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/run.csh) is designed for a disposable ifarm checkout: it discards tracked changes and removes untracked and ignored files, preserving only the checkout's `build/` tree, then updates from Git and builds when needed. Full workflow validation happens after this refresh. Commit and push valuable development work before running it, and keep sample output outside the checkout. Local developers should build with CMake and invoke the compiled executables directly.

After LUND creation succeeds, preview simulation submission with the run's `lundfiles/` directory:

```tcsh
source run.csh \
    --workflow submit \
    --lund-dir /path/to/quickstart-output/Uniform__1e__5986MeV/lundfiles
```

Preview is the default. Add `--execute` only after reviewing the resolved detector settings and output actions.

Useful entry points:

- [Quickstart](getting-started-quickstart)
- [Create LUND files](create-lund-overview)
- [Submit simulation](submit-simulation-overview)
- [Architecture](concepts-architecture)
- [Contributing](https://github.com/alons126/CLAS12-sample-generator/blob/dev/CONTRIBUTING.md)

The longer command collections under [`tutorials/`](https://github.com/alons126/CLAS12-sample-generator/tree/dev/tutorials) demonstrate every public option. Historical implementations are preserved in the `legacy-code-archive` tag and are not part of the current manual.

## References

<a name="reference-1"></a>**1.** V. D. Burkert et al., “The CLAS12 Spectrometer at Jefferson Laboratory,” *Nucl. Instrum. Meth. A* **959**, 163419 (2020). [doi:10.1016/j.nima.2020.163419](https://doi.org/10.1016/j.nima.2020.163419) [&#8617;](#citation-1)

<a name="reference-2"></a>**2.** M. Ungaro et al., “The CLAS12 Geant4 simulation,” *Nucl. Instrum. Meth. A* **959**, 163422 (2020). [doi:10.1016/j.nima.2020.163422](https://doi.org/10.1016/j.nima.2020.163422) [&#8617;](#citation-2)

<a name="reference-3"></a>**3.** V. Ziegler et al., “The CLAS12 software framework and event reconstruction,” *Nucl. Instrum. Meth. A* **959**, 163472 (2020). [doi:10.1016/j.nima.2020.163472](https://doi.org/10.1016/j.nima.2020.163472) [&#8617;](#citation-3)
