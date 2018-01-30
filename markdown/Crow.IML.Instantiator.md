Reflexion being very slow, the settings of the starting values for widgets are set by a dynamic method. This method is created on the first instacing and is recalled for further widget instancing. 


It includes:
* XML values setting
* Default values (appearing as attribute in C#) loading
* Styling

Instantiators are shared amongs interfaces. Their are stored with their path as key, and inlined template and itemtemplate are stored with a generated uuid 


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
| [[/images/method.jpg]] | ` Instantiator (string path)` | _Initializes a new instance of the Instantiator class._
| [[/images/method.jpg]] | ` Instantiator (Stream stream, string srcPath=null)` | _Initializes a new instance of the Instantiator class._
| [[/images/method.jpg]] | ` Instantiator (XmlReader itr)` | _Initializes a new instance of the Instantiator class with an already openned xml reader positionned on the start tag inside the itemTemplate_
| [[/images/method.jpg]] | ` Instantiator (Type _root, InstanciatorInvoker _loader)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `Instantiator CreateFromImlFragment(string fragment)` | _Create a new instantiator from IML fragment provided directely as a string_ |
| [[/images/method.jpg]] | `GraphicObject CreateInstance(Interface iface)` | _Creates a new instance of the GraphicObject compiled in the instantiator and bind it the an interface_ |
| [[/images/method.jpg]] | `T CreateInstance< T >(Interface iface)` | _Creates a new instance of T compiled in the instantiator and bind it the an interface_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
