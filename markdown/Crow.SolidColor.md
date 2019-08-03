



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`TemplatedControl`](Crow.TemplatedControl)
        - [`TemplatedGroup`](Crow.TemplatedGroup)
          - [`Fill`](Crow.Fill)
            - `SolidColor`
#### Syntax

```csharp
public class SolidColor : Fill
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` SolidColor (Color c)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `bool Equals(object obj)` | __ |
| [[/images/method.jpg]] | `int GetHashCode()` | __ |
| [[/images/method.jpg]] | `SolidColor operator-(SolidColor c1, SolidColor c2)` | __ |
| [[/images/method.jpg]] | `implicit operator Color(SolidColor c)` | __ |
| [[/images/method.jpg]] | `implicit operator SolidColor(Color c)` | __ |
| [[/images/method.jpg]] | `bool operator!=(SolidColor left, SolidColor right)` | __ |
| [[/images/method.jpg]] | `SolidColor operator*(SolidColor c, Double f)` | __ |
| [[/images/method.jpg]] | `SolidColor operator+(SolidColor c1, SolidColor c2)` | __ |
| [[/images/method.jpg]] | `bool operator==(SolidColor left, SolidColor right)` | __ |
| [[/images/method.jpg]] | `object Parse(string s)` | __ |
| [[/images/method.jpg]] | `void SetAsSource(Context ctx, Rectangle bounds=default(Rectangle))` | _set content of fill as source for drawing operations on the backend context_ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
