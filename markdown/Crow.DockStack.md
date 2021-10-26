



**namespace**:  `Crow`


#### Inheritance Hierarchy

- `DockStack`
#### Syntax

```csharp
public class DockStack : GenericStack
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` DockStack ()` | __
| [[/images/method.jpg]] | ` DockStack (Interface iface, string style=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddChild(Widget g)` | __ |
| [[/images/method.jpg]] | `void Dock(DockWindow dw)` | __ |
| [[/images/method.jpg]] | `string ExportConfig()` | __ |
| [[/images/method.jpg]] | `void ImportConfig(ReadOnlySpan< char > conf, object dataSource=null)` | _Imports the config._ |
| [[/images/method.jpg]] | `void InsertChild(int idx, Widget g)` | __ |
| [[/images/method.jpg]] | `void onDragLeave(object sender, DragDropEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onDragMouseMove(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void Undock(DockWindow dw)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
