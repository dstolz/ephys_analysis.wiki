**[Home](Home)**

**Getting started**
- [Installation](Installation)
- [Platforms](Platforms) · Windows, macOS, Linux
- [Quick start](Quick-Start) · 15 minutes, no data needed
- [Lab database](Lab-Database) · optional: record and find files

---

**1 · Pipeline app** · process recordings

*Using the app*
- [Pipeline app guide](Pipeline-App-Guide) · start here
- [App overview](App-Overview)
- Tabs, in workflow order
  - [Copy](Copy-Tab) · sessions from the lab's storage
  - [Project](Project-Tab) · scan, tick, tags
  - [Trials](Trials-Tab) · pair behavior trials
  - [Probe](Probe-Tab) · probe maps, bad channels
  - [Artifacts](Artifacts-Tab) · detect, mark, reference
  - [Sorting](Sorting-Tab) · Kilosort4, SpikeInterface
  - [Signals](Signals-Tab) · LFP / MUA / SPIKE / AUX
  - [Spikes](Spikes-Tab) · threshold detection
  - [Export](Export-Tab) · NWB
  - [Analysis](Analysis-Tab) · figures as a step
  - [Diagram and Run](Run-and-Flow-Tabs)
  - [Review](Review-Tab) · sorted units, quality
  - [Visualize](Visualize-Tab) · traces
  - [Synthetic](Synthetic-Tab) · test datasets
  - [Clean up](Clean-Up-Tab) · free disk space
- [Output files](Output-Files)
- [Kilosort4 notes](Kilosort4-Notes)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)

*Writing scripts*
- [Scripting overview](Scripting-Overview) · start here
- [Pipeline configs](Pipeline-Configs)
- [Running pipelines from scripts](Running-Pipelines-from-Scripts)
- [Working with datasets](Working-with-Datasets)
- [Loading outputs](Loading-Outputs)
- [Behavior and trial pairing](Behavior-and-Trial-Pairing)
- [Custom recording formats](Custom-Recording-Formats)
- [Synthetic test data](Synthetic-Test-Data)
- [Files on disk](File-Formats)
- API
  - [EphysPipelineConfig](API-EphysPipelineConfig)
  - [EphysPipeline](API-EphysPipeline)
  - [EphysPipelineScript](API-EphysPipelineScript)
  - [PipelineDiagram](API-PipelineDiagram)
  - [EphysProject](API-EphysProject)
  - [EphysDataset](API-EphysDataset)
  - [Readers](API-Readers)
  - [DatasetOutputs](API-DatasetOutputs) · [SignalFilter](API-SignalFilter)
  - [DatasetTracker](API-DatasetTracker)
  - [OutputTransfer](API-OutputTransfer)
  - [RunLock](API-RunLock)
  - [CopySchedule](API-CopySchedule) · [SessionPrecompute](API-SessionPrecompute)
  - [LabBridge](API-LabBridge) · [LabCapture](API-LabCapture) · [LabLocator](API-LabLocator)
  - [TagSet](API-TagSet) · [TagDialog](API-TagDialog)
  - [DatasetVariables](API-DatasetVariables) · [VariableDialog](API-VariableDialog)
  - [SyntheticDesign](API-SyntheticDesign)
  - [EphysPipelineApp](API-EphysPipelineApp)
  - [ProbeDesignerApp](API-ProbeDesignerApp)
  - [ChannelMapperApp](API-ChannelMapperApp) · [ChannelMap](API-ChannelMap) · [HardwareBank](API-HardwareBank)
  - [ManifestViewerApp](API-ManifestViewerApp) · [ManifestText](API-ManifestText)
  - [EphysTraceViewer](API-EphysTraceViewer) · [EphysTraceSource](API-EphysTraceSource) · [EphysTraceEnvelope](API-EphysTraceEnvelope)
  - [Functions](API-Functions)

---

**2 · Analysis app** · figures and reports

*Using the app*
- [Analysis app guide](Analysis-App-Guide) · start here
- [Analysis app](Analysis-App) · every tab and control

*Writing scripts*
- [Analysis scripting](Analysis-Scripting) · start here
- [Analysis configs](Analysis-Configs)
- [Command line](Analysis-App-Command-Line) · change figures by typing
- API
  - [EphysAnalysisConfig](API-EphysAnalysisConfig)
  - [EphysAnalysisRunner](API-EphysAnalysisRunner)
  - [EphysAnalysisScript](API-EphysAnalysisScript)
  - [EphysFigGenApp](API-EphysFigGenApp) · [PlotConsole](API-PlotConsole)
  - [PlotDesign](API-PlotDesign) · [FigureTemplate](API-FigureTemplate)
  - [TrialDataExport](API-TrialDataExport) · [SignalFilter](API-SignalFilter)
  - [DatasetFavorites](API-DatasetFavorites) · [DatasetNotes](API-DatasetNotes)
  - [Analysis functions](API-Analysis-Functions)

---

**3 · Dataset browser** · data across recordings

*Using the window*
- [Dataset browser guide](Dataset-Browser-Guide) · start here
- [Dataset browser](Dataset-Browser) · every control

*Writing scripts*
- [Dataset browser scripting](Dataset-Browser-Scripting) · start here
- [Toolbox connectors](Analysis-Toolbox-Exports) · FieldTrip, Chronux, NWB, ...
- [neuroGLM](NeuroGLM-Connector)
- [mTRF-Toolbox](mTRF-Connector)
- [Current source density](CSD-Connectors) · iCSD, kCSD
- API
  - [DatasetBrowser](API-DatasetBrowser)
  - [DatasetRuns](API-DatasetRuns)
  - [ChronuxDataset](API-ChronuxDataset) · [FieldTripExport](API-FieldTripExport)
  - [NeuroGLMExport](API-NeuroGLMExport) · [mTRFExport](API-mTRFExport)
