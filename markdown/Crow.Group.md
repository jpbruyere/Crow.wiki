



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`Widget`](Crow.Widget)
    - `Group`
      - [`GenericStack`](Crow.GenericStack)
      - [`Grid`](Crow.Grid)
      - [`TabView`](Crow.TabView)
#### Syntax

```csharp
public class Group : Widget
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
| [[/images/method.jpg]] | `void AddChild(Widget g)` | __ |
| [[/images/method.jpg]] | `void checkHoverWidget(MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void ClearChildren()` | __ |
| [[/images/method.jpg]] | `bool Contains(Widget goToFind)` | __ |
| [[/images/method.jpg]] | `void DeleteChild(Widget child)` | __ |
| [[/images/method.jpg]] | `void DeleteChild(int idx)` | __ |
| [[/images/method.jpg]] | `Widget FindByName(string nameToFind)` | __ |
| [[/images/method.jpg]] | `void InsertChild(int idx, Widget g)` | __ |
| [[/images/method.jpg]] | `void OnChildLayoutChanges(object sender, LayoutingEventArgs arg)` | __ |
| [[/images/method.jpg]] | `void OnDataSourceChanged(object sender, DataSourceChangeEventArgs e)` | __ |
| [[/images/method.jpg]] | `void OnLayoutChanges(LayoutingType layoutType)` | _trigger dependant sizing component update_ |
| [[/images/method.jpg]] | `void putWidgetOnBottom(Widget w)` | __ |
| [[/images/method.jpg]] | `void putWidgetOnTop(Widget w)` | __ |
| [[/images/method.jpg]] | `void RemoveChild(Widget child)` | __ |
| [[/images/method.jpg]] | `void RemoveChild(int idx)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `ChildrenCleared` | __ |
