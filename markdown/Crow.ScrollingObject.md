generic class to build scrolling control in both directions 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - `ScrollingObject`
      - [`ScrollingTextBox`](Crow.ScrollingTextBox)
#### Syntax

```csharp
public class ScrollingObject : GraphicObject
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` ScrollingObject (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `MaxScrollX` | _Horizontal Scrolling maximum value_ |
| [[/images/property.jpg]] | `MaxScrollY` | _Vertical Scrolling maximum value_ |
| [[/images/property.jpg]] | `MouseWheelSpeed` | _Mouse Wheel Scrolling multiplier_ |
| [[/images/property.jpg]] | `ScrollX` | _Horizontal Scrolling Position_ |
| [[/images/property.jpg]] | `ScrollY` | _Vertical Scrolling Position_ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void onKeyDown(object sender, KeyboardKeyEventArgs e)` | _Process scrolling with arrow keys, home and end keys._ |
| [[/images/method.jpg]] | `void onMouseWheel(object sender, MouseWheelEventArgs e)` | _Process scrolling vertically, or if shift is down, vertically_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
