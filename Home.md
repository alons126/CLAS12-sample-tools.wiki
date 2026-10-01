> This page is generated from [docs/index.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/docs/index.md). Do not edit it directly; change the repository source and let automation publish the Wiki.

# CLAS12 sample generator documentation

This project prepares simulation samples for the e4ν collaboration using the CLAS12 spectrometer<a name="citation-1"></a>[<sup>1</sup>](#reference-1) simulation chain. It provides separate workflows for preparing truth-level particles and submitting detector simulation and reconstruction.

Neutrino oscillation experiments infer the incident neutrino energy from the particles measured after a neutrino interacts with a nucleus, so uncertainties in nuclear-interaction models can distort the reconstructed energy distribution. Electron beams instead provide a precise, known incident energy, while electron- and neutrino-nucleus scattering share the same nuclear ground state and many reaction and final-state effects. Electron-scattering data can therefore constrain the vector-current part of neutrino-interaction models and their energy-reconstruction performance<a name="citation-2"></a>[<sup>2</sup>](#reference-2)<a name="citation-3"></a>[<sup>3</sup>](#reference-3).

The first workflow creates [LUND files](https://gemc.jlab.org/gemc/html/documentation/generator/lund.html), used as the generated event input to CLAS12's simulation chain. The **uniform LUND creator** samples configured kinematics for detector-acceptance studies. These events are deliberately unphysical. The **physical LUND converter** copies supported truth-level particles from existing event-generator output; the current adapter reads [ROOT](https://github.com/root-project/root) trees in the [GENIE](https://github.com/GENIE-MC/Generator) GST format and does not run GENIE. Successful creation produces LUND files and a completion manifest.

The second workflow submits those LUND files to Slurm on Jefferson Lab's ifarm. Each task runs GEMC detector simulation<a name="citation-4"></a>[<sup>4</sup>](#reference-4), followed by CLAS12 reconstruction with COATJAVA<a name="citation-5"></a>[<sup>5</sup>](#reference-5). The result is reconstructed [HIPO](https://github.com/gavalian/hipo) data, which can be analyzed with [CLAS12ROOT](https://github.com/JeffersonLab/clas12root/tree/master).

The diagram summarizes the path from event preparation to reconstructed output. Creation and submission are separate user actions:

```mermaid
flowchart LR
    U["Uniform acceptance sampling"] --> L["LUND files"]
    P["Existing physical event-generator truth"] --> L
    L --> G["GEMC detector simulation"]
    G --> R["COATJAVA reconstruction"]
    R --> H["Reconstructed HIPO files"]
```


## Reading order

If you want to run the software:

1. [Dependencies and execution environments](getting-started-installation)
2. [Quickstart](getting-started-quickstart)
3. [Create LUND files](create-lund-overview), followed by either the [uniform](create-lund-uniform) or [physical](create-lund-physical) guide
4. [Submit simulation](submit-simulation-overview)
5. [Run directories and outputs](getting-started-outputs)

If you want to modify or extend the software:

1. [Architecture](concepts-architecture)
2. [Source and API map](development-source-reference)
3. [Data contract](concepts-lund-data-contract) and [sampling model](concepts-sampling-models)
4. [Contributing and validation](development-contributing)
5. [Adding another physical-input adapter](development-adding-event-generator), when relevant

Use the [workflow command examples](Workflow-Examples) as a copyable option inventory, not as a substitute for understanding the selected profile and output path.

## Scope

The repository currently implements LUND creation and ifarm simulation submission. Submission ends when Slurm accepts the jobs; users then follow their progress and inspect the output. Acceptance calculation, reconstructed-HIPO skimming, analysis-NTuple creation, and physics analysis are downstream work. Future implementations belong in separate peer workflows with their own input, output, and configuration contracts.

## References

<a name="reference-1"></a>**1.** V. D. Burkert et al., “The CLAS12 Spectrometer at Jefferson Laboratory,” *Nucl. Instrum. Meth. A* **959**, 163419 (2020). [doi:10.1016/j.nima.2020.163419](https://doi.org/10.1016/j.nima.2020.163419) [&#8617;](#citation-1)

<a name="reference-2"></a>**2.** A. Papadopoulou et al. (electrons for neutrinos Collaboration), “Inclusive Electron Scattering And The GENIE Neutrino Event Generator,” *Phys. Rev. D* **103**, 113003 (2021). [doi:10.1103/PhysRevD.103.113003](https://doi.org/10.1103/PhysRevD.103.113003) [&#8617;](#citation-2)

<a name="reference-3"></a>**3.** M. Khachatryan et al. (CLAS and e4ν Collaborations), “Electron-beam energy reconstruction for neutrino oscillation measurements,” *Nature* **599**, 565–570 (2021). [doi:10.1038/s41586-021-04046-5](https://doi.org/10.1038/s41586-021-04046-5) [&#8617;](#citation-3)

<a name="reference-4"></a>**4.** M. Ungaro et al., “The CLAS12 Geant4 simulation,” *Nucl. Instrum. Meth. A* **959**, 163422 (2020). [doi:10.1016/j.nima.2020.163422](https://doi.org/10.1016/j.nima.2020.163422) [&#8617;](#citation-4)

<a name="reference-5"></a>**5.** V. Ziegler et al., “The CLAS12 software framework and event reconstruction,” *Nucl. Instrum. Meth. A* **959**, 163472 (2020). [doi:10.1016/j.nima.2020.163472](https://doi.org/10.1016/j.nima.2020.163472) [&#8617;](#citation-5)
