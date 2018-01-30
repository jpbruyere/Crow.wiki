In this first tutorial, we will create a simple OpenTK application for displaying a Label.

####  Prerequisites
- basic knowledge of c#

#### The minimal application

First, create a new Empty C# project and add the [Crow.OpenTK NuGet package](https://www.nuget.org/packages/Crow.OpenTK).
The `CrowWindow` class derive from `OpenTKGameWindow`, so the minimal app is a lot like what it could be for OpenTK:

```csharp
namespace Tutorials
{
	class CrowTest : CrowWindow
	{
		public CrowTest ()
			: base(800, 600,"Crow Test with OpenTK"){}
		[STAThread]
		static void Main ()
		{
			CrowTest win = new CrowTest ();
			win.Run (30);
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


 