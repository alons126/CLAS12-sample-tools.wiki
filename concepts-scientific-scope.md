> This page is generated from [docs/concepts/scientific-scope.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/docs/concepts/scientific-scope.md). Edit the repository source; automated publishing replaces direct wiki edits.

# CLAS12 sample generation: technical-note outline

**Document status:** maintained software/methods reference, structured for later assembly into a technical note. The implementation and archived reference sources are the authority for the conventions described here. Local validation establishes generator and command compatibility; it does not establish detector-level acceptance equivalence.

## Abstract

The software prepares CLAS12 simulation inputs through uniform particle sampling or conversion of existing GENIE GST events. Both routes use common event records, target geometry, LUND serialization, and run manifests. A small sourced bridge invokes Python setup with the login shell's CLAS12/COATJAVA environment, loads and verifies the selected GEMC module in a child environment, and submits Slurm arrays whose external payload runs GEMC and reconstruction. Legacy-compatible output is tested against external reference implementations. Production uniform sampling balances momentum and inverse-momentum coverage for 1e electrons and charged hadrons, while neutrons cover zero to beam momentum; hadron region selects the documented FD or CD flat-theta window.

## Reading and assembly order

| Section | Material | Purpose |
| --- | --- | --- |
| 1. Scope and terminology | [Newcomer guide](Home) | Physical samples, acceptance samples, GST, LUND, HIPO |
| 2. Provenance and legacy workflows | [Launch-chain reference](history-legacy-workflows) | Exact old entry points, selections, configuration mappings |
| 3. Software architecture | [Architecture](concepts-architecture), [source reference](development-source-reference) | Modules, data flow, APIs, ownership, build dependencies |
| 4. Generation methods | [Sampling models](concepts-sampling-models), [uniform guide](create-lund-uniform) | Equations, support, RNG streams, trigger electron |
| 5. Physical-event conversion | [GENIE guide](create-lund-physical) | GST schema, process/species selection, splitting |
| 6. Geometry and configuration | [Configuration reference](create-lund-configuration), [external inputs](concepts-external-inputs) | Target positions, beam/metadata choices, validation |
| 7. Data products and provenance | [Data contracts](concepts-lund-data-contract), [diagnostics](create-lund-monitoring) | Field definitions, mass conventions, histograms, manifests |
| 8. Detector processing | [Simulation and Slurm](submit-simulation-guide) | Runtime environment, filenames, arguments, failure handling |
| 9. Verification and limitations | [Scientific validation boundaries](development-validation) | Intentional behavior, production evidence, and known limits |
| Appendices | [Build guide](getting-started-installation), [SSH workflow](submit-simulation-ifarm-environment), [migration](history-migration) | Reproducible build/run recipes and compatibility options |

## Boundaries and assumptions

- The repository converts GENIE output; it does not produce GENIE interactions or compute cross sections.
- Uniform electron–hadron events are artificial acceptance probes. The trigger electron and hadron need not satisfy exclusive scattering energy/momentum conservation.
- Hadron theta and phi are always uniform inside the configured detector window for acceptance-map coverage.
- GENIE header field 10 retains a process code, not a physical event weight.
- Compatibility requires matching beam energy, geometry, A/Z, seeds, selected mode and file settings. The archived launch scripts contain independent manual selections; they must not be assumed to describe one consistent campaign.
- LUND precision, target-source masses, neutral-pion handling, and the physical-input cutoff are explicit in the data/validation chapters.

## Material still needed for a publication

Record the production source revision, ROOT/compiler/GEMC/reconstruction versions, loaded modules, detector-card and reconstruction-YAML hashes, geometry databases, simulation RNG settings, campaign manifest and input dataset provenance. Add reconstructed acceptance plots and statistical comparisons from the intended server environment; local development checks cannot supply those detector results.

The [diagnostics chapter](create-lund-monitoring) describes available plots and their quantities. For exported publication figures, choose axis ranges and labels appropriate to the campaign and retain the underlying ROOT histograms.
