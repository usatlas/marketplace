# Installing, Running, and Grid Submission

Read this reference when installing or compiling TopCPToolkit, choosing
`runTop_el.py` command-line options, or submitting a TCT production to the Grid.

## Contents

- [Installation and setup](#installation-and-setup)
- [Running locally](#running-locally)
- [Grid submission](#grid-submission)

## Installation and setup

```bash
# Get the code
git clone https://gitlab.cern.ch/atlas/amg/software/TopCPToolkit.git
cd TopCPToolkit
mkdir -p build run

# Check out a stable release tag (recommended)
git fetch -a
git checkout tags/vX.Y.Z -b myanalysis

# Set up the software environment (on lxplus / CVMFS)
setupATLAS
cd build
asetup AnalysisBase,25.2.X

# Compile
cmake ../source
make -j4
source */setup.sh
```

For AthAnalysis, replace the `asetup`/`cmake`/`make` steps with
`acmSetup AthAnalysis,25.2.X` and `acm compile`, then `source */setup.sh`.
`runTop_el.py` exists in both flavours. Check the
[installation page](https://topcptoolkit.docs.cern.ch/latest/starting/installation/)
and the TCT front page for the recommended release, because known-bad release
ranges are announced there.

## Running locally

The entry point is `runTop_el.py` (available after compilation + setup):

```bash
cd ../run   # from build/; skip if already in run/

# Minimal run (detector-level, all systematics)
runTop_el.py -i inputs.txt -o output

# Quick test: 10000 events, no systematics
runTop_el.py -i inputs.txt -o output -e 10000 --no-systematics

# Run a YAML config from the tutorial folder
runTop_el.py -i inputs.txt -o output -t exampleTtbarLjets

# Detector + particle + parton level with a custom package
runTop_el.py -i inputs.txt -o output --particle --parton \
    -p MyAnalysisPackage -a MyCustomAnalysis
```

`inputs.txt` is a plain text file with one input DAOD path per line. The run
must cover a **single sample** (one DSID/campaign per job).

Key CLI options:

| Flag                        | Default                                        | Purpose                                |
| --------------------------- | ---------------------------------------------- | -------------------------------------- |
| `-i`                        | required                                       | Text file with input DAOD paths        |
| `-o`                        | required                                       | Output directory name                  |
| `-t` / `--text-config`      | None                                           | YAML config folder name                |
| `-a` / `--analysis`         | `TopCPToolkit.TtbarCPalgoConfigBlocksAnalysis` | Python analysis module                 |
| `-p` / `--analysis-package` | `TopCPToolkit/configs`                         | Package/path for `-t` or `-a`          |
| `-e` / `--max-events`       | -1                                             | Max events (for testing)               |
| `--no-systematics`          | False                                          | Skip systematic variations             |
| `--no-filter`               | False                                          | Save all events (keep filter decision) |
| `--particle`                | False                                          | Enable particle-level analysis         |
| `--parton`                  | False                                          | Enable parton-level analysis           |

## Grid submission

```bash
# After local setup (lsetup emi, voms-proxy-init, lsetup rucio, lsetup panda)
cd ../run            # from build/; skip if already in run/
getExamples          # creates run/grid/ with submitToGrid.py and sample lists

# Edit grid/submitToGrid.py, then run it from run/:
python grid/submitToGrid.py
```

Key fields in `submitToGrid.py`:

| Field          | Purpose                                         |
| -------------- | ----------------------------------------------- |
| `code`         | The `runTop_el.py` command (without `-o`)       |
| `gridUsername` | Grid certificate username                       |
| `suffix`       | Tag appended to output container names          |
| `noSubmit`     | `True` to dry-run and check prun commands first |
| `names`        | List of sample names to process                 |
| `otherOptions` | Extra `prun` flags (e.g. `--nFilesPerJob 3`)    |
