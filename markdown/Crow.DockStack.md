



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`Widget`](Crow.Widget)
    - [`Group`](Crow.Group)
      - [`GenericStack`](Crow.GenericStack)
        - `DockStack`
#### Syntax

```csharp
public class DockStack : GenericStack
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` DockStack ()` | __
| [[/images/method.jpg]] | ` DockStack (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddChild(Widget g)` | __ |
| [[/images/method.jpg]] | `void Dock(DockWindow dw)` | __ |
| [[/images/method.jpg]] | `string ExportConfig()` | __ |
| [[/images/method.jpg]] | `void ImportConfig(string conf, object dataSource=null)` | _Imports the config._ |
| [[/images/method.jpg]] | `void InsertChild(int idx, Widget g)` | __ |
| [[/images/method.jpg]] | `void onMouseMove(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `bool PointIsIn(ref Point m)` | _Recursive local coordinate point test. After test on parent, point m is in local coord system._ |
| [[/images/method.jpg]] | `void Undock(DockWindow dw)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
