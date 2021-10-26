Base widget to display an image. Accepts bitmaps and SVGs. 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Image`
#### Syntax

```csharp
public class Image : Scalable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Image (Interface iface)` | _Initializes a new instance of the `Crow.Image` class from code_
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `KeepProportions` | _If image is scaled, proportions will be preserved._ |
| [[/images/property.jpg]] | `Opacity` | _Opacity parameter for the image_ |
| [[/images/property.jpg]] | `Path` | _Image file path, may be on disk or embedded. Accepts bitmaps or SVG drawings._ |
| [[/images/property.jpg]] | `Picture` | _Object holding the image data once loaded, may be used directely to pupulate this control without specifying a path._ |
| [[/images/property.jpg]] | `Scaled` | _If false, original size will be kept in any case._ |
| [[/images/property.jpg]] | `SvgSub` | _Used only for svg images, repaint only node named referenced in SvgSub. If null, all the svg is rendered_ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void LoadImage(string path)` | __ |
| [[/images/method.jpg]] | `int measureRawSize(LayoutingType lt)` | _return size of content + margins_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
