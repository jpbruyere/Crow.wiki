templated numeric control to select a value by slidding a cursor. 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Slider`
  - [`GraduatedSlider`](Crow.GraduatedSlider)
  - [`ScrollBar`](Crow.ScrollBar)
#### Syntax

```csharp
public class Slider : NumericControl
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Slider (Interface iface, string style=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `ArrangeChildren` | __ |
| [[/images/property.jpg]] | `CursorSize` | __ |
| [[/images/property.jpg]] | `Inverted` | _if true, horizontal gauge will align drawing right, and vertical on bottom._ |
| [[/images/property.jpg]] | `MinimuCursorSize` | __ |
| [[/images/property.jpg]] | `Orientation` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void OnDecrease(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void OnIncrease(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseDown(object sender, MouseButtonEventArgs e)` | _Default mouse button press method. The `MouseDown` event is raised from withing it._ |
| [[/images/method.jpg]] | `void onMouseMove(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseUp(object sender, MouseButtonEventArgs e)` | _Default mouse button release method. The `MouseUp` event is raised from withing it._ |
| [[/images/method.jpg]] | `bool UpdateLayout(LayoutingType layoutType)` | _Update layout component only one at a time, this is where the computation of alignement and size take place. The redrawing will only be triggered if final slot size has changed_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
