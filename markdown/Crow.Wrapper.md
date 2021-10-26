group control that arrange its children in a direction and jump to the next line or row when no room is left 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Wrapper`
#### Syntax

```csharp
public class Wrapper : GenericStack
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Wrapper (Interface iface, string style=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void ChildrenLayoutingConstraints(ILayoutable layoutable, ref LayoutingType layoutType)` | _Used to prevent some layouting type in children. For example, in the GenericStack, x layouting is dismissed in the direction of the stacking to let the parent arrange children in the x direction._ |
| [[/images/method.jpg]] | `void ComputeChildrenPositions()` | __ |
| [[/images/method.jpg]] | `int measureRawSize(LayoutingType lt)` | _return size of content + margins_ |
| [[/images/method.jpg]] | `void OnChildLayoutChanges(object sender, LayoutingEventArgs arg)` | __ |
| [[/images/method.jpg]] | `void OnLayoutChanges(LayoutingType layoutType)` | _trigger dependant sizing component update_ |
| [[/images/method.jpg]] | `bool UpdateLayout(LayoutingType layoutType)` | _Update layout component only one at a time, this is where the computation of alignement and size take place. The redrawing will only be triggered if final slot size has changed_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
