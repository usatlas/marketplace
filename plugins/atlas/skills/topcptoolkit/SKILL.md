---
name: topcptoolkit
description: >-
  Use when using TopCPToolkit (TCT) to produce ATLAS analysis NTuples from DAOD
  files: writing the analysis configuration as a YAML config or a Python
  analysis module (Electrons, Muons, Photons, Taus, Jets, MissingET,
  OverlapRemoval, Trigger, EventSelection, Thinning, Output blocks),
  understanding the single-TTree output format with systematic variations and
  object selection flags, installing and compiling TCT from source in
  AnalysisBase or AthAnalysis, running locally with runTop_el.py or on the Grid
  via submitToGrid.py, configuring detector-level and particle/parton-level
  analyses, extending TCT with custom algorithms or config blocks, or reading
  TCT NTuple output with uproot.
---

# TopCPToolkit

## Overview

TopCPToolkit (TCT) is an NTuple production framework for Run 2 and Run 3
analyses, developed by the Top WG for all of ATLAS. It is built around the
common CP algorithms in release 25 (AnalysisBase or AthAnalysis) and is the
successor to AnalysisTop.

```text
DAOD_PHYS / DAOD_PHYSLITE / dedicated DAODs (e.g. LLP1, JETM)
    ↓ TopCPToolkit (AnalysisBase or AthAnalysis 25.2.x, compiled from source)
output.root
  ├── reco              ← single TTree, all systematics per-event/object
  ├── CutBookkeeper_*   ← sum of weights per systematic
  ├── listOfSystematics ← histogram of systematic names
  └── metadata          ← data type, campaign, DSID
    ↓ uproot / FastFrames / coffea
Histograms → fit
```

The analysis is configured in one of two equivalent ways: a **YAML config**
(`-t`, a folder holding the files below) or a **Python analysis module** (`-a`)
that builds the config sequence with `makeConfig(...)` calls. Both drive the
same config blocks. TCT supports three analysis levels:

| Level    | YAML file       | Python method                    | CLI flag     | Description                      |
| -------- | --------------- | -------------------------------- | ------------ | -------------------------------- |
| Detector | `reco.yaml`     | `makeRecoConfiguration`          | (default)    | Calibrated objects + systematics |
| Particle | `particle.yaml` | `makeParticleLevelConfiguration` | `--particle` | Truth-level particle objects     |
| Parton   | `parton.yaml`   | `makeTruthConfiguration`         | `--parton`   | Parton history (e.g. ttbar)      |

For particle-level (`PL_*`) and parton-level blocks, available `PartonHistory`
values, and example `particle.yaml`/`parton.yaml` configs, see
`references/truth-configs.md`.

## When to Use

- Producing analysis-ready NTuples from `DAOD_PHYS`, `DAOD_PHYSLITE`, or
  dedicated derivations (e.g. `DAOD_LLP1`, `DAOD_JETM*`)
- Analyses requiring standard CP tool setup (jets, leptons, photons, MET,
  b-tagging, triggers, scale factors, pileup reweighting)
- Any ATLAS physics analysis, not only top: Exotics searches are among the
  largest user groups, alongside SM measurements
- CP and performance studies (e.g. flavour-tagging calibrations)
- Migrating from AnalysisTop — TCT is its release-25 successor
- When you want a supported, group-endorsed framework with centralised
  maintenance

## Key Concepts

### Single-TTree output with systematic variations

TCT writes a **single TTree** (`reco` by default) for all systematics. There are
no per-systematic TTrees. Instead, each systematically-varying branch carries a
`%SYS%` suffix that is resolved at runtime:

