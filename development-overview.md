> This page is generated from [docs/development/index.md](https://github.com/alons126/CLAS12-sample-generator/blob/main/docs/development/index.md). Do not edit it directly; change the repository source and let automation publish the Wiki.

# Development guide

Read these pages in this order when changing the code:

1. [Architecture](concepts-architecture)
2. [Source and API map](development-source-reference)
3. [LUND data contract and provenance](concepts-lund-data-contract)
4. [Sampling models and random numbers](concepts-sampling-models)
5. [External geometry and detector inputs](concepts-external-inputs)
6. [Contributing](development-contributing)
7. [Developer build reference](development-building)
8. [Scientific validation boundaries](development-validation)

Then use [adding a physical-input adapter](development-adding-event-generator) for that specific extension, or [Wiki publishing](development-wiki-publishing) when changing documentation and its publication. The [getting-started path](getting-started-overview) remains the operating guide; developer pages explain the implementation behind it.

Use [Preparing a publication PR](development-release-publication) to copy reviewed application files from `dev` onto `release-candidate` and open a PR into `main`.

When changing behavior, update the code, command-line help, profiles, tutorials, and Wiki source together. Readers should not have to guess which description matches the current program.
