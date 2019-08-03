Derived from FILL for loading and drawing SVG images in the interface 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`TemplatedControl`](Crow.TemplatedControl)
        - [`TemplatedGroup`](Crow.TemplatedGroup)
          - [`Fill`](Crow.Fill)
            - [`Picture`](Crow.Picture)
              - `SvgPicture`
#### Syntax

```csharp
public class SvgPicture : Picture
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` SvgPicture ()` | _Initializes a new instance of SvgPicture._
| [[/images/method.jpg]] | ` SvgPicture (string path)` | _Initializes a new instance of SvgPicture by loading the SVG file pointed by the path argument_
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void LoadSvgFragment(string fragment)` | __ |
| [[/images/method.jpg]] | `void Paint(Context gr, Rectangle rect, string subPart="")` | _paint the image in the rectangle given in arguments according to the Scale and keepProportion parameters._ |
| [[/images/method.jpg]] | `void SetAsSource(Context ctx, Rectangle bounds=default(Rectangle))` | _set content of fill as source for drawing operations on the backend context_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
