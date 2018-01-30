templated control whose content can be hidden and shown on demand 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`TemplatedControl`](Crow.TemplatedControl)
        - [`TemplatedContainer`](Crow.TemplatedContainer)
          - `Expandable`
#### Syntax

```csharp
public class Expandable : TemplatedContainer
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Expandable (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Image` | __ |
| [[/images/property.jpg]] | `IsExpandable` | __ |
| [[/images/property.jpg]] | `IsExpanded` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void onClickForExpand(object sender, MouseButtonEventArgs e)` | _mouse click event handler for easy expand triggering in IML_ |
| [[/images/method.jpg]] | `void onCollapse(object sender, EventArgs e)` | __ |
| [[/images/method.jpg]] | `void onExpand(object sender, EventArgs e)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `Collapse` | _Occurs when control is collapsed._ |
| [[/images/event.jpg]] | `Expand` | _Occurs when control is expanded._ |
