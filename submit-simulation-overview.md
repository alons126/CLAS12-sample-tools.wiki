> This page is generated from [docs/submit-simulation/index.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/docs/submit-simulation/index.md). Do not edit it directly; change the repository source and let automation publish the Wiki.

# Submit GEMC and reconstruction jobs

The `submit` workflow turns an existing LUND run into one ifarm Slurm array per sample. Each task performs two stages:

1. GEMC transports the LUND particles through the CLAS12 detector and writes simulated HIPO.
2. COATJAVA reconstruction, invoked with `recon-util`, reads that file and writes reconstructed HIPO.

Submission does not create LUND files and does not run detector simulation in the login shell.

## Normal use

1. Prepare the [ifarm login environment](submit-simulation-ifarm-environment).
2. Pass a completed run's `lundfiles/` directory to the [submission guide](submit-simulation-guide).
3. Preview first. Review the resolved software, detector inputs, file selection, output actions, and `sbatch` command.
4. Add `--execute` when the preview is correct.
5. After the array finishes, inspect every task state and log and verify the HIPO output.

The completion manifest normally supplies truth metadata, prefix, file inventory, event counts, target variation, and beam energy. Command-line or submission-config values can select simulation policy, but they cannot silently relabel manifest truth.

Submission responsibility ends when `sbatch` accepts the array. An accepted job ID proves that Slurm received the request; it does not prove that GEMC or reconstruction later succeeded. The [full guide](submit-simulation-guide#verify-the-finished-array) defines the required operator checks.

The [examples](submit-simulation-examples) show common commands. The [worker reference](submit-simulation-worker-reference) is for maintainers of the GEMC/COATJAVA integration rather than routine users.
