



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`TemplatedControl`](Crow.TemplatedControl)
        - `TemplatedGroup`
          - [`ListBox`](Crow.ListBox)
          - [`Menu`](Crow.Menu)
          - [`TreeView`](Crow.TreeView)
#### Syntax

```csharp
public class TemplatedGroup : TemplatedControl
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` TemplatedGroup (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Data` | __ |
| [[/images/property.jpg]] | `DataTest` | _Use to define condition on Data item for selecting among ItemTemplates. Default value is 'TypeOf' for selecting Template depending on Type of Data. Other possible values are properties of Data_ |
| [[/images/property.jpg]] | `HasItems` | __ |
| [[/images/property.jpg]] | `Items` | __ |
| [[/images/property.jpg]] | `ItemTemplate` | _Item templates file path, on disk or embedded._ |
| [[/images/property.jpg]] | `SelectedIndex` | __ |
| [[/images/property.jpg]] | `SelectedItem` | __ |
| [[/images/property.jpg]] | `SelectionBackground` | __ |
| [[/images/property.jpg]] | `SelectionForeground` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddItem(GraphicObject g)` | __ |
| [[/images/method.jpg]] | `void ClearItems()` | __ |
| [[/images/method.jpg]] | `bool Contains(GraphicObject goToFind)` | __ |
| [[/images/method.jpg]] | `GraphicObject FindByName(string nameToFind)` | _override search method from GraphicObject to prevent searching inside template_ |
| [[/images/method.jpg]] | `void RemoveItem(GraphicObject g)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `Loaded` | __ |
| [[/images/event.jpg]] | `SelectedItemChanged` | __ |
