Defines the event data for MouseDevice.ButtonDown and MouseDevice.ButtonUp events. 


Do not cache instances of this type outside their event handler. If necessary, you can clone an instance using the `MouseButtonEventArgs(MouseButtonEventArgs)` constructor. 


**namespace**:  `Crow`


#### Inheritance Hierarchy

- `EventArgs`
  - [`MouseEventArgs`](Crow.MouseEventArgs)
    - `MouseButtonEventArgs`
      - [`BubblingMouseButtonEventArg`](Crow.BubblingMouseButtonEventArg)
#### Syntax

```csharp
public class MouseButtonEventArgs : MouseEventArgs
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` MouseButtonEventArgs ()` | _Constructs a new `MouseButtonEventArgs` instance._
| [[/images/method.jpg]] | ` MouseButtonEventArgs (int x, int y, MouseButton button, bool pressed)` | _Constructs a new `MouseButtonEventArgs` instance._
| [[/images/method.jpg]] | ` MouseButtonEventArgs (MouseButton button)` | __
| [[/images/method.jpg]] | ` MouseButtonEventArgs (MouseButtonEventArgs args)` | _Constructs a new `MouseButtonEventArgs` instance._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Button` | _Gets the `MouseButton` that triggered this event._ |
| [[/images/property.jpg]] | `IsPressed` | _Gets a System.Boolean representing the state of the mouse button for the event._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
