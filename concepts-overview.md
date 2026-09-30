> This page is generated from [docs/concepts/index.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/docs/concepts/index.md). Do not edit it directly; change the repository source and let automation publish the Wiki.

# Concepts and data contracts

This section explains why the workflows behave as documented. It is reference material, not a prerequisite for the quickstart.

- [Architecture](concepts-architecture): components, targets, and call chains.
- [Sampling models](concepts-sampling-models): uniform distributions, correlations, and random streams.
- [LUND data contract](concepts-lund-data-contract): header/particle fields, precision, splitting, and manifests.
- [External inputs](concepts-external-inputs): external target geometry and detector resources.
- [Scientific scope](concepts-scientific-scope): assumptions, boundaries, and technical-note assembly.

The central boundary is LUND: creation produces truth-level particle records; submission sends those records through GEMC/Geant4 detector transport and CLAS12 reconstruction. Acceptance extraction and physics analysis remain downstream.
