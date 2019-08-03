scrolling surface, to be contained in a smaller container in which it will be scrolled 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`Widget`](Crow.Widget)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`Container`](Crow.Container)
        - `Scroller`
#### Syntax

```csharp
public class Scroller : Container
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Scroller (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `MaxScrollX` | _Horizontal Scrolling maximum value_ |
| [[/images/property.jpg]] | `MaxScrollY` | _Vertical Scrolling maximum value_ |
| [[/images/property.jpg]] | `ScrollSpeed` | _Mouse Wheel Scrolling multiplier_ |
| [[/images/property.jpg]] | `ScrollX` | _Horizontal Scrolling Position_ |
| [[/images/property.jpg]] | `ScrollY` | _Vertical Scrolling Position_ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void OnChildLayoutChanges(object sender, LayoutingEventArgs arg)` | __ |
| [[/images/method.jpg]] | `void onKeyDown(object sender, KeyEventArgs e)` | _Process scrolling with arrow keys, home and end keys._ |
| [[/images/method.jpg]] | `void OnLayoutChanges(LayoutingType layoutType)` | _trigger dependant sizing component update_ |
| [[/images/method.jpg]] | `void onMouseWheel(object sender, MouseWheelEventArgs e)` | _Process scrolling vertically, or if shift is down, vertically_ |
| [[/images/method.jpg]] | `bool PointIsIn(ref Point m)` | _Recursive local coordinate point test. After test on parent, point m is in local coord system._ |
| [[/images/method.jpg]] | `void RegisterClip(Rectangle clip)` | _Add clip rectangle to this.clipping and propagate up to root_ |
| [[/images/method.jpg]] | `Rectangle ScreenCoordinates(Rectangle r)` | __ |
| [[/images/method.jpg]] | `void SetChild(Widget _child)` | _override this to handle specific steps in child addition in derived class, and don't forget to call the base.SetChild_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `Scrolled` | __ |
