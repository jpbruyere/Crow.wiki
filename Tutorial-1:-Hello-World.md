#### Introduction :

Crow is tested on linux with [Monodevelop](http://www.monodevelop.com/) and the latest [Mono](http://www.mono-project.com/) build (from GIT).
On Windows, it should work with Mono framework >= 4.0.

The full sources of those examples are available in the [GitHub repository](https://github.com/jpbruyere/Crow/tree/master/Tests).

#### First steps :
. First, create a new Empty C# project.

. Add [Crow.OpenTK NuGet package](https://www.nuget.org/packages/Crow.OpenTK). This will provide you with some basic rendering class for `OpenGL` (Texture, Vertex Array Object) as well as the `OpenTKGameWindow` class.
(_Note that this alpha release of Crow depends on a [pre-release version of OpenTK](https://www.nuget.org/packages/OpenTK.Next/1.2.2336.6514-pre), so, ensure pre-release packages are visible to your NuGet client when adding Crow to your project._)

. Derive the `OpenTKGameWindow` class, and add a static `Main` as the entry point of the program.
This class is a subclass of the normal OpenTK game window containing the Crow `Interface` object.
```csharp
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
#### Hello World Label.
At this point, you have a working Crow Application. To add your first Label, override the `OnLoad` Method:
```csharp
protected override void OnLoad (EventArgs e)
{
	base.OnLoad (e);
	CrowInterface.AddWidget(new Label("Hello World"));
```
#### OpenGL Drawing.
The first imortant thing for drawing with OpenGL behind the Crow widgets, is to `enable transparency` with [blending](https://www.opengl.org/wiki/Blending):

```csharp
	GL.Enable (EnableCap.Blend);
	GL.BlendFunc(BlendingFactorSrc.SrcAlpha, BlendingFactorDest.OneMinusSrcAlpha);
```
**Crow.OpenTK** use a basic shader to display a full screen quad. We will use this shader in our example to display a simple textured cube.

The full screen quad is an OpenGL [Vertex Array Object](https://www.opengl.org/wiki/Vertex_Specification). Lets use the `vaoMesh` helper class to build a basic cube `vao`:
```csharp
	cube = vaoMesh.CreateCube ();
```
We also need some texture on it, we will use a basic `Texture` class shiped with the nuget package:
```csharp
	Texture = new Texture ("image/textest.png");
```
Let's also define a simple projection to view our cube :

```csharp
	Matrix4 projection =
		Matrix4.CreatePerspectiveFieldOfView (
				MathHelper.PiOver4,
				ClientRectangle.Width / (float)ClientRectangle.Height, 1.0f, 10.0f);
	Matrix4 modelview = Matrix4.LookAt(new Vector3(5,5,5), Vector3.Zero, Vector3.UnitZ);
}
```
Finaly, to display the cube, we need to derive the `OnRender` Method and set the `MVP` matrix of the Crow shader with our projection:
```csharp
public override void OnRender (FrameEventArgs e)
{			
	base.OnRender (e);

	shader.SetMVP(modelview * projection);
	GL.BindTexture (TextureTarget.Texture2D, texture);
	cube.Render (BeginMode.Triangles);
	GL.BindTexture (TextureTarget.Texture2D, 0);
}
```
To have a better idea of the possibilities of Crow, you may load a `Window` widget instead of the simple Label:
```csharp
	CrowInterface.AddWidget(
		new Window () {
			Title = "Hello World",
			Width = 200,
			Height = 200
		}
	);
```


