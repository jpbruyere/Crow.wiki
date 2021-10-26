Reflection being very slow, the settings of the starting values for widgets are set by a dynamic method. This method is created on the first instacing and is recalled for further widget instancing. 


It includes:
* XML values setting
* Default values (appearing as attribute in C#) loading
* Styling

Their are stored in the Interface with their path as key, and inlined template and itemtemplate are stored with a generated uuid


**namespace**:  `Crow.IML`


#### Inheritance Hierarchy

- `Instantiator`
  - [`ItemTemplate`](Crow.ItemTemplate)
#### Syntax

```csharp
public class Instantiator
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Instantiator (Interface _iface, string path)` | _Initializes a new instance of the Instantiator class._
| [[/images/method.jpg]] | ` Instantiator (Interface _iface, Stream stream, string srcPath=null)` | _Initializes a new instance of the Instantiator class._
| [[/images/method.jpg]] | ` Instantiator (Interface _iface, XmlReader itr)` | _Initializes a new instance of the Instantiator class with an already openned xml reader positionned on the start tag inside the itemTemplate_
| [[/images/method.jpg]] | ` Instantiator (Interface _iface, Type _root, InstanciatorInvoker _loader)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `Instantiator CreateFromImlFragment(Interface _iface, string fragment)` | _Create a new instantiator from IML fragment provided directely as a string_ |
| [[/images/method.jpg]] | `Widget CreateInstance()` | _Creates a new instance of the Widget compiled in the instantiator_ |
| [[/images/method.jpg]] | `T CreateInstance< T >()` | _Creates a new instance of T compiled in the instantiator and bind it the an interface_ |
| [[/images/method.jpg]] | `Delegate emitDataSourceBindings(PropertyInfo piSource, BindingDefinition bindingDef)` | _create the valuechanged handler and the datasourcechanged handler and return the DataSourceChange delegate_ |
| [[/images/method.jpg]] | `Type GetWidgetTypeFromName(string typeName)` | _search for graphic object type in crow assembly, if not found, search for type independently of namespace in all the loaded assemblies_ |
| [[/images/method.jpg]] | `string[]> loadItemTemplatesFromTemplatedGroupProperty(Interface iface, string itemTemplatePath)` | __ |
| [[/images/method.jpg]] | `string[]> loadItemTemplatesFromTemplatedGroupProperty(Interface iface, Stream stream, string itemTemplatePath=null)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
