> This page is generated from [docs/index.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/docs/index.md). Do not edit it directly; change the repository source and let automation publish the Wiki.

# CLAS12 sample generator documentation

This project prepares truth-level particle samples and sends them through the CLAS12<a name="citation-1"></a>[<sup>1</sup>](#reference-1) detector-simulation chain used by the e4ν collaboration. It makes the boundary between event preparation and detector processing explicit:

```mermaid
flowchart LR
    U["Uniform acceptance sampling"] --> L["LUND files"]
    P["Existing physical event-generator truth"] --> L
    L --> G["GEMC detector simulation"]
    G --> R["COATJAVA reconstruction"]
    R --> H["Reconstructed HIPO files"]
```

The **uniform LUND creator** samples configured kinematics for detector-acceptance studies. These events are deliberately unphysical. The **physical LUND converter** copies supported truth-level particles from an existing input; the current adapter reads [GENIE](https://github.com/GENIE-MC/Generator) GST [ROOT](https://github.com/root-project/root) trees and does not run GENIE. A successful creation run publishes a manifest that records its settings, provenance, event counts, and exact LUND file inventory.

The separate submission workflow consumes those LUND files on Jefferson Lab's ifarm. Each Slurm task runs GEMC<a name="citation-2"></a>[<sup>2</sup>](#reference-2), then runs CLAS12 reconstruction through COATJAVA's `recon-util` command.<a name="citation-3"></a>[<sup>3</sup>](#reference-3) The result is reconstructed [HIPO](https://github.com/gavalian/hipo) data, which can be analyzed with [CLAS12ROOT](https://github.com/JeffersonLab/clas12root/tree/master). The project hands the array to Slurm but does not monitor it to completion or perform that downstream analysis.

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

The repository currently implements only LUND creation and ifarm simulation submission. Acceptance calculation, reconstructed-HIPO skimming, analysis-NTuple creation, and physics analysis are downstream work. When one of those becomes implemented, it should enter the source tree as a peer workflow with its own input, output, and configuration contract.

The long-form Wiki is generated from this repository. Edit these source files, not the published Wiki. Internal development notes, publication planning, and historical comparisons are intentionally excluded.

## References

<a name="reference-1"></a>**1.** V. D. Burkert et al., “The CLAS12 Spectrometer at Jefferson Laboratory,” *Nucl. Instrum. Meth. A* **959**, 163419 (2020). [doi:10.1016/j.nima.2020.163419](https://doi.org/10.1016/j.nima.2020.163419) [&#8617;](#citation-1)

<a name="reference-2"></a>**2.** M. Ungaro et al., “The CLAS12 Geant4 simulation,” *Nucl. Instrum. Meth. A* **959**, 163422 (2020). [doi:10.1016/j.nima.2020.163422](https://doi.org/10.1016/j.nima.2020.163422) [&#8617;](#citation-2)

<a name="reference-3"></a>**3.** V. Ziegler et al., “The CLAS12 software framework and event reconstruction,” *Nucl. Instrum. Meth. A* **959**, 163472 (2020). [doi:10.1016/j.nima.2020.163472](https://doi.org/10.1016/j.nima.2020.163472) [&#8617;](#citation-3)
