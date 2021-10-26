



**namespace**:  `Crow`


#### Inheritance Hierarchy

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
| [[/images/method.jpg]] | ` Window (Interface iface, string style=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `AllowedStates` | __ |
| [[/images/property.jpg]] | `AlwaysOnTop` | __ |
| [[/images/property.jpg]] | `Commands` | __ |
| [[/images/property.jpg]] | `CurrentState` | __ |
| [[/images/property.jpg]] | `Icon` | __ |
| [[/images/property.jpg]] | `Modal` | __ |
| [[/images/property.jpg]] | `Movable` | __ |
| [[/images/property.jpg]] | `Resizable` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `bool MouseIsIn(Point m)` | __ |
| [[/images/method.jpg]] | `void onMouseLeave(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseMove(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onQuitPress(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `Window Show(Interface iface, string imlPath, bool modal=false)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `Closing` | __ |
| [[/images/event.jpg]] | `Maximized` | __ |
| [[/images/event.jpg]] | `Minimize` | __ |
| [[/images/event.jpg]] | `Unmaximized` | __ |
