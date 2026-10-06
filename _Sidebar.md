**[Home](Home)**

**User guide: preprocess your data**
- [Installation](Installation)
- [Platforms](Platforms) · Windows, macOS, Linux
- [Quick start](Quick-Start)
- [App overview](App-Overview)
- Tabs, in workflow order
  - [Copy](Copy-Tab) · copy and stitch sessions, by hand or on a schedule
  - [Project](Project-Tab) · acquisition, scan recordings
  - [Trials](Trials-Tab) · pair behavior trials
  - [Probe](Probe-Tab) · probe maps, rules, exclusions
  - [Artifacts](Artifacts-Tab) · detect, mark, common reference
  - [Sorting](Sorting-Tab) · Kilosort4, SpikeInterface sorters
  - [Signals](Signals-Tab) · LFP / MUA / SPIKE
  - [Spikes](Spikes-Tab) · threshold detection
  - [Export](Export-Tab) · toolbox formats, NWB, kCSD
  - [Analysis](Analysis-Tab) · run an analysis config as a step
  - [Diagram and Run](Run-and-Flow-Tabs)
  - [Visualize](Visualize-Tab) · traces
  - [Review](Review-Tab) · sorted units, quality
  - [Synthetic](Synthetic-Tab) · design test datasets
  - [Clean up](Clean-Up-Tab) · free disk space
- [Output files](Output-Files)
- [Kilosort4 notes](Kilosort4-Notes) · choosing `whitening_range`, `shank_spacing`
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)

**Analysis: look at the results**
- [Analysis app](Analysis-App)
- [Analysis configs](Analysis-Configs)
- [Analysis scripting](Analysis-Scripting)

**Scripting guide: build your own pipelines**
- [Scripting overview](Scripting-Overview)
- [Pipeline configs](Pipeline-Configs)
- [Running pipelines from scripts](Running-Pipelines-from-Scripts)
- [Working with datasets](Working-with-Datasets)
- [Loading outputs](Loading-Outputs)
- [Behavior and trial pairing](Behavior-and-Trial-Pairing)
- [Analysis toolbox exports](Analysis-Toolbox-Exports)
- [Custom recording formats](Custom-Recording-Formats)
- [Synthetic test data](Synthetic-Test-Data)

**Developer reference**
- [Architecture](Architecture)
- [Extending the pipeline](Extending-the-Pipeline)
- [Testing](Testing)
- [File formats](File-Formats)
- [Python drivers](Python-Drivers)
- API
  - [EphysDataset](API-EphysDataset)
  - [Readers](API-Readers)
  - [EphysProject](API-EphysProject)
  - [DatasetTracker](API-DatasetTracker)
  - [DatasetOutputs](API-DatasetOutputs)
  - [EphysPipelineConfig](API-EphysPipelineConfig)
  - [EphysPipeline](API-EphysPipeline)
  - [EphysPipelineScript](API-EphysPipelineScript)
  - [EphysPipelineApp](API-EphysPipelineApp)
  - [ChronuxDataset](API-ChronuxDataset)
  - [FieldTripExport](API-FieldTripExport)
  - [ProbeDesignerApp](API-ProbeDesignerApp)
  - [ChannelMapperApp](API-ChannelMapperApp)
    - [ChannelMap](API-ChannelMap)
    - [HardwareBank](API-HardwareBank)
  - [ManifestViewerApp](API-ManifestViewerApp)
  - [EphysTraceViewer](API-EphysTraceViewer)
    - [EphysTraceSource](API-EphysTraceSource)
    - [EphysTraceEnvelope](API-EphysTraceEnvelope)
  - [SyntheticDesign](API-SyntheticDesign)
  - [CopySchedule](API-CopySchedule)
  - [Functions](API-Functions)
  - Analysis
    - [EphysAnalysisConfig](API-EphysAnalysisConfig)
    - [EphysAnalysisRunner](API-EphysAnalysisRunner)
    - [EphysAnalysisScript](API-EphysAnalysisScript)
    - [EphysAnalysisApp](API-EphysAnalysisApp)
    - [Analysis functions](API-Analysis-Functions)
