In this tutorial, we will load widgets in our application using the [IML](interface-markup-language) declarative language.

####  Prerequisites
- [Hello world tutorial](hello-world)

#### The IML file creation
Create a new empty xml or text file called "test.crow". The **.crow** file extension is a convention, not mandatory.

The root element of a crow file may be any **GraphicObject** in the Crow namespace of the Crow.dll assembly or any exported class from the executing assembly derived from [`GraphicObject`](Crow.GraphicObject). Let's declare a [Window](Crow.Window):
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
Loading the resulting interface is done by calling:
```csharp
Load ("test.crow")
```
You may also embed your file as a resource and load it with the special prefix **'#'** appended to the resource id affected to our file:
```csharp
Load ("#Tests.test.crow");
```
(_Note that the default resource id prefixes the file name with the default namespace and the directory your file is in._)

[Source](../blob/master/Tests/Tutorials/T2_IML.cs)