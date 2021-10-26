



**namespace**:  `Crow.Drawing`


#### Inheritance Hierarchy

- `Context`
  - [`Graphics`](Crow.Drawing.Graphics)
#### Syntax

```csharp
public class Context
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Context (Surface surface)` | __
| [[/images/method.jpg]] | ` Context (IntPtr handle, bool owner)` | __
| [[/images/method.jpg]] | ` Context (IntPtr state)` | __
| [[/images/method.jpg]] | ` Context (Surface surf)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Antialias` | __ |
| [[/images/property.jpg]] | `CurrentPoint` | __ |
| [[/images/property.jpg]] | `Dashes` | __ |
| [[/images/property.jpg]] | `FillRule` | __ |
| [[/images/property.jpg]] | `FontExtents` | __ |
| [[/images/property.jpg]] | `FontFace` | __ |
| [[/images/property.jpg]] | `FontMatrix` | __ |
| [[/images/property.jpg]] | `FontOptions` | __ |
| [[/images/property.jpg]] | `FontSize` | __ |
| [[/images/property.jpg]] | `FontSize` | __ |
| [[/images/property.jpg]] | `GroupTarget` | __ |
| [[/images/property.jpg]] | `Handle` | __ |
| [[/images/property.jpg]] | `HasCurrentPoint` | __ |
| [[/images/property.jpg]] | `LineCap` | __ |
| [[/images/property.jpg]] | `LineJoin` | __ |
| [[/images/property.jpg]] | `LineWidth` | __ |
| [[/images/property.jpg]] | `Matrix` | __ |
| [[/images/property.jpg]] | `MiterLimit` | __ |
| [[/images/property.jpg]] | `Operator` | __ |
| [[/images/property.jpg]] | `Pattern` | __ |
| [[/images/property.jpg]] | `ReferenceCount` | __ |
| [[/images/property.jpg]] | `ScaledFont` | __ |
| [[/images/property.jpg]] | `Source` | __ |
| [[/images/property.jpg]] | `Status` | __ |
| [[/images/property.jpg]] | `Target` | __ |
| [[/images/property.jpg]] | `Tolerance` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddReference()` | __ |
| [[/images/method.jpg]] | `void AppendPath(Path path)` | __ |
| [[/images/method.jpg]] | `void Arc(double xc, double yc, double radius, double angle1, double angle2)` | __ |
| [[/images/method.jpg]] | `void Arc(PointD center, double radius, double angle1, double angle2)` | __ |
| [[/images/method.jpg]] | `void Arc(float xc, float yc, float radius, float a1, float a2)` | __ |
| [[/images/method.jpg]] | `void Arc(double xc, double yc, double radius, double a1, double a2)` | __ |
| [[/images/method.jpg]] | `void Arc(PointD center, double radius, double angle1, double angle2)` | __ |
| [[/images/method.jpg]] | `void ArcNegative(double xc, double yc, double radius, double angle1, double angle2)` | __ |
| [[/images/method.jpg]] | `void ArcNegative(PointD center, double radius, double angle1, double angle2)` | __ |
| [[/images/method.jpg]] | `void ArcNegative(PointD center, double radius, double angle1, double angle2)` | __ |
| [[/images/method.jpg]] | `void ArcNegative(float xc, float yc, float radius, float a1, float a2)` | __ |
| [[/images/method.jpg]] | `void ArcNegative(double xc, double yc, double radius, double a1, double a2)` | __ |
| [[/images/method.jpg]] | `void Clear()` | __ |
| [[/images/method.jpg]] | `void Clip()` | __ |
| [[/images/method.jpg]] | `void Clip()` | __ |
| [[/images/method.jpg]] | `void ClipExtendRectangle()` | __ |
| [[/images/method.jpg]] | `void ClipPreserve()` | __ |
| [[/images/method.jpg]] | `void ClipPreserve()` | __ |
| [[/images/method.jpg]] | `void ClosePath()` | __ |
| [[/images/method.jpg]] | `void ClosePath()` | __ |
| [[/images/method.jpg]] | `void CopyPage()` | __ |
| [[/images/method.jpg]] | `Path CopyPath()` | __ |
| [[/images/method.jpg]] | `Path CopyPathFlat()` | __ |
| [[/images/method.jpg]] | `void CurveTo(PointD p1, PointD p2, PointD p3)` | __ |
| [[/images/method.jpg]] | `void CurveTo(double x1, double y1, double x2, double y2, double x3, double y3)` | __ |
| [[/images/method.jpg]] | `void CurveTo(float x1, float y1, float x2, float y2, float x3, float y3)` | __ |
| [[/images/method.jpg]] | `void CurveTo(double x1, double y1, double x2, double y2, double x3, double y3)` | __ |
| [[/images/method.jpg]] | `void DeviceToUser(ref double x, ref double y)` | __ |
| [[/images/method.jpg]] | `void DeviceToUserDistance(ref double dx, ref double dy)` | __ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `void Fill()` | __ |
| [[/images/method.jpg]] | `void Fill()` | __ |
| [[/images/method.jpg]] | `Crow.Rectangle FillExtents()` | __ |
| [[/images/method.jpg]] | `void FillPreserve()` | __ |
| [[/images/method.jpg]] | `void FillPreserve()` | __ |
| [[/images/method.jpg]] | `void Flush()` | __ |
| [[/images/method.jpg]] | `void FontFace(string family, FontSlant slant, FontWeight weight)` | __ |
| [[/images/method.jpg]] | `void FontSetSize(double scale)` | __ |
| [[/images/method.jpg]] | `RectangleList GetClipRectangles()` | __ |
| [[/images/method.jpg]] | `Surface GetGroupTarget()` | __ |
| [[/images/method.jpg]] | `ScaledFont GetScaledFont()` | __ |
| [[/images/method.jpg]] | `Pattern GetSource()` | __ |
| [[/images/method.jpg]] | `Surface GetTarget()` | __ |
| [[/images/method.jpg]] | `TextExtents GlyphExtents(Glyph[] glyphs)` | __ |
| [[/images/method.jpg]] | `void GlyphPath(Matrix matrix, Glyph[] glyphs)` | __ |
| [[/images/method.jpg]] | `void GlyphPath(Glyph[] glyphs)` | __ |
| [[/images/method.jpg]] | `void IdentityMatrix()` | __ |
| [[/images/method.jpg]] | `bool InClip(double x, double y)` | __ |
| [[/images/method.jpg]] | `bool InFill(double x, double y)` | __ |
| [[/images/method.jpg]] | `bool InStroke(double x, double y)` | __ |
| [[/images/method.jpg]] | `void InverseTransformDistance(ref double dx, ref double dy)` | __ |
| [[/images/method.jpg]] | `void InverseTransformPoint(ref double x, ref double y)` | __ |
| [[/images/method.jpg]] | `void LineTo(PointD p)` | __ |
| [[/images/method.jpg]] | `void LineTo(double x, double y)` | __ |
| [[/images/method.jpg]] | `void LineTo(float x, float y)` | __ |
| [[/images/method.jpg]] | `void LineTo(Point p)` | __ |
| [[/images/method.jpg]] | `void LineTo(PointD p)` | __ |
| [[/images/method.jpg]] | `void LineTo(double x, double y)` | __ |
| [[/images/method.jpg]] | `void Mask(Pattern pattern)` | __ |
| [[/images/method.jpg]] | `void MaskSurface(Surface surface, double surface_x, double surface_y)` | __ |
| [[/images/method.jpg]] | `void MoveTo(PointD p)` | __ |
| [[/images/method.jpg]] | `void MoveTo(double x, double y)` | __ |
| [[/images/method.jpg]] | `void MoveTo(PointD p)` | __ |
| [[/images/method.jpg]] | `void MoveTo(Point p)` | __ |
| [[/images/method.jpg]] | `void MoveTo(float x, float y)` | __ |
| [[/images/method.jpg]] | `void MoveTo(double x, double y)` | __ |
| [[/images/method.jpg]] | `void NewPath()` | __ |
| [[/images/method.jpg]] | `void NewPath()` | __ |
| [[/images/method.jpg]] | `void NewSubPath()` | __ |
| [[/images/method.jpg]] | `void NewSubPath()` | __ |
| [[/images/method.jpg]] | `void Paint()` | __ |
| [[/images/method.jpg]] | `void Paint()` | __ |
| [[/images/method.jpg]] | `void PaintWithAlpha(double alpha)` | __ |
| [[/images/method.jpg]] | `void PaintWithAlpha(double alpha)` | __ |
| [[/images/method.jpg]] | `Pattern PopGroup()` | __ |
| [[/images/method.jpg]] | `void PopGroupToSource()` | __ |
| [[/images/method.jpg]] | `void PopGroupToSource()` | __ |
| [[/images/method.jpg]] | `void PushGroup()` | __ |
| [[/images/method.jpg]] | `void PushGroup(Content content)` | __ |
| [[/images/method.jpg]] | `void PushGroup()` | __ |
| [[/images/method.jpg]] | `void Rectangle(Crow.Rectangle rectangle)` | __ |
| [[/images/method.jpg]] | `void Rectangle(Crow.RectangleD rectangle)` | __ |
| [[/images/method.jpg]] | `void Rectangle(PointD p, double width, double height)` | __ |
| [[/images/method.jpg]] | `void Rectangle(double x, double y, double width, double height)` | __ |
| [[/images/method.jpg]] | `void Rectangle(float x, float y, float width, float height)` | __ |
| [[/images/method.jpg]] | `void Rectangle(double x, double y, double width, double height)` | __ |
| [[/images/method.jpg]] | `uint References()` | __ |
| [[/images/method.jpg]] | `void RelCurveTo(Distance d1, Distance d2, Distance d3)` | __ |
| [[/images/method.jpg]] | `void RelCurveTo(double dx1, double dy1, double dx2, double dy2, double dx3, double dy3)` | __ |
| [[/images/method.jpg]] | `void RelCurveTo(float x1, float y1, float x2, float y2, float x3, float y3)` | __ |
| [[/images/method.jpg]] | `void RelCurveTo(double x1, double y1, double x2, double y2, double x3, double y3)` | __ |
| [[/images/method.jpg]] | `void RelLineTo(Distance d)` | __ |
| [[/images/method.jpg]] | `void RelLineTo(double dx, double dy)` | __ |
| [[/images/method.jpg]] | `void RelLineTo(float x, float y)` | __ |
| [[/images/method.jpg]] | `void RelLineTo(double x, double y)` | __ |
| [[/images/method.jpg]] | `void RelMoveTo(Distance d)` | __ |
| [[/images/method.jpg]] | `void RelMoveTo(double dx, double dy)` | __ |
| [[/images/method.jpg]] | `void RelMoveTo(float x, float y)` | __ |
| [[/images/method.jpg]] | `void RelMoveTo(double x, double y)` | __ |
| [[/images/method.jpg]] | `void RenderSvg(IntPtr nsvgImage, string subId=null)` | __ |
| [[/images/method.jpg]] | `void ResetClip()` | __ |
| [[/images/method.jpg]] | `void ResetClip()` | __ |
| [[/images/method.jpg]] | `void Restore()` | __ |
| [[/images/method.jpg]] | `void Restore()` | __ |
| [[/images/method.jpg]] | `void Rotate(double angle)` | __ |
| [[/images/method.jpg]] | `void Rotate(float alpha)` | __ |
| [[/images/method.jpg]] | `void Rotate(double alpha)` | __ |
| [[/images/method.jpg]] | `void Save()` | __ |
| [[/images/method.jpg]] | `void Save()` | __ |
| [[/images/method.jpg]] | `void Scale(double sx, double sy)` | __ |
| [[/images/method.jpg]] | `void Scale(float sx, float sy)` | __ |
| [[/images/method.jpg]] | `void Scale(double sx, double sy)` | __ |
| [[/images/method.jpg]] | `void SelectFontFace(string family, FontSlant slant, FontWeight weight)` | __ |
| [[/images/method.jpg]] | `void SetContextFontFace(FontFace value)` | __ |
| [[/images/method.jpg]] | `void SetDash(double[] dashes, double offset=0)` | __ |
| [[/images/method.jpg]] | `void SetDash(double[] dashes, double offset=0)` | __ |
| [[/images/method.jpg]] | `void SetFontSize(double scale)` | __ |
| [[/images/method.jpg]] | `void SetScaledFont(ScaledFont font)` | __ |
| [[/images/method.jpg]] | `void SetSource(Pattern source)` | __ |
| [[/images/method.jpg]] | `void SetSource(Color color)` | __ |
| [[/images/method.jpg]] | `void SetSource(double r, double g, double b)` | __ |
| [[/images/method.jpg]] | `void SetSource(double r, double g, double b, double a)` | __ |
| [[/images/method.jpg]] | `void SetSource(Surface source, int x=0, int y=0)` | __ |
| [[/images/method.jpg]] | `void SetSource(Surface source, double x, double y)` | __ |
| [[/images/method.jpg]] | `void SetSource(Surface source)` | __ |
| [[/images/method.jpg]] | `void SetSource(Pattern pat)` | __ |
| [[/images/method.jpg]] | `void SetSource(Color color)` | __ |
| [[/images/method.jpg]] | `void SetSource(float r, float g, float b, float a=1f)` | __ |
| [[/images/method.jpg]] | `void SetSource(double r, double g, double b, double a=1.0)` | __ |
| [[/images/method.jpg]] | `void SetSource(Surface surf, float x=0f, float y=0f)` | __ |
| [[/images/method.jpg]] | `void SetSourceSurface(Surface surf, float x=0f, float y=0f)` | __ |
| [[/images/method.jpg]] | `void SetTarget(Surface target)` | __ |
| [[/images/method.jpg]] | `void ShowGlyphs(Glyph[] glyphs)` | __ |
| [[/images/method.jpg]] | `void ShowGlyphs(Matrix matrix, Glyph[] glyphs)` | __ |
| [[/images/method.jpg]] | `void ShowPage()` | __ |
| [[/images/method.jpg]] | `void ShowText(string str)` | __ |
| [[/images/method.jpg]] | `void ShowText(ReadOnlySpan< char > s, int tabSize)` | __ |
| [[/images/method.jpg]] | `void ShowText(Span< byte > bytes)` | __ |
| [[/images/method.jpg]] | `void ShowText(string text)` | __ |
| [[/images/method.jpg]] | `void ShowText(ReadOnlySpan< char > s, int tabSize=4)` | __ |
| [[/images/method.jpg]] | `void ShowText(Span< byte > bytes)` | __ |
| [[/images/method.jpg]] | `void ShowText(TextRun textRun)` | __ |
| [[/images/method.jpg]] | `void Stroke()` | __ |
| [[/images/method.jpg]] | `void Stroke()` | __ |
| [[/images/method.jpg]] | `Crow.Rectangle StrokeExtents()` | __ |
| [[/images/method.jpg]] | `Crow.Rectangle StrokeExtents()` | __ |
| [[/images/method.jpg]] | `void StrokePreserve()` | __ |
| [[/images/method.jpg]] | `void StrokePreserve()` | __ |
| [[/images/method.jpg]] | `TextExtents TextExtents(string s)` | __ |
| [[/images/method.jpg]] | `TextExtents TextExtents(ReadOnlySpan< char > s, int tabSize)` | __ |
| [[/images/method.jpg]] | `void TextExtents(ReadOnlySpan< char > s, int tabSize, out TextExtents extents)` | __ |
| [[/images/method.jpg]] | `void TextExtents(Span< byte > bytes, out TextExtents extents)` | __ |
| [[/images/method.jpg]] | `TextExtents TextExtents(ReadOnlySpan< char > s, int tabSize=4)` | __ |
| [[/images/method.jpg]] | `void TextExtents(ReadOnlySpan< char > s, int tabSize, out TextExtents extents)` | __ |
| [[/images/method.jpg]] | `void TextExtents(Span< byte > bytes, out TextExtents extents)` | __ |
| [[/images/method.jpg]] | `void TextPath(string str)` | __ |
| [[/images/method.jpg]] | `void TextPath(byte[] utf8)` | __ |
| [[/images/method.jpg]] | `void Transform(Matrix m)` | __ |
| [[/images/method.jpg]] | `void TransformDistance(ref double dx, ref double dy)` | __ |
| [[/images/method.jpg]] | `void TransformPoint(ref double x, ref double y)` | __ |
| [[/images/method.jpg]] | `void Translate(double tx, double ty)` | __ |
| [[/images/method.jpg]] | `void Translate(float dx, float dy)` | __ |
| [[/images/method.jpg]] | `void Translate(double dx, double dy)` | __ |
| [[/images/method.jpg]] | `void Translate(PointD p)` | __ |
| [[/images/method.jpg]] | `void UserToDevice(ref double x, ref double y)` | __ |
| [[/images/method.jpg]] | `void UserToDeviceDistance(ref double dx, ref double dy)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
