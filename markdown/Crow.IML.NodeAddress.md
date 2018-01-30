Node address is a list of nodes from root to leaf defining a unique node 




**namespace**:  `Crow.IML`


#### Inheritance Hierarchy

- `List< Node >`
  - `NodeAddress`
    - [`NamedNodeAddress`](Crow.IML.NamedNodeAddress)
#### Syntax

```csharp
public class NodeAddress
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` NodeAddress (Node[] nodes)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `NodeType` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `bool Equals(object obj)` | __ |
| [[/images/method.jpg]] | `BindingDefinition GetBindingDef(string sourceMember, string expression)` | _get BindingDefinition from binding expression_ |
| [[/images/method.jpg]] | `int GetHashCode()` | __ |
| [[/images/method.jpg]] | `NodeAddress ResolveExpression(ref string expression)` | _Gets the node adress from binding expression starting from this node and return in expression remaining part_ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
