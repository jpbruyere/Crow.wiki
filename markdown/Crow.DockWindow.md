



**namespace**:  `Crow`


#### Inheritance Hierarchy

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
| [[/images/property.jpg]] | `DockCommands` | __ |
| [[/images/property.jpg]] | `DockingPosition` | __ |
| [[/images/property.jpg]] | `FloatingConfigString` | __ |
| [[/images/property.jpg]] | `FloatingGroup` | _If null, the default container for the floating windows is the Interface. If a valid group is set, undocked windows will be contained in this widget, allowing multiple independant levels of dockable windows_ |
| [[/images/property.jpg]] | `FreezeDockState` | _if true, current dock status (docked or undocked) is frozen, and trying to move the window will not trigger docking try._ |
| [[/images/property.jpg]] | `IsDocked` | __ |
| [[/images/property.jpg]] | `IsDockedInStack` | __ |
| [[/images/property.jpg]] | `IsDockedInTabView` | __ |
| [[/images/property.jpg]] | `IsFloating` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `DockWindow CreateFromFloatingConfigString(Interface iface, ReadOnlySpan< char > conf, object datasource=null)` | __ |
| [[/images/method.jpg]] | `void onDrag(object sender, MouseMoveEventArgs e)` | _equivalent to mouse move for a dragged widget, no bubbling._ |
| [[/images/method.jpg]] | `void onDrop(object sender, DragDropEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseDown(object sender, MouseButtonEventArgs e)` | _Default mouse button press method. The `MouseDown` event is raised from withing it._ |
| [[/images/method.jpg]] | `void Undock()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
