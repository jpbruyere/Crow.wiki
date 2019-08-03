



**namespace**:  `vkvg`


#### Inheritance Hierarchy

- `IDisposable`
  - `Context`
#### Syntax

```csharp
public class Context
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Context (Surface surf)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `FillRule` | __ |
| [[/images/property.jpg]] | `FontExtents` | __ |
| [[/images/property.jpg]] | `FontFace` | __ |
| [[/images/property.jpg]] | `FontSize` | __ |
| [[/images/property.jpg]] | `Handle` | __ |
| [[/images/property.jpg]] | `LineWidth` | __ |
| [[/images/property.jpg]] | `Matrix` | __ |
| [[/images/property.jpg]] | `Operator` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddReference()` | __ |
| [[/images/method.jpg]] | `void Arc(float xc, float yc, float radius, float a1, float a2)` | __ |
| [[/images/method.jpg]] | `void Arc(double xc, double yc, double radius, double a1, double a2)` | __ |
| [[/images/method.jpg]] | `void ArcNegative(float xc, float yc, float radius, float a1, float a2)` | __ |
| [[/images/method.jpg]] | `void ArcNegative(double xc, double yc, double radius, double a1, double a2)` | __ |
| [[/images/method.jpg]] | `void Clear()` | __ |
| [[/images/method.jpg]] | `void Clip()` | __ |
| [[/images/method.jpg]] | `void ClipPreserve()` | __ |
| [[/images/method.jpg]] | `void ClosePath()` | __ |
| [[/images/method.jpg]] | `void CurveTo(float x1, float y1, float x2, float y2, float x3, float y3)` | __ |
| [[/images/method.jpg]] | `void CurveTo(double x1, double y1, double x2, double y2, double x3, double y3)` | __ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `void Fill()` | __ |
| [[/images/method.jpg]] | `void FillPreserve()` | __ |
| [[/images/method.jpg]] | `void Flush()` | __ |
| [[/images/method.jpg]] | `void LineTo(float x, float y)` | __ |
| [[/images/method.jpg]] | `void LineTo(Point p)` | __ |
| [[/images/method.jpg]] | `void LineTo(PointD p)` | __ |
| [[/images/method.jpg]] | `void LineTo(double x, double y)` | __ |
| [[/images/method.jpg]] | `void MoveTo(PointD p)` | __ |
| [[/images/method.jpg]] | `void MoveTo(Point p)` | __ |
| [[/images/method.jpg]] | `void MoveTo(float x, float y)` | __ |
| [[/images/method.jpg]] | `void MoveTo(double x, double y)` | __ |
| [[/images/method.jpg]] | `void NewPath()` | __ |
| [[/images/method.jpg]] | `void NewSubPath()` | __ |
| [[/images/method.jpg]] | `void Paint()` | __ |
| [[/images/method.jpg]] | `void Rectangle(float x, float y, float width, float height)` | __ |
| [[/images/method.jpg]] | `void Rectangle(double x, double y, double width, double height)` | __ |
| [[/images/method.jpg]] | `uint References()` | __ |
| [[/images/method.jpg]] | `void RelCurveTo(float x1, float y1, float x2, float y2, float x3, float y3)` | __ |
| [[/images/method.jpg]] | `void RelCurveTo(double x1, double y1, double x2, double y2, double x3, double y3)` | __ |
| [[/images/method.jpg]] | `void RelLineTo(float x, float y)` | __ |
| [[/images/method.jpg]] | `void RelLineTo(double x, double y)` | __ |
| [[/images/method.jpg]] | `void RelMoveTo(float x, float y)` | __ |
| [[/images/method.jpg]] | `void RelMoveTo(double x, double y)` | __ |
| [[/images/method.jpg]] | `void RenderSvg(IntPtr nsvgImage, string subId=null)` | __ |
| [[/images/method.jpg]] | `void ResetClip()` | __ |
| [[/images/method.jpg]] | `void Restore()` | __ |
| [[/images/method.jpg]] | `void Rotate(float alpha)` | __ |
| [[/images/method.jpg]] | `void Rotate(double alpha)` | __ |
| [[/images/method.jpg]] | `void Save()` | __ |
| [[/images/method.jpg]] | `void Scale(float sx, float sy)` | __ |
| [[/images/method.jpg]] | `void Scale(double sx, double sy)` | __ |
| [[/images/method.jpg]] | `void SetSource(Pattern pat)` | __ |
| [[/images/method.jpg]] | `void SetSource(float r, float g, float b, float a=1f)` | __ |
| [[/images/method.jpg]] | `void SetSource(double r, double g, double b, double a=1.0)` | __ |
| [[/images/method.jpg]] | `void SetSource(Surface surf, float x=0f, float y=0f)` | __ |
| [[/images/method.jpg]] | `void SetSourceSurface(Surface surf, float x=0f, float y=0f)` | __ |
| [[/images/method.jpg]] | `void ShowText(string txt)` | __ |
| [[/images/method.jpg]] | `void ShowText(TextRun textRun)` | __ |
| [[/images/method.jpg]] | `void Stroke()` | __ |
| [[/images/method.jpg]] | `void StrokePreserve()` | __ |
| [[/images/method.jpg]] | `TextExtents TextExtents(string s)` | __ |
| [[/images/method.jpg]] | `void Translate(float dx, float dy)` | __ |
| [[/images/method.jpg]] | `void Translate(double dx, double dy)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
