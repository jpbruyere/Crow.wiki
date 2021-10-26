group container that stacked its children horizontally or vertically 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `GenericStack`
  - [`DockStack`](Crow.DockStack)
  - [`HorizontalStack`](Crow.HorizontalStack)
  - [`ScrollingStack`](Crow.ScrollingStack)
  - [`VerticalStack`](Crow.VerticalStack)
  - [`Wrapper`](Crow.Wrapper)
#### Syntax

```csharp
public class GenericStack : Group
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` GenericStack (Interface iface, string style=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `ArrangeChildren` | __ |
| [[/images/property.jpg]] | `Orientation` | __ |
| [[/images/property.jpg]] | `Spacing` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddChild(Widget child)` | __ |
| [[/images/method.jpg]] | `void ChildrenLayoutingConstraints(ILayoutable layoutable, ref LayoutingType layoutType)` | _Used to prevent some layouting type in children. For example, in the GenericStack, x layouting is dismissed in the direction of the stacking to let the parent arrange children in the x direction._ |
| [[/images/method.jpg]] | `void ClearChildren()` | __ |
| [[/images/method.jpg]] | `void ComputeChildrenPositions()` | __ |
| [[/images/method.jpg]] | `int measureRawSize(LayoutingType lt)` | _return size of content + margins_ |
| [[/images/method.jpg]] | `void OnChildLayoutChanges(object sender, LayoutingEventArgs arg)` | __ |
| [[/images/method.jpg]] | `void RemoveChild(Widget child)` | __ |
| [[/images/method.jpg]] | `bool UpdateLayout(LayoutingType layoutType)` | _Update layout component only one at a time, this is where the computation of alignement and size take place. The redrawing will only be triggered if final slot size has changed_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
