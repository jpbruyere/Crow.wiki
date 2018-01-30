



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - `Group`
      - [`Docker`](Crow.Docker)
      - [`GenericStack`](Crow.GenericStack)
      - [`Grid`](Crow.Grid)
      - [`MDIContainer`](Crow.MDIContainer)
      - [`TabView`](Crow.TabView)
#### Syntax

```csharp
public class Group : GraphicObject
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Group ()` | __
| [[/images/method.jpg]] | ` Group (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Children` | __ |
| [[/images/property.jpg]] | `MultiSelect` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddChild(GraphicObject g)` | __ |
| [[/images/method.jpg]] | `void checkHoverWidget(MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void ClearChildren()` | __ |
| [[/images/method.jpg]] | `bool Contains(GraphicObject goToFind)` | __ |
| [[/images/method.jpg]] | `void DeleteChild(GraphicObject child)` | __ |
| [[/images/method.jpg]] | `void DeleteChild(int idx)` | __ |
| [[/images/method.jpg]] | `GraphicObject FindByName(string nameToFind)` | __ |
| [[/images/method.jpg]] | `void InsertChild(int idx, GraphicObject g)` | __ |
| [[/images/method.jpg]] | `void OnChildLayoutChanges(object sender, LayoutingEventArgs arg)` | __ |
| [[/images/method.jpg]] | `void OnDataSourceChanged(object sender, DataSourceChangeEventArgs e)` | __ |
| [[/images/method.jpg]] | `void OnLayoutChanges(LayoutingType layoutType)` | _trigger dependant sizing component update_ |
| [[/images/method.jpg]] | `void putWidgetOnBottom(GraphicObject w)` | __ |
| [[/images/method.jpg]] | `void putWidgetOnTop(GraphicObject w)` | __ |
| [[/images/method.jpg]] | `void RemoveChild(GraphicObject child)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `ChildrenCleared` | __ |
