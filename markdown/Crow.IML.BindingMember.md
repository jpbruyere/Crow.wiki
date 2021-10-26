Binding expression parser. 


Valid tokens in binding expression:
* '../' => 1 level up in graphic tree
* './' or '/' => template root level
* '.Name1.Name2' current level properties
* 'name.prop' named descendant in graphic tree, search with 'FindByName' method of Widget



**namespace**:  `Crow.IML`


#### Inheritance Hierarchy

- `BindingMember`
#### Syntax

```csharp
public class BindingMember
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` BindingMember ()` | _Initializes a new instance of BindingMember._
| [[/images/method.jpg]] | ` BindingMember (string expression)` | _Initializes a new instance of BindingMember by parsing the string passed as argument_
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `IsCurrentNodeProperty` | _No level change and expression was '.name'_ |
| [[/images/property.jpg]] | `IsSingleName` | _no level change, and only a single name in Tokens[], that's dataSource member if property binding_ |
| [[/images/property.jpg]] | `IsTemplateBinding` | _Target the template's root node, expression was in the form './name[.name[...]]' or '/name[.name[...]]'_ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void emitGetProperty(ILGenerator il, System.Reflection.Emit.Label cancel)` | _Emit the MSIL instructions to get the target property of the binding expression_ |
| [[/images/method.jpg]] | `void emitGetTarget(ILGenerator il, System.Reflection.Emit.Label cancel, NodeAddress currentNode=null)` | _Emits the MSIL instructions to get the target of the binding expression_ |
| [[/images/method.jpg]] | `void emitSetProperty(ILGenerator il)` | _Emit the MSIL instructions to set the target property of the binding expression_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
