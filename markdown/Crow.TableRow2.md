



**namespace**:  `Crow`


#### Inheritance Hierarchy

- `TableRow2`
#### Syntax

```csharp
public class TableRow2 : Group, ISelectable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `IsSelected` | __ |
| [[/images/property.jpg]] | `Table` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void ChildrenLayoutingConstraints(ILayoutable layoutable, ref LayoutingType layoutType)` | _Used to prevent some layouting type in children. For example, in the GenericStack, x layouting is dismissed in the direction of the stacking to let the parent arrange children in the x direction._ |
| [[/images/method.jpg]] | `void OnLayoutChanges(LayoutingType layoutType)` | _trigger dependant sizing component update_ |
| [[/images/method.jpg]] | `void onMouseMove(object sender, MouseMoveEventArgs e)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `Selected` | __ |
| [[/images/event.jpg]] | `Unselected` | __ |
