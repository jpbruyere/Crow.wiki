This early tutorial assumes the os is linux and that you develop with [Monodevelop](http://www.monodevelop.com/).

## Introduction.
First, create a new Empty C# project.

Add [Crow.OpenTK NuGet package](https://www.nuget.org/packages/Crow.OpenTK). This will provide you with some basic rendering class for OpenGL (Texture, Vertex Array Object) as well as the **OpenTKGameWindow** class.
(_Note that this alpha release of Crow depends on a [pre-release version of OpenTK](https://www.nuget.org/packages/OpenTK.Next/1.2.2336.6514-pre), so, ensure pre-release packages are visible to your NuGet client when adding Crow to your project._)

Derive the **OpenTKGameWindow** class, and add a static **Main** as the entry point of the program.

This class is a subclass of the normal OpenTK game window containing the Crow **Interface** object.
```
namespace testCrowOTK
{
	class CrowTest : OpenTKGameWindow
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
## Hello World Label.
At this point, you have a working Crow Application. To add your first Label, override the OnLoad Method:
```
protected override void OnLoad (EventArgs e)
{
	base.OnLoad (e);
	CrowInterface.AddWidget(new Label("Hello World"));
}
```
## OpenGL Drawing.





