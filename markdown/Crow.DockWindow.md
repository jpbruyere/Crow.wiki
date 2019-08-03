



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`Widget`](Crow.Widget)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`TemplatedControl`](Crow.TemplatedControl)
        - [`TemplatedContainer`](Crow.TemplatedContainer)
          - [`Window`](Crow.Window)
            - `DockWindow`
#### Syntax

```csharp
public class DockWindow : Window
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` DockWindow ()` | __
| [[/images/method.jpg]] | ` DockWindow (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `DockingPosition` | __ |
| [[/images/property.jpg]] | `IsDocked` | __ |
| [[/images/property.jpg]] | `IsFloating` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `bool CheckUndock(Point mousePos)` | __ |
| [[/images/method.jpg]] | `void Dock(DockStack target)` | __ |
| [[/images/method.jpg]] | `void onMouseDown(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseMove(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `bool PointIsIn(ref Point m)` | _Recursive local coordinate point test. After test on parent, point m is in local coord system._ |
| [[/images/method.jpg]] | `void Undock()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
