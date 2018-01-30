



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`TemplatedControl`](Crow.TemplatedControl)
        - [`TemplatedContainer`](Crow.TemplatedContainer)
          - `Window`
            - [`DockWindow`](Crow.DockWindow)
            - [`FileDialog`](Crow.FileDialog)
            - [`MessageBox`](Crow.MessageBox)
#### Syntax

```csharp
public class Window : TemplatedContainer
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Window (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `AlwaysOnTop` | __ |
| [[/images/property.jpg]] | `Icon` | __ |
| [[/images/property.jpg]] | `IsMaximized` | __ |
| [[/images/property.jpg]] | `IsMinimized` | __ |
| [[/images/property.jpg]] | `IsNormal` | __ |
| [[/images/property.jpg]] | `Movable` | __ |
| [[/images/property.jpg]] | `Resizable` | __ |
| [[/images/property.jpg]] | `TitleBarBackground` | _Background of the title bar if any._ |
| [[/images/property.jpg]] | `TitleBarForeground` | _Foreground of the title bar, usualy used for the window caption color._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void MoveAndResize(int XDelta, int YDelta, Direction currentDirection=(Direction) 0)` | _Moves the and resize with the same function entry point, the direction give the kind of move or resize_ |
| [[/images/method.jpg]] | `void onMouseDown(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseMove(object sender, MouseMoveEventArgs e)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `Closing` | __ |
| [[/images/event.jpg]] | `Maximized` | __ |
| [[/images/event.jpg]] | `Minimize` | __ |
| [[/images/event.jpg]] | `Unmaximized` | __ |
