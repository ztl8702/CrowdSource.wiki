```

EntryDefinition
  Id
  string Name
  string DisplayName
  string Description
  Project Project
  List <FieldDefinition> Fields
  Map<string, PipelineDefinition> Pipelines

Entry
  Id
  string Metadata
  List<FieldCommit> Commits
  Map<StateDefinition, State>
  CurrentFields {}

FieldDefinition
  FieldType DataType
  string Name
  string DisplayName
  string Description
  List<PipelineDefinition> Formatters

FieldCommit
  Entry Entry
  Map<FieldDefinition, Object> FieldValues
  User CommitedBy
  DateTime CommitedAt

TaskDefinition
  Id
  string Name
  string DisplayName
  List<InputDefinition>
  List<OutputDefinition>
```