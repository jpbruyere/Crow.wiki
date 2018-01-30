Defines the event data for MouseDevice.WheelChanged events. 


Do not cache instances of this type outside their event handler. If necessary, you can clone an instance using the `MouseWheelEventArgs(MouseWheelEventArgs)` constructor. 


**namespace**:  `Crow`


#### Inheritance Hierarchy

- `EventArgs`
  - [`MouseEventArgs`](Crow.MouseEventArgs)
    - `MouseWheelEventArgs`
#### Syntax

```csharp
public class MouseWheelEventArgs : MouseEventArgs
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` MouseWheelEventArgs ()` | _Constructs a new `MouseWheelEventArgs` instance._
| [[/images/method.jpg]] | ` MouseWheelEventArgs (int x, int y, int value, int delta)` | _Constructs a new `MouseWheelEventArgs` instance._
| [[/images/method.jpg]] | ` MouseWheelEventArgs (MouseWheelEventArgs args)` | _Constructs a new `MouseWheelEventArgs` instance._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Delta` | _Gets the change in value of the wheel for this event in integer units. To support high-precision mice, it is recommended to use `DeltaPrecise` instead._ |
| [[/images/property.jpg]] | `DeltaPrecise` | _Gets the precise change in value of the wheel for this event in floating-point units._ |
| [[/images/property.jpg]] | `Value` | _Gets the value of the wheel in integer units. To support high-precision mice, it is recommended to use `ValuePrecise` instead._ |
| [[/images/property.jpg]] | `ValuePrecise` | _Gets the precise value of the wheel in floating-point units._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
