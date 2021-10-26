base class for drawing content to paint on backend 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Fill`
  - [`Gradient`](Crow.Gradient)
  - [`Picture`](Crow.Picture)
  - [`SolidColor`](Crow.SolidColor)
#### Syntax

```csharp
public class Fill
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `implicit operator Color(Fill c)` | __ |
| [[/images/method.jpg]] | `implicit operator Fill(Color c)` | __ |
| [[/images/method.jpg]] | `implicit operator Fill(Colors c)` | __ |
| [[/images/method.jpg]] | `Fill Parse(string s)` | __ |
| [[/images/method.jpg]] | `void SetAsSource(Interface iFace, Context ctx, Rectangle bounds=default(Rectangle))` | _set content of fill as source for drawing operations on the backend context_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
