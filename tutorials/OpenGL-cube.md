
####  Prerequisites
- basic knowledge [OpenGL](https://www.opengl.org/)
- [Hello world tutorial](hello-world)

#### Setting up OpenGL
The first important thing for drawing with OpenGL behind the Crow widgets, is to `enable transparency` with [blending](https://www.opengl.org/wiki/Blending):

```csharp
GL.Enable (EnableCap.Blend);
GL.BlendFunc(BlendingFactorSrc.SrcAlpha, BlendingFactorDest.OneMinusSrcAlpha);
```
**Crow.OpenTK** use a basic shader to display a full screen quad. We will use this shader in our example to display a simple textured cube.

The full screen quad is an OpenGL [Vertex Array Object](https://www.opengl.org/wiki/Vertex_Specification). Lets use the `vaoMesh` helper class to build a basic cube `vao`:
```csharp
	cube = vaoMesh.CreateCube ();
```
We also need some texture on it, we will use the `Texture` class shiped with the Crow nuget package:
```csharp
	Texture = new Texture ("image/textest.png");
```
As in every GL application, now we need some matrices to project things on screen, so let's define a simple projection to view our cube :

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
Finaly, Ensure you load some crow widget:
```csharp
protected override void OnLoad (EventArgs e)
{
	base.OnLoad (e);
	AddWidget(
		new Window (this.CurrentInterface) {
			Title = "HellOtk",
			Width = 200,
			Height = 200
		}
	);
```

[Source](../blob/master/Tests/Tutorials/T3_OpenGLCube.cs)


