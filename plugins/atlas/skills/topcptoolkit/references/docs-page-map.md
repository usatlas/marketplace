# TopCPToolkit Documentation Page Map

Read this reference when you need the exact TopCPToolkit docs page for a config
block, CLI option, or task, so you can fetch it and quote it instead of
answering from memory.

All paths are relative to a versioned base URL. Use the docs for the user's
checked-out TCT tag, `https://topcptoolkit.docs.cern.ch/<tag>/` (e.g.
`/v3.11.0/`), when that tag is listed in
<https://topcptoolkit.docs.cern.ch/versions.json>. Otherwise fall back to
<https://topcptoolkit.docs.cern.ch/latest/>. To refresh this map, fetch
`<base>sitemap.xml`.

## Contents

- [Getting started](#getting-started)
- [Settings (config blocks)](#settings-config-blocks)
- [Tutorials](#tutorials)
- [Contributing and project info](#contributing-and-project-info)

## Getting started

| Topic                                                    | Path                            |
| -------------------------------------------------------- | ------------------------------- |
| Front page: known issues, release notes, support         | (base URL)                      |
| Installation (AnalysisBase / AthAnalysis, build)         | `starting/installation/`        |
| Running locally: `runTop_el.py` options, cutflows        | `starting/running_local/`       |
| Grid submission                                          | `starting/running_grid/`        |
| Python analysis modules, YAML configs, `AddConfigBlocks` | `starting/analysis/`            |
| Multiple object selections                               | `starting/multiple_selections/` |
| Best practices                                           | `starting/best_practices/`      |
| FAQ                                                      | `faq/`                          |
| Changelog                                                | `changelog/`                    |

## Settings (config blocks)

Pages are auto-generated from the code, so option names here are exact for
`/latest/`. The index page lists the options available on every block
(`skipOnData`, `skipOnMC`, `onlyForDSIDs`, `propertyOverrides`).

| Block or topic                             | Path                        |
| ------------------------------------------ | --------------------------- |
| Settings index, per-block options          | `settings/`                 |
| Metadata-based autoconfiguration flags     | `settings/configflags/`     |
| Electrons                                  | `settings/electrons/`       |
| Muons                                      | `settings/muons/`           |
| Photons                                    | `settings/photons/`         |
| Jets (calibration, JVT, flavour tagging)   | `settings/jets/`            |
| Taus                                       | `settings/taus/`            |
| Tracks                                     | `settings/tracks/`          |
| Missing ET                                 | `settings/met/`             |
| Trigger                                    | `settings/trigger/`         |
| Overlap removal                            | `settings/overlap/`         |
| Object selection, thinning                 | `settings/objectselection/` |
| Event-level scale factors                  | `settings/scalefactors/`    |
| Event selection (`selectionCuts` DSL)      | `settings/eventselection/`  |
| Event reconstruction (KLFitter, SpaNet, …) | `settings/reconstruction/`  |
| Truth content (particle / parton level)    | `settings/truth/`           |
| Output ntuple                              | `settings/ntupling/`        |
| ONNX wrapper                               | `settings/onnxwrapper/`     |
| Other blocks and methods                   | `settings/others/`          |
| Experimental blocks                        | `settings/experimental/`    |

## Tutorials

| Topic                                         | Path                          |
| --------------------------------------------- | ----------------------------- |
| Tutorials index                               | `tutorials/`                  |
| Initial setup (incl. HowToExtendTopCPToolkit) | `tutorials/setup/`            |
| Your first config                             | `tutorials/write_config/`     |
| Your first algorithm (incl. ONNX)             | `tutorials/write_algorithm/`  |
| Understanding Grid jobs                       | `tutorials/submit_grid/`      |
| Machine learning                              | `tutorials/machine_learning/` |

## Contributing and project info

| Topic                                       | Path                                                                        |
| ------------------------------------------- | --------------------------------------------------------------------------- |
| Contributing, upstream agent skills         | `contributing/`                                                             |
| AI policy for AI-assisted merge requests    | `contributing/AI_policy/`                                                   |
| Reporting a bug / requesting a feature      | `contributing/reporting_bug/`, `contributing/requesting_feature/`           |
| Proposing an algorithm / improvement        | `contributing/proposing_algorithm/`, `contributing/suggesting_improvement/` |
| Deploying topology reconstructor algorithms | `contributing/deploying_reconstructor_algorithms/`                          |
