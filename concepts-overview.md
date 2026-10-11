> This page is generated from [docs/concepts/index.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/docs/concepts/index.md). Do not edit it directly; change the repository source and let automation publish the Wiki.

# Concepts and contracts

These pages explain the design that the user guides rely on:

- [Terminology](concepts-terminology): workflow names, settings, automatic records, and campaign validation.
- [Architecture](concepts-architecture): workflow boundaries, control flow, and extension rules.
- [LUND data contract](concepts-lund-data-contract): in-memory records, serialized fields, splitting, and logs.
- [Sampling models](concepts-sampling-models): exact uniform distributions, correlations, and random streams.
- [External inputs](concepts-external-inputs): imported target geometry, detector files, and the Slurm worker script.

LUND files connect the two workflows: creation writes them, and the submitted GEMC jobs read them before COATJAVA reconstructs the detector output. Analysis of reconstructed events is outside both workflows.
