



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`Group`](Crow.Group)
      - `TabView`
#### Syntax

```csharp
public class TabView : Group
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` TabView ()` | __
| [[/images/method.jpg]] | ` TabView (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `ArrangeChildren` | __ |
| [[/images/property.jpg]] | `Orientation` | __ |
| [[/images/property.jpg]] | `SelectedTab` | __ |
| [[/images/property.jpg]] | `Spacing` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddChild(GraphicObject child)` | __ |
| [[/images/method.jpg]] | `void checkHoverWidget(MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void DeleteChild(GraphicObject child)` | __ |
| [[/images/method.jpg]] | `bool UpdateLayout(LayoutingType layoutType)` | _Update layout component only one at a time, this is where the computation of alignement and size take place. The redrawing will only be triggered if final slot size has changed_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
