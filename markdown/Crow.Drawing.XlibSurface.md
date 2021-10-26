



**namespace**:  `Crow.Drawing`


#### Inheritance Hierarchy

- `XlibSurface`
#### Syntax

```csharp
public class XlibSurface : Surface
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` XlibSurface (IntPtr display, IntPtr drawable, IntPtr visual, int width, int height)` | __
| [[/images/method.jpg]] | ` XlibSurface (IntPtr ptr, bool own)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Depth` | __ |
| [[/images/property.jpg]] | `Display` | __ |
| [[/images/property.jpg]] | `Drawable` | __ |
| [[/images/property.jpg]] | `Height` | __ |
| [[/images/property.jpg]] | `Screen` | __ |
| [[/images/property.jpg]] | `Visual` | __ |
| [[/images/property.jpg]] | `Width` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `XlibSurface FromBitmap(IntPtr display, IntPtr bitmap, IntPtr screen, int width, int height)` | __ |
| [[/images/method.jpg]] | `void SetDrawable(IntPtr drawable, int width, int height)` | __ |
| [[/images/method.jpg]] | `void SetSize(int width, int height)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
