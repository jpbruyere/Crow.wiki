Context while parsing IML, this will store what's needed only while parsing and not during instancing 




**namespace**:  `Crow.IML`


#### Inheritance Hierarchy

- `IMLContext`
#### Syntax

```csharp
public class IMLContext
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` IMLContext (Type rootType)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `CurrentNodeAddress` | __ |
| [[/images/property.jpg]] | `CurrentNodeType` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void emitCachedDelegateHandlerAddition(int index, EventInfo evt, NodeAddress address=null)` | _Emits cached delegate handler addition in the context of instantiator (ctx)_ |
| [[/images/method.jpg]] | `void emitHandlerMethodAddition(EventBinding bd)` | _Emits the handler method addition, done at end of parsing, Loc_0 is root node instance_ |
| [[/images/method.jpg]] | `void ResolveName(BindingDefinition bd)` | __ |
| [[/images/method.jpg]] | `void ResolveNamedTargets()` | __ |
| [[/images/method.jpg]] | `void StoreCurrentName(string name)` | __ |
| [[/images/method.jpg]] | `void StorePropertyBinding(NodeAddress origNA, string origMember, NodeAddress destNA, string destMember)` | __ |
| [[/images/method.jpg]] | `void StorePropertyBinding(BindingDefinition bindDef)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
