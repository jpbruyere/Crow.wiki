store binding source and target addresses and member names 




**namespace**:  `Crow.IML`


#### Inheritance Hierarchy

- `BindingDefinition`
  - [`EventBinding`](Crow.IML.EventBinding)
#### Syntax

```csharp
public class BindingDefinition
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` BindingDefinition (NodeAddress _sourceNA, string _sourceMember)` | __
| [[/images/method.jpg]] | ` BindingDefinition (NodeAddress _sourceNA, string _sourceMember, NodeAddress _targetNA, string _targetMember, string _targetName="", bool _twoWay=false)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `HasUnresolvedTargetName` | __ |
| [[/images/property.jpg]] | `IsDataSourceBinding` | __ |
| [[/images/property.jpg]] | `IsTemplateBinding` | __ |
| [[/images/property.jpg]] | `SourceMemberAddress` | __ |
| [[/images/property.jpg]] | `TargetMemberAddress` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void ResolveTargetName(NodeAddress newTargetNA)` | _replace the target node address with corresponding named node address, and clear the target name once resolved_ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