| Branch                                  | Type            | Notes                                                 |
| --------------------------------------- | --------------- | ----------------------------------------------------- |
| `jet_pt_NOSYS`                          | `vector<float>` | Nominal jet pT (MeV)                                  |
| `jet_pt_JET_JER_EffectiveNP_1__1up`     | `vector<float>` | JER variation                                         |
| `jet_select_baselineJvt_%SYS%`          | `vector<char>`  | Boolean selection flag per jet                        |
| `el_pt_%SYS%`                           | `vector<float>` | Electron pT (MeV)                                     |
| `mu_pt_%SYS%`                           | `vector<float>` | Muon pT (MeV)                                         |
| `met_met_%SYS%`                         | `float`         | MET (MeV)                                             |
| `weight_mc`                             | `float`         | MC × filter × k-factor                                |
| `weight_pileup_%SYS%`                   | `float`         | Pileup reweighting SF                                 |
| `weight_btagSF_GN2v01_Continuous_%SYS%` | `float`         | Combined b-tag SF (lowercase `btagSF`; WP per config) |

**Object selection flags** (`object_select_NAME_%SYS%`) are the key to working
with this format: objects with `select_NAME == 0` must be skipped when analysing
systematic `%SYS%`. Objects are **not** sorted by pT (sorting cannot be
preserved across systematics).

### YAML config blocks

The config is driven by a YAML file where each top-level key names a config
block. See
[Auto-generated settings docs](https://topcptoolkit.docs.cern.ch/latest/settings/).

Minimal required blocks: `CommonServices` and `Output`.

Key blocks and their typical YAML keys:

| Block            | What it does                                     |
| ---------------- | ------------------------------------------------ |
| `CommonServices` | Pileup reweighting, systematics service, GRL     |
| `Electrons`      | Egamma calibration + ID/isolation working points |
| `Muons`          | Muon calibration + ID/isolation working points   |
| `Jets`           | Jet calibration, JVT, b-tagging                  |
| `Photons`        | Photon calibration and identification            |
| `Taus`           | Tau calibration and identification               |
| `MissingET`      | MET reconstruction (YAML block name `MissingET`) |
| `OverlapRemoval` | OR between object collections                    |
| `Trigger`        | Trigger decision + matching + scale factors      |
| `EventSelection` | Event-level cuts and region definitions          |
| `Thinning`       | Reduce containers to objects passing a selection |
| `Output`         | NTuple tree name, branches, and containers       |

## Installation and Setup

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

## Running Locally

The entry point is `runTop_el.py` (available after compilation + setup):

```bash
cd run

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

## Writing the Config

### Start from upstream examples, not from memory

Block names, options, and defaults change between TCT releases. Build configs
from these sources, in this order:

1. The [settings reference](https://topcptoolkit.docs.cern.ch/latest/settings/)
   page for each block (auto-generated from the code, so the option names are
   exact for `/latest/`).
2. [`share/configs/CI_test_01/`](https://gitlab.cern.ch/atlas/amg/software/TopCPToolkit/-/tree/main/source/TopCPToolkit/share/configs/CI_test_01/)
   in the TCT repo. It runs in CI so it is always current, but it is a code
   test, **not** an analysis-ready config.
3. [TopCPToolkit_Examples](https://gitlab.cern.ch/atlas/amg/software/topcptoolkit_examples)
   (ATLAS-internal), which holds configs from real analyses.
4. The user's own checked-out tag (`source/TopCPToolkit/share/configs/`). When
   it differs from `/latest/` docs, it wins.

Quote option names from one of these sources. Do not invent block keys. For the
docs page covering each block or task, see `references/docs-page-map.md`.

### Skeleton

The minimal config needs `CommonServices` and `Output`. Each block is a list of
instances (or `{}` for defaults), and objects are wired together by
`Container.selection` strings:

```yaml
CommonServices: {}

Electrons:
  - containerName: "AnaElectrons"
    WorkingPoint:
      - selectionName: "tight"
        # identificationWP / isolationWP: see settings/electrons/
    PtEtaSelection:
      minPt: 27000.0 # MeV
      maxEta: 2.47

Jets:
  - containerName: "AnaJets"
    jetCollection: "AntiKt4EMPFlowJets" # AnalysisJets on PHYSLITE
    # JVT, FlavourTagging, ...: see settings/jets/

OverlapRemoval:
  - inputLabel: "preselectOR"
    outputLabel: "passesOR"
    jets: "AnaJets"
    electrons: "AnaElectrons.tight"

EventSelection:
  - electrons: "AnaElectrons.tight"
    jets: "AnaJets.passesOR"
    selectionName: "ejets"
    selectionCuts: |
      EL_N 27000 >= 1
      JET_N 25000 >= 4
      SAVE

Thinning:
  - containerName: "AnaJets"
    outputName: "OutJets"
    selectionName: "passesOR"

Output:
  treeName: "reco"
  containers:
    jet_: "OutJets"
    "": "EventInfo"
```

`include:` merges other YAML files (paths relative to
`TopCPToolkit/share/configs/`), and the current file wins on conflicts. Use it
to share common blocks between `reco.yaml` variants.

### Options available on every block

| Option              | Effect                                                           |
| ------------------- | ---------------------------------------------------------------- |
| `skipOnData`        | Do not configure the block on data                               |
| `skipOnMC`          | Do not configure the block on MC                                 |
| `onlyForDSIDs`      | List of DSIDs or regexes (e.g. `410.*`, `^(?!410)`) to run on    |
| `propertyOverrides` | Expert only: `{"algName.toolName.propertyName": value}` override |

For the full `selectionCuts` keyword reference (`EL_N`, `JET_N_BTAG`,
`GLOBALTRIGMATCH`, `IMPORT`, `SAVE`, etc.) and patterns for combining loose and
tight working points with `||` (e.g. for fake-lepton estimates), see
`references/event-selection-dsl.md`.

For a full worked example of reading the `reco` TTree with uproot — applying the
object selection flag, combining event weights, and normalising via
CutBookkeeper — see `references/troubleshooting.md`.

## Customising TCT

Keep analysis-specific code out of the TCT checkout. The recommended route is
the
[HowToExtendTopCPToolkit](https://gitlab.cern.ch/atlas/amg/software/HowToExtendTopCPToolkit)
skeleton package. Use it even for small additions, such as a single derived
variable. Clone it next to TCT under `source/` so both compile together, and
switching TCT versions stays trivial:

```bash
git clone https://gitlab.cern.ch/atlas/amg/software/HowToExtendTopCPToolkit.git \
    source/HowToExtendTopCPToolkit
```

Inside that package:

1. Write the algorithm (C++, a `CP::SysListHandle`-aware `EL::AnaAlgorithm`).
   Start from `Root/TutorialAlg.cxx` and
   `HowToExtendTopCPToolkit/TutorialAlg.h`.
2. Write a Python `ConfigBlock` that schedules it (start from
   `python/TutorialConfig.py`).
3. Register the block in YAML with `AddConfigBlocks` (no TCT changes needed):

```yaml
AddConfigBlocks:
  - modulePath: "MyPackage.MyAnalysisConfigModule"
    functionName: "MyAnalysisConfig"
    algName: "MyAnalysis"
    pos: "Output" # insert before Output, after calibration/OR

MyAnalysis:
  jets: "AnaJets.passesOR"
```

In a Python analysis module, use
`config.addAlgConfigBlock(algName=..., alg=..., pos="Output")` instead. Decorate
event-level results onto `EventInfo` so `Output` can write them. The
[write-an-algorithm tutorial](https://topcptoolkit.docs.cern.ch/latest/tutorials/write_algorithm/)
covers this end to end, including ONNX inference.

## Grid Submission

```bash
# After local setup (lsetup emi, voms-proxy-init, lsetup rucio, lsetup panda)
cd run
getExamples          # creates run/grid/ with submitToGrid.py and sample lists

# Edit submitToGrid.py, then:
python submitToGrid.py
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

## Gotchas

- **Units are MeV**: All pT, energy, and MET branches are in MeV. Divide by 1000
  before making GeV-scale histograms.
- **PHYSLITE vs PHYS collection names**: PHYSLITE uses `AnalysisJets`,
  `AnalysisElectrons`, `AnalysisMuons`; PHYS uses `AntiKt4EMPFlowJets`,
  `Electrons`, `Muons`. The `jetCollection` key in `Jets:` must match your
  input.
- **Single sample per job**: `inputs.txt` must contain files from a single DSID
  and MC campaign. Mixing DSIDs corrupts CutBookkeeper normalisation.
- **b-tagger naming**: The current default tagger in the `Jets.FlavourTagging`
  block is `GN2v01` with `btagWP: 'Continuous'` (`DL1dv01` is still selectable;
  `MV2c10` is retired). The b-tag selection decoration follows
  `ftag_select_TAGGER_WP_%SYS%`, and the SF weight branch is
  `weight_btagSF_TAGGER_WP_%SYS%` (lowercase `btagSF`), e.g.
  `weight_btagSF_GN2v01_Continuous_NOSYS`.
- **Output tree name**: Default is `reco`. Parton-level output uses `truth`.
  Check your config's `Output.treeName` if uproot cannot find the tree.
- **Version drift**: TCT tracks release 25, and block options and defaults
  change between tags. Check the user's checked-out tag and the
  [changelog](https://topcptoolkit.docs.cern.ch/latest/changelog/) before
  quoting an option or default. The docs front page lists known-bad TCT and
  AnalysisBase version ranges.
- **Contributing upstream**: TCT has an
  [AI policy](https://topcptoolkit.docs.cern.ch/latest/contributing/AI_policy/).
  AI-assisted merge requests must carry the `LLM-Assisted` label, have a
  human-written description, and be fully understood by the submitter. Keep them
  small and focused. Analysis-specific code belongs in a HowToExtendTopCPToolkit
  package, not in a TCT merge request.

For common crash messages, warning floods, debugging tips (including limiting
systematics to specific categories), AnalysisTop migration notes, and a worked
uproot reading example, see `references/troubleshooting.md`.

## Interop

- **FastFrames**: Preferred histogramming framework for TCT NTuples; reads the
  single-TTree format natively with RDataFrame. Use instead of `TTree::Draw`.
- **uproot / awkward**: Primary Python tools for reading TCT NTuples downstream.
- **coffea**: Can process TCT NTuples at scale with coffea processors.
- **Rucio / atlas-data-explorer**: Use to find DAOD containers before running
  TCT.
- **cabinetry / pyhf**: Statistical analysis on histograms produced from TCT
  NTuples.
- **Upstream agent skills**: The TCT repository ships its own developer skills
  under `.agents/skills/` (`add-algorithm`, `move-algorithm-athena`,
  `remove-algorithm`). Prefer them when changing TCT source itself.

## Docs

<https://topcptoolkit.docs.cern.ch/latest/>

Settings reference: <https://topcptoolkit.docs.cern.ch/latest/settings/>

Tutorials: <https://topcptoolkit.docs.cern.ch/latest/tutorials/setup/>

## Reference Files

For deeper detail beyond what this skill covers, read the reference files in
`references/`:

- **`event-selection-dsl.md`** — Full `selectionCuts` keyword table (`EL_N`,
  `JET_N_BTAG`, `GLOBALTRIGMATCH`, `IMPORT`, `SAVE`, etc.), subregion/`IMPORT`
  region patterns, per-region b-tag overrides, trigger-matching postfixes, and
  combining loose/tight working points with `||`. Read when writing or debugging
  an `EventSelection` block's `selectionCuts` DSL.
- **`truth-configs.md`** — Particle-level (`PL_*`) and parton-level config
  blocks, the full `PartonHistory` value table, example `particle.yaml`/
  `parton.yaml` configs, and `TtbarNNLO`/`TtbarHOC` reweighting. Read when
  configuring a particle- or parton-level analysis.
- **`docs-page-map.md`** — Topic → URL map of the TCT documentation site
  (getting started, every `settings/` block page, tutorials, contributing). Read
  when you need the exact docs page for a block or task, so you can fetch it
  instead of answering from memory.
- **`troubleshooting.md`** — Common crash messages, warning floods,
  unexpected-output symptoms, AnalysisTop migration notes (including the
  `CustomEventSaver`/`AddConfigBlocks` equivalent), a worked uproot reading
  example, and debugging tips. Read when a TCT job crashes, prints unexpected
  warnings, or produces unexpected output.
