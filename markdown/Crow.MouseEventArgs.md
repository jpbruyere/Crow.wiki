Defines the event data for MouseDevice events. 


Do not cache instances of this type outside their event handler. If necessary, you can clone an instance using the `MouseEventArgs(MouseEventArgs)` constructor. 


**namespace**:  `Crow`


#### Inheritance Hierarchy

- `EventArgs`
  - `MouseEventArgs`
    - [`MouseButtonEventArgs`](Crow.MouseButtonEventArgs)
    - [`MouseMoveEventArgs`](Crow.MouseMoveEventArgs)
    - [`MouseWheelEventArgs`](Crow.MouseWheelEventArgs)
#### Syntax

```csharp
public class MouseEventArgs
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` MouseEventArgs ()` | _Constructs a new instance._
| [[/images/method.jpg]] | ` MouseEventArgs (int x, int y)` | _Constructs a new instance._
| [[/images/method.jpg]] | ` MouseEventArgs (MouseEventArgs args)` | _Constructs a new instance._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Mouse` | _Gets the current OpenTK.Input.MouseState._ |
| [[/images/property.jpg]] | `Position` | _Gets a System.Drawing.Point representing the location of the mouse for the event._ |
| [[/images/property.jpg]] | `X` | _Gets the X position of the mouse for the event._ |
| [[/images/property.jpg]] | `Y` | _Gets the Y position of the mouse for the event._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
