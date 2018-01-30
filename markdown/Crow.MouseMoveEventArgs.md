Defines the event data for MouseDevice.Move events. 


Do not cache instances of this type outside their event handler. If necessary, you can clone an instance using the `MouseMoveEventArgs(MouseMoveEventArgs)` constructor. 


**namespace**:  `Crow`


#### Inheritance Hierarchy

- `EventArgs`
  - [`MouseEventArgs`](Crow.MouseEventArgs)
    - `MouseMoveEventArgs`
#### Syntax

```csharp
public class MouseMoveEventArgs : MouseEventArgs
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` MouseMoveEventArgs ()` | _Constructs a new `MouseMoveEventArgs` instance._
| [[/images/method.jpg]] | ` MouseMoveEventArgs (int x, int y, int xDelta, int yDelta)` | _Constructs a new `MouseMoveEventArgs` instance._
| [[/images/method.jpg]] | ` MouseMoveEventArgs (MouseMoveEventArgs args)` | _Constructs a new `MouseMoveEventArgs` instance._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `XDelta` | _Gets the change in X position produced by this event._ |
| [[/images/property.jpg]] | `YDelta` | _Gets the change in Y position produced by this event._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
