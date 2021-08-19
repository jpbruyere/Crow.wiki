The basic hello world for crow application.
- [Prerequisites](#prerequisites)
- [The minimal C.R.O.W. application](the-minimal-C.R.O.W.-application)

##  Prerequisites
- basic knowledge of c#
- correct installation of crow and required native libraries.

## The minimal C.R.O.W. application

The [**Interface**](Crow.Interface) class is the crow application base class, it controls inputs (keyboard, mouse, ....) and rendering. This class is thread safe, so that a single application may use multiple Interfaces. It uses the IDisposable pattern.

```csharp
using (Interface app = new Interface ()) {
	app.Run ();
}
```

When instance, the rendering thread is created and live until the Interface is disposed. 

First, create a new Empty C# project and add the [Crow.OpenTK NuGet package](https://www.nuget.org/packages/Crow.OpenTK).
The `CrowWindow` class derive from `OpenTKGameWindow`, so the minimal app is a lot like what it could be for OpenTK:

```csharp
namespace Tutorials
{
	class HelloWorld : Interface
	{
		static void Main (string[] args) {
			using (Interface app = new Interface ()) {
				app.Initialized += (sender, e) => (sender as Interface).Load ("#HelloWorld.helloworld.crow").DataSource = sender;
				app.Run ();
			}
		}
	}
}
```
#### Display a simple text
At this point, you have a working Crow Application. To add your first Label, override the `OnLoad` Method of the `CrowWindow`:
```csharp
protected override void OnLoad (EventArgs e)
{
    base.OnLoad (e);
    AddWidget (new Label (CurrentInterface) { Text = "Hello World" });
}
```
When instantiating new widgets from code, you **must** provide the [**Interface**](Crow.Interface) to bind to. Crow allows multiple threaded interfaces inside a single application, a default one is created for convenience and is accessible through the `CurrentInterface` property of the `CrowWindow`.

That's it, now run the program.

[Source](../blob/master/Tests/Tutorials/T1_HelloWorld.cs)


 