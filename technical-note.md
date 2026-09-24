> This page is generated from [docs/technical-note.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/docs/technical-note.md). Edit the repository source; automated publishing replaces direct wiki edits.

# CLAS12 sample generation: technical-note outline

**Document status:** maintained software/methods reference, structured for later assembly into a technical note. The implementation and archived reference sources are the authority for the conventions described here. Local validation establishes generator and command compatibility; it does not establish detector-level acceptance equivalence.

## Abstract

The software prepares CLAS12 simulation inputs through uniform particle sampling or conversion of existing GENIE GST events. Both routes use common event records, target geometry, LUND serialization, and run manifests. A small sourced bridge invokes Python setup with the preloaded GEMC environment and submits Slurm arrays whose protected payload runs GEMC and reconstruction. Legacy-compatible output is tested against external reference implementations. Production uniform sampling balances momentum and inverse-momentum coverage for 1e electrons and charged hadrons, while neutrons cover zero to beam momentum; hadron region selects the documented FD or CD flat-theta window.

## Reading and assembly order

| Section | Material | Purpose |
| --- | --- | --- |
| 1. Scope and terminology | [Newcomer guide](Home) | Physical samples, acceptance samples, GST, LUND, HIPO |
| 2. Provenance and legacy workflows | [Launch-chain reference](legacy-workflows) | Exact old entry points, selections, configuration mappings |
| 3. Software architecture | [Architecture](architecture), [source reference](code-reference) | Modules, data flow, APIs, ownership, build dependencies |
| 4. Generation methods | [Sampling models](sampling-models), [uniform guide](uniform-samples) | Equations, support, RNG streams, trigger electron |
| 5. Physical-event conversion | [GENIE guide](genie-to-lund-conversion) | GST schema, process/species selection, splitting |
| 6. Geometry and configuration | [Configuration reference](configuration), [external inputs](external-inputs) | Target positions, beam/metadata choices, validation |
| 7. Data products and provenance | [Data contracts](data-contracts), [diagnostics](diagnostics) | Field definitions, mass conventions, histograms, manifests |
| 8. Detector processing | [Simulation and Slurm](gemc-reconstruction-batch-submission) | Runtime environment, filenames, arguments, failure handling |
| 9. Verification and limitations | [Validation matrix](validation) | Byte/bin/command comparisons, distribution checks, known differences |
| Appendices | [Build guide](building), [SSH workflow](ssh-workflow), [migration](migration) | Reproducible build/run recipes and compatibility options |

## Boundaries and assumptions

- The repository converts GENIE output; it does not produce GENIE interactions or compute cross sections.
- Uniform electron–hadron events are artificial acceptance probes. The trigger electron and hadron need not satisfy exclusive scattering energy/momentum conservation.
- Hadron theta and phi are always uniform inside the configured detector window for acceptance-map coverage.
- GENIE header field 10 retains a process code, not a physical event weight.
- Compatibility requires matching beam energy, geometry, A/Z, seeds, selected mode and file settings. The archived launch scripts contain independent manual selections; they must not be assumed to describe one consistent campaign.
- LUND precision, target-source masses, neutral-pion handling, and the physical-input cutoff are explicit in the data/validation chapters.

## Material still needed for a publication

Record the production source revision, ROOT/compiler/GEMC/reconstruction versions, loaded modules, detector-card and reconstruction-YAML hashes, geometry databases, simulation RNG settings, campaign manifest and input dataset provenance. Add reconstructed acceptance plots and statistical comparisons from the intended server environment. The local tests in this repository do not supply those detector results.

The [diagnostics chapter](diagnostics) describes available plots and their quantities. For exported publication figures, choose axis ranges and labels appropriate to the campaign and retain the underlying ROOT histograms.
