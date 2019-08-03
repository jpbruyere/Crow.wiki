group container that stacked its children horizontally or vertically 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`Widget`](Crow.Widget)
    - [`Group`](Crow.Group)
      - `GenericStack`
        - [`DockStack`](Crow.DockStack)
        - [`EnumSelector`](Crow.EnumSelector)
        - [`HorizontalStack`](Crow.HorizontalStack)
        - [`VerticalStack`](Crow.VerticalStack)
        - [`Wrapper`](Crow.Wrapper)
#### Syntax

```csharp
public class GenericStack : Group
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` GenericStack (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `ArrangeChildren` | __ |
| [[/images/property.jpg]] | `Orientation` | __ |
| [[/images/property.jpg]] | `Spacing` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void ChildrenLayoutingConstraints(ref LayoutingType layoutType)` | _By default in groups, LayoutingType.ArrangeChildren is reset_ |
| [[/images/method.jpg]] | `void ClearChildren()` | __ |
| [[/images/method.jpg]] | `void ComputeChildrenPositions()` | __ |
| [[/images/method.jpg]] | `void OnChildLayoutChanges(object sender, LayoutingEventArgs arg)` | __ |
| [[/images/method.jpg]] | `void RemoveChild(Widget child)` | __ |
| [[/images/method.jpg]] | `bool UpdateLayout(LayoutingType layoutType)` | _Update layout component only one at a time, this is where the computation of alignement and size take place. The redrawing will only be triggered if final slot size has changed_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
