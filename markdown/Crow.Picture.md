virtual class for loading and drawing picture in the interface 


Every loaded resources are stored in a dictonary with their path as key and shared among interface elements


**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Picture`
  - [`BmpPicture`](Crow.BmpPicture)
  - [`SvgPicture`](Crow.SvgPicture)
#### Syntax

```csharp
public class Picture : Fill
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Picture ()` | _Initializes a new instance of Picture._
| [[/images/method.jpg]] | ` Picture (string path)` | _Initializes a new instance of Picture by loading the image pointed by the path argument_
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Dimensions` | _unscaled dimensions fetched on loading_ |
| [[/images/property.jpg]] | `IsLoaded` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void load(Interface iface)` | __ |
| [[/images/method.jpg]] | `implicit operator Picture(string path)` | __ |
| [[/images/method.jpg]] | `implicit operator string(Picture _pic)` | __ |
| [[/images/method.jpg]] | `void Paint(Interface iFace, Context ctx, Rectangle rect, string subPart="")` | _abstract method to paint the image in the rectangle given in arguments according to the Scale and keepProportion parameters._ |
| [[/images/method.jpg]] | `Picture Parse(string path)` | __ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
