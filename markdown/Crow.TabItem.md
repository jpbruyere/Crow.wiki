



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`TemplatedControl`](Crow.TemplatedControl)
        - [`TemplatedContainer`](Crow.TemplatedContainer)
          - `TabItem`
#### Syntax

```csharp
public class TabItem : TemplatedContainer
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` TabItem (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Content` | __ |
| [[/images/property.jpg]] | `IsSelected` | __ |
| [[/images/property.jpg]] | `Parent` | __ |
| [[/images/property.jpg]] | `SelectedBackground` | _background fill of the control, maybe solid color, gradient, image, or svg_ |
| [[/images/property.jpg]] | `TabHeight` | __ |
| [[/images/property.jpg]] | `TabOffset` | __ |
| [[/images/property.jpg]] | `TabWidth` | __ |
| [[/images/property.jpg]] | `ViewIndex` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void butCloseTabClick(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseMove(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseUp(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `bool PointIsIn(ref Point m)` | _Recursive local coordinate point test. After test on parent, point m is in local coord system._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `QueryClose` | __ |
