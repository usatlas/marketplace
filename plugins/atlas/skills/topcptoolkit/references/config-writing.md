# Writing a TCT YAML Config

Read this reference when writing a YAML config from scratch: it has an annotated
skeleton showing how blocks wire together, the options accepted by every block,
and how to merge YAML files with `include:`. Always confirm block options
against the settings docs for the user's TCT version.

## Contents

- [Skeleton](#skeleton)
- [Options available on every block](#options-available-on-every-block)

## Skeleton

The minimal config needs `CommonServices` and `Output`. Each block is a list of
instances (or `{}` for defaults), and objects are wired together by
`Container.selection` strings:

```yaml
CommonServices: {}

Electrons:
  - containerName: "AnaElectrons"
    WorkingPoint:
      - selectionName: "tight"
        identificationWP: "TightLH" # options: see settings/electrons/
        isolationWP: "Tight_VarRad"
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

## Options available on every block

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
