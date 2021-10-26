



**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Group`
  - [`GenericStack`](Crow.GenericStack)
  - [`Grid`](Crow.Grid)
  - [`TableRow2`](Crow.TableRow2)
#### Syntax

```csharp
public class Group : GroupBase
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Group ()` | __
| [[/images/method.jpg]] | ` Group (Interface iface, string style=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void ClearChildren()` | __ |
| [[/images/method.jpg]] | `void InsertChild(int idx, Widget g)` | __ |
| [[/images/method.jpg]] | `int measureRawSize(LayoutingType lt)` | _return size of content + margins_ |
| [[/images/method.jpg]] | `void OnChildLayoutChanges(object sender, LayoutingEventArgs arg)` | __ |
| [[/images/method.jpg]] | `void OnLayoutChanges(LayoutingType layoutType)` | _trigger dependant sizing component update_ |
| [[/images/method.jpg]] | `void RemoveChild(Widget child)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `ChildrenCleared` | __ |
