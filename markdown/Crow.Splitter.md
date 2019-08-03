control to add between children of a Stack to allow them to be resized with the pointer 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - `Splitter`
#### Syntax

```csharp
public class Splitter : Widget
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Splitter (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Parent` | __ |
| [[/images/property.jpg]] | `Thickness` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void onMouseDown(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseEnter(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseLeave(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseMove(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseUp(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `bool PointIsIn(ref Point m)` | _Recursive local coordinate point test. After test on parent, point m is in local coord system._ |
| [[/images/method.jpg]] | `bool UpdateLayout(LayoutingType layoutType)` | _Update layout component only one at a time, this is where the computation of alignement and size take place. The redrawing will only be triggered if final slot size has changed_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
