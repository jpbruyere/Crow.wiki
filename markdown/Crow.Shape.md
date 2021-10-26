Widget for drawing a shape define with a path expression as defined in the PathParser. 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Shape`
#### Syntax

```csharp
public class Shape : Scalable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Shape (Interface iface, string style=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Path` | _Path expression, for syntax see 'PathParser'._ |
| [[/images/property.jpg]] | `Size` | _View box_ |
| [[/images/property.jpg]] | `StrokeWidth` | _Default stroke width, may be overriden by a 'S' command in the path string._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `int measureRawSize(LayoutingType lt)` | _return size of content + margins_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
