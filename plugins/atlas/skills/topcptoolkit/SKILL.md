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

| Block               | What it does                                        |
| ------------------- | --------------------------------------------------- |
| `CommonServices`    | Systematics service and systematics filtering       |
| `PileupReweighting` | Pileup reweighting (PRW) and lumicalc configuration |
| `EventCleaning`     | Primary-vertex selection, event cleaning, GRL       |
| `Electrons`         | Egamma calibration + ID/isolation working points    |
| `Muons`             | Muon calibration + ID/isolation working points      |
| `Jets`              | Jet calibration, JVT, b-tagging                     |
| `Photons`           | Photon calibration and identification               |
| `Taus`              | Tau calibration and identification                  |
| `MissingET`         | MET reconstruction (YAML block name `MissingET`)    |
| `OverlapRemoval`    | OR between object collections                       |
| `Trigger`           | Trigger decision + matching + scale factors         |
| `EventSelection`    | Event-level cuts and region definitions             |
| `Thinning`          | Reduce containers to objects passing a selection    |
| `Output`            | NTuple tree name, branches, and containers          |

## Canonical Patterns

### Install and run

Clone TCT from `https://gitlab.cern.ch/atlas/amg/software/TopCPToolkit`, check
out a release tag, set up AnalysisBase or AthAnalysis 25.2.x, and compile. Then
run over a text file listing the DAODs of **one** sample:

```bash
runTop_el.py -i inputs.txt -o output -t myConfigFolder         # YAML config
runTop_el.py -i inputs.txt -o output -t myConfigFolder -e 1000 --no-systematics  # quick test
runTop_el.py -i inputs.txt -o output -t myConfigFolder --particle --parton       # + truth levels
```

For the full build steps (including AthAnalysis), every CLI flag, and
`submitToGrid.py` fields, read `references/running.md`.

### Writing the config: start from upstream, not from memory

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

For an annotated skeleton showing how blocks wire together, the options valid on
every block (`skipOnData`, `skipOnMC`, `onlyForDSIDs`, `propertyOverrides`), and
`include:` merging, read `references/config-writing.md`.

### Customising: use HowToExtendTopCPToolkit first

Keep analysis-specific code out of the TCT checkout. The recommended route, even
for small additions such as one derived variable, is the
[HowToExtendTopCPToolkit](https://gitlab.cern.ch/atlas/amg/software/HowToExtendTopCPToolkit)
skeleton package, cloned under `source/` and registered in YAML with
`AddConfigBlocks`. For the step-by-step workflow, read
`references/customising.md`.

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
- **`running.md`** — Full build steps for AnalysisBase and AthAnalysis, the
  complete `runTop_el.py` flag table, and `submitToGrid.py` fields. Read when
  installing TCT, choosing CLI options, or submitting to the Grid.
- **`config-writing.md`** — Annotated YAML skeleton, options valid on every
  block, and `include:` merging. Read when writing a config from scratch.
- **`customising.md`** — HowToExtendTopCPToolkit workflow: algorithm, Python
  `ConfigBlock`, `AddConfigBlocks` / `addAlgConfigBlock` registration. Read when
  adding analysis-specific logic or ML inference.
- **`docs-page-map.md`** — Topic → URL map of the TCT documentation site
  (getting started, every `settings/` block page, tutorials, contributing). Read
  when you need the exact docs page for a block or task, so you can fetch it
  instead of answering from memory.
- **`troubleshooting.md`** — Common crash messages, warning floods,
  unexpected-output symptoms, AnalysisTop migration notes (including the
  `CustomEventSaver`/`AddConfigBlocks` equivalent), a worked uproot reading
  example, and debugging tips. Read when a TCT job crashes, prints unexpected
  warnings, or produces unexpected output.

## Docs

<https://topcptoolkit.docs.cern.ch/latest/>

Settings reference: <https://topcptoolkit.docs.cern.ch/latest/settings/>

Tutorials: <https://topcptoolkit.docs.cern.ch/latest/tutorials/setup/>
