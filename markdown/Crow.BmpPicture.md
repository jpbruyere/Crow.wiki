Derived from FILL for loading and drawing bitmaps in the interface 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `BmpPicture`
#### Syntax

```csharp
public class BmpPicture : Picture
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` BmpPicture ()` | _Initializes a new instance of BmpPicture._
| [[/images/method.jpg]] | ` BmpPicture (string path)` | _Initializes a new instance of BmpPicture by loading the image pointed by the path argument_
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `IsLoaded` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void load(Interface iFace)` | _load the image for rendering from the path given as argument_ |
| [[/images/method.jpg]] | `void Paint(Interface iFace, Context gr, Rectangle rect, string subPart="")` | _paint the image in the rectangle given in arguments according to the Scale and keepProportion parameters._ |
| [[/images/method.jpg]] | `void SetAsSource(Interface iFace, Context ctx, Rectangle bounds=default(Rectangle))` | _set content of fill as source for drawing operations on the backend context_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
