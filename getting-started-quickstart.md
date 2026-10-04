> This page is generated from [docs/getting-started/quickstart.md](https://github.com/alons126/CLAS12-sample-generator/blob/dev/docs/getting-started/quickstart.md). Do not edit it directly; change the repository source and let automation publish the Wiki.

# Quickstart

These examples use small event counts. Replace every `/path/to/...` value before running a command.

## Create uniform LUND files on ifarm

From a csh/tcsh login shell in the repository root, select the [`uniform-1e-5986MeV.conf`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/config/samples/uniform-lund-creation/uniform-1e-5986MeV.conf):

```tcsh
source run.csh \
    --workflow create-lund \
    --source uniform \
    --config config/samples/uniform-lund-creation/uniform-1e-5986MeV.conf \
    --events 100 \
    --output /path/to/quickstart-output
```

The final run directory is `/path/to/quickstart-output/Uniform__1e__5986MeV`. The uniform LUND creator prints that resolved path before replacing or writing it.

[`run.csh`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/run.csh) treats its ifarm checkout as disposable. A normal workflow run removes untracked and ignored files except the checkout's `build/` tree, discards tracked changes, pulls the configured upstream branch, and updates submodules. Commit and push valuable changes from a development checkout first, and keep production output outside that checkout.

## Run locally during development

After completing the [local build](getting-started-installation#choose-the-right-entry-point), invoke the application directly:

```bash
build/debug/apps/uniform-lund-creator \
    --config config/samples/uniform-lund-creation/uniform-1e-5986MeV.conf \
    --events 100 \
    --output runs/quickstart
```

To convert existing physical truth, select the [`genie-gst.conf`](https://github.com/alons126/CLAS12-sample-generator/blob/dev/config/samples/physical-lund-creation/genie-gst.conf):

```bash
build/debug/apps/event-generator-to-lund-converter \
    --config config/samples/physical-lund-creation/genie-gst.conf \
    --input '/path/to/gst*.root' \
    --events 100 \
    --output runs/quickstart
```

Quote the input pattern so ROOT, rather than the shell, receives it. This command converts existing GENIE GST truth; it does not run GENIE.

## Check completion

A successful run contains:

```text
RUN/lundfiles/lund-creation-monitoring/lund-creation-log.json
```

The manifest is written last. Partial LUND files without this manifest do not form a completed run and should not be submitted.

## Preview simulation submission

The 100-event uniform example creates one LUND file. Make the run available on storage visible from ifarm, then preview submission of all its files:

```tcsh
source run.csh \
    --workflow submit \
    --lund-dir /path/to/quickstart-output/Uniform__1e__5986MeV/lundfiles
```

Preview validates and reports the environment, detector inputs, output actions, and exact `sbatch` command. It does not call `sbatch`. Read the [submission guide](submit-simulation-guide) before adding `--execute`.

Next, read [outputs and path notation](getting-started-outputs), then follow the guide for your chosen LUND source from the [getting-started reading order](getting-started-overview).
