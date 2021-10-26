



**namespace**:  `Crow.Drawing`


#### Inheritance Hierarchy

- `Region`
#### Syntax

```csharp
public class Region
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Region (IntPtr handle)` | __
| [[/images/method.jpg]] | ` Region (IntPtr handle, bool owned)` | __
| [[/images/method.jpg]] | ` Region ()` | __
| [[/images/method.jpg]] | ` Region (Crow.Rectangle rect)` | __
| [[/images/method.jpg]] | ` Region (RectangleList rects)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Extents` | __ |
| [[/images/property.jpg]] | `Handle` | __ |
| [[/images/property.jpg]] | `IsEmpty` | __ |
| [[/images/property.jpg]] | `NumRectangles` | __ |
| [[/images/property.jpg]] | `Status` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `RegionOverlap Contains(Crow.Rectangle rectangle)` | __ |
| [[/images/method.jpg]] | `bool Contains(int x, int y)` | __ |
| [[/images/method.jpg]] | `Region Copy()` | __ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `bool Equals(object obj)` | __ |
| [[/images/method.jpg]] | `int GetHashCode()` | __ |
| [[/images/method.jpg]] | `Crow.Rectangle GetRectangle(int nth)` | __ |
| [[/images/method.jpg]] | `Status Intersect(Region other)` | __ |
| [[/images/method.jpg]] | `Status IntersectRectangle(Crow.Rectangle rectangle)` | __ |
| [[/images/method.jpg]] | `bool OverlapOut(Crow.Rectangle rectangle)` | __ |
| [[/images/method.jpg]] | `void Reset()` | __ |
| [[/images/method.jpg]] | `Status Subtract(Region other)` | __ |
| [[/images/method.jpg]] | `Status SubtractRectangle(Crow.Rectangle rectangle)` | __ |
| [[/images/method.jpg]] | `void Translate(int dx, int dy)` | __ |
| [[/images/method.jpg]] | `Status Union(Region other)` | __ |
| [[/images/method.jpg]] | `Status UnionRectangle(Crow.Rectangle rectangle)` | __ |
| [[/images/method.jpg]] | `Status Xor(Region other)` | __ |
| [[/images/method.jpg]] | `Status XorRectangle(Crow.Rectangle rectangle)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
