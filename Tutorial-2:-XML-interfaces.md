:construction: :construction: :construction: :construction:
#### Introduction
In this tutorial, we will create interface in XML.

First, create a new empty file called "test.crow". The **.crow** file extension is a convention, not mandatory.

The root element of a crow file may be any **GraphicObject** in the Crow namespace of the Crow.dll assembly or any exported class from the executing assembly. Let's had a basic window to our application:
```xml
<Window Height="400" Width="300" Title="My first Window">
```
In crow, there are two kinds of container:
- Container: accept a single child.
- Group: for multiple children.
Window is a container, so if we want to be able to had several controls, we have to set a group as its child:
```xml
<Window Height="400" Width="300" Title="My first Window">
    <VerticalStack>
```
By default, most of the controls will stretch into the parent. The default behavior is defined in the default **Style** for the widget located in the [Style directory](https://github.com/jpbruyere/Crow/tree/master/Styles) of Crow. But for usually vertically stacked object like **CheckBox** and **RadioButton**, the height is by default set to **Fit**.
You May change those default values by creating a **Style** folder in your application with files named `GraphicObject.style`.
The dimensions of the widgets may be proportional to the container.




Loading the resulting interface is done by calling:

```csharp
CrowInterface.LoadInterface ("ui/test.crow")
```