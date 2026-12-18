# Customising TCT

Read this reference when adding analysis-specific logic to TCT (custom
variables, derived quantities, ML inference, new algorithms or config blocks),
or when porting an AnalysisTop `CustomEventSaver`.

## Contents

- [Recommended route: HowToExtendTopCPToolkit](#recommended-route-howtoextendtopcptoolkit)

## Recommended route: HowToExtendTopCPToolkit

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

In a Python analysis module
(`makeRecoConfiguration(flags, algSeq, configSeq, factory, ...)`), registering a
block does not schedule it. Either register it with the factory and then add it
to the sequence:

```python
from MyPackage.MyAnalysisConfigModule import MyAnalysisConfig

factory.addAlgConfigBlock(algName="MyAnalysis", alg=MyAnalysisConfig, pos="Output")
configSeq += factory.makeConfig("MyAnalysis")
configSeq.setOptionValue(".jets", "AnaJets.passesOR")
```

or instantiate the block and append it directly:

```python
cfg = MyAnalysisConfig()
cfg.setOptionValue("jets", "AnaJets.passesOR")
configSeq.append(cfg)
```

In both cases, add the block before the `Output` block is added to `configSeq`.
Decorate event-level results onto `EventInfo` so `Output` can write them. The
[write-an-algorithm tutorial](https://topcptoolkit.docs.cern.ch/latest/tutorials/write_algorithm/)
covers this end to end, including ONNX inference.
