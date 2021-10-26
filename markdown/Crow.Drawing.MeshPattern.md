



**namespace**:  `Crow.Drawing`


#### Inheritance Hierarchy

- `MeshPattern`
#### Syntax

```csharp
public class MeshPattern : Pattern
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` MeshPattern ()` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Extend` | __ |
| [[/images/property.jpg]] | `Filter` | __ |
| [[/images/property.jpg]] | `PatchCount` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void BeginPatch()` | __ |
| [[/images/method.jpg]] | `void CurveTo(double x1, double y1, double x2, double y2, double x3, double y3)` | __ |
| [[/images/method.jpg]] | `void EndPatch()` | __ |
| [[/images/method.jpg]] | `PointD GetControlPoint(uint point_num, uint patch_num=0)` | __ |
| [[/images/method.jpg]] | `void GetCornerColorRGBA()` | __ |
| [[/images/method.jpg]] | `Path GetPath(uint patch_num)` | __ |
| [[/images/method.jpg]] | `void LineTo(double x, double y)` | __ |
| [[/images/method.jpg]] | `void LineTo(PointD p)` | __ |
| [[/images/method.jpg]] | `void MoveTo(double x, double y)` | __ |
| [[/images/method.jpg]] | `void MoveTo(PointD p)` | __ |
| [[/images/method.jpg]] | `void SetControlPoint(uint point_num, double x, double y)` | __ |
| [[/images/method.jpg]] | `void SetControlPoint(uint point_num, PointD p)` | __ |
| [[/images/method.jpg]] | `void SetCornerColor(uint corner_num, Color c)` | __ |
| [[/images/method.jpg]] | `void SetCornerColorRGB(uint corner_num, double r, double g, double b)` | __ |
| [[/images/method.jpg]] | `void SetCornerColorRGBA(uint corner_num, double r, double g, double b, double a)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
