> This page is generated from [docs/create-lund/index.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/docs/create-lund/index.md). Edit the repository source; automated publishing replaces direct wiki edits.

# Create LUND files

The `create-lund` workflow has one common output contract and two event sources.

```mermaid
flowchart TD
    CLI[run.csh --workflow create-lund] --> SRC{--source}
    SRC -->|uniform| U[Sample configured kinematics]
    SRC -->|physical| P[Read existing generator truth]
    U --> E[Common Event and Particle records]
    P --> E
    E --> V[Sample one shared target vertex per event]
    V --> W[LundWriter serialization and splitting]
    W --> M[Completion manifest]
    W --> D{Source diagnostics}
    D -->|uniform| ROOT[ROOT plus rendered plots]
    D -->|physical| TEXT[Text summaries only]
```

## Choose a source

| Source | Use it for | Guide |
| --- | --- | --- |
| `uniform` | Deliberately unphysical acceptance samples | [Uniform samples](create-lund-uniform) |
| `physical` | Conversion of existing event-generator truth | [Physical conversion](create-lund-physical) |

Both sources share validated configuration, target sampling, particle records, LUND serialization, output naming, file splitting, provenance, and completion behavior where their semantics agree. They do not share event-content rules: uniform mode creates particles, while a physical adapter copies supported truth and must not invent missing kinematics.

## Pages in this section

- [Configuration reference](create-lund-configuration): all shared and source-specific settings.
- [Command examples](create-lund-examples): profiles, overrides, build controls, and physical provenance.
- [Uniform monitoring](create-lund-monitoring): ROOT objects and rendered products.
- [Sample profile inventory](Sample-Profiles): reviewed beam/channel configurations.
- [LUND data contract](concepts-lund-data-contract): serialized fields, splitting, and manifest schema.
- [Targets, seeds, and sampling](concepts-sampling-models): scientific definitions and reproducibility.

Creating LUND files never submits simulation. Continue with [Submit simulation](submit-simulation-overview) only after a run has a completed manifest.
