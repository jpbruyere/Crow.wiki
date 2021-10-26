



**namespace**:  `Crow.Drawing`


#### Inheritance Hierarchy

- `Surface`
  - [`DRMSurface`](Crow.Drawing.DRMSurface)
  - [`DirectFBSurface`](Crow.Drawing.DirectFBSurface)
  - [`GLSurface`](Crow.Drawing.GLSurface)
  - [`GlitzSurface`](Crow.Drawing.GlitzSurface)
  - [`ImageSurface`](Crow.Drawing.ImageSurface)
  - [`PSSurface`](Crow.Drawing.PSSurface)
  - [`PdfSurface`](Crow.Drawing.PdfSurface)
  - [`SvgSurface`](Crow.Drawing.SvgSurface)
  - [`Win32Surface`](Crow.Drawing.Win32Surface)
  - [`XcbSurface`](Crow.Drawing.XcbSurface)
  - [`XlibSurface`](Crow.Drawing.XlibSurface)
#### Syntax

```csharp
public class Surface
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Surface (Device device, int width, int height)` | __
| [[/images/method.jpg]] | ` Surface (Device device, Span< byte > data, int width, int heigth)` | __
| [[/images/method.jpg]] | ` Surface (Device device, string imgPath)` | __
| [[/images/method.jpg]] | ` Surface (Device device, IntPtr surfHandle)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Content` | __ |
| [[/images/property.jpg]] | `DeviceOffset` | __ |
| [[/images/property.jpg]] | `Handle` | __ |
| [[/images/property.jpg]] | `Height` | __ |
| [[/images/property.jpg]] | `Height` | __ |
| [[/images/property.jpg]] | `Pointer` | __ |
| [[/images/property.jpg]] | `ReferenceCount` | __ |
| [[/images/property.jpg]] | `Status` | __ |
| [[/images/property.jpg]] | `SurfaceType` | __ |
| [[/images/property.jpg]] | `VkImage` | __ |
| [[/images/property.jpg]] | `Width` | __ |
| [[/images/property.jpg]] | `Width` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddReference()` | __ |
| [[/images/method.jpg]] | `void Clear()` | __ |
| [[/images/method.jpg]] | `Surface CreateForImage(ref byte[] data, Format format, int width, int height, int stride)` | __ |
| [[/images/method.jpg]] | `Surface CreateForImage(Format format, int width, int height)` | __ |
| [[/images/method.jpg]] | `Surface CreateSimilar(Content content, int width, int height)` | __ |
| [[/images/method.jpg]] | `void Destroy()` | __ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `Status Finish()` | __ |
| [[/images/method.jpg]] | `void Flush()` | __ |
| [[/images/method.jpg]] | `void Flush()` | __ |
| [[/images/method.jpg]] | `Surface Lookup(IntPtr surface, bool owned)` | __ |
| [[/images/method.jpg]] | `void MarkDirty()` | __ |
| [[/images/method.jpg]] | `void MarkDirty(Crow.Rectangle rectangle)` | __ |
| [[/images/method.jpg]] | `uint References()` | __ |
| [[/images/method.jpg]] | `void SetFallbackResolution(double x, double y)` | __ |
| [[/images/method.jpg]] | `void SetSize(int width, int height)` | __ |
| [[/images/method.jpg]] | `void WriteTo(IntPtr bitmap)` | __ |
| [[/images/method.jpg]] | `void WriteToPng(string filename)` | __ |
| [[/images/method.jpg]] | `void WriteToPng(string path)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
