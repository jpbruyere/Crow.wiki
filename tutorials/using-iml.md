In this tutorial, we will load widgets in our application using the [IML](interface-markup-language) declarative language.

### The IML file creation
IML files are made of regular XML. Create a new empty file called `test.crow`. The **.crow** file extension is a convention, not mandatory.

The root element of a crow file may be any object derived from the [Widget](Crow.Widget) class. Let's start declaring a simple [Window](Crow.Window):
```xml
<Window Height="400" Width="50%" Caption="My first Window"/>
```
In crow, there are two kinds of container:

- [Container](Crow.Container): accept a single child.
- [Group](Crow.Group): for multiple children.

The [Window](Crow.Window) class is a container so you may had a single child to it:
```xml
<Window Height="400" Width="50%" Caption="My first Window">
  <Label Text="Hello World"/>
</Window>
```
The [Interface](Crow.Interface) class has several method to load IML files or iml fragments (simple iml string not contained in a file).
Loading the resulting interface is done by calling:
```csharp
Load ("test.crow")
```
You may also embed your file as a resource and load it with the special prefix **'#'** appended to the resource id. All the embedded resources in **crow** may also be accessed with this prefix (**#**)
```csharp
Load ("#Tests.test.crow");
```
Note that the default resource id prefixes the file name with the default namespace and the directory your file is in. You may change this default behaviour by providing a `LogicalName` in you `.csproj` file:
```xml
<EmbeddedResource Include="ui\*.*">
  <LogicalName>ui.%(Filename)%(Extension)</LogicalName>
</EmbeddedResource>
```
You may also load IML without actualy creating a file using the `LoadIMLFragment` method of the Interface class.

```csharp
LoadIMLFragment (@"<Label Text='Hello World'/>")
```
