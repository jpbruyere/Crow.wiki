



**namespace**:  `Crow`


#### Inheritance Hierarchy

- `TemplatedGroup`
  - [`DirectoryView2`](Crow.DirectoryView2)
  - [`ListBox`](Crow.ListBox)
  - [`Menu`](Crow.Menu)
  - [`TabView`](Crow.TabView)
  - [`TabView2`](Crow.TabView2)
  - [`TreeView`](Crow.TreeView)
#### Syntax

```csharp
public class TemplatedGroup : TemplatedControl
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Data` | __ |
| [[/images/property.jpg]] | `DataTest` | _Use to define condition on Data item for selecting among ItemTemplates. Default value is 'TypeOf' for selecting Template depending on Type of Data. Other possible values are properties of Data_ |
| [[/images/property.jpg]] | `HasItems` | __ |
| [[/images/property.jpg]] | `HasItemTemplates` | _True if this templated group contains at least one item template._ |
| [[/images/property.jpg]] | `Items` | __ |
| [[/images/property.jpg]] | `ItemTemplate` | _Item templates file path, on disk or embedded._ |
| [[/images/property.jpg]] | `SelectedIndex` | __ |
| [[/images/property.jpg]] | `SelectedItem` | __ |
| [[/images/property.jpg]] | `UseLoadingThread` | _Use anothred thread for loading items, default value is true._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddItem(Widget g)` | __ |
| [[/images/method.jpg]] | `void ClearItems()` | __ |
| [[/images/method.jpg]] | `bool Contains(Widget goToFind)` | __ |
| [[/images/method.jpg]] | `Widget FindByName(string nameToFind)` | _override search method from Widget to prevent searching inside template_ |
| [[/images/method.jpg]] | `T FindByType< T >()` | __ |
| [[/images/method.jpg]] | `void OnInsertClick(object sender, MouseEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onKeyDown(object sender, KeyEventArgs e)` | __ |
| [[/images/method.jpg]] | `void OnRemoveClick(object sender, MouseEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onSelectedItemChanged(object sender, SelectionChangeEventArgs e)` | __ |
| [[/images/method.jpg]] | `void OnUpdateClick(object sender, MouseEventArgs e)` | __ |
| [[/images/method.jpg]] | `void RemoveItem(Widget g, bool disposeChild=true)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `Loaded` | __ |
| [[/images/event.jpg]] | `SelectedItemChanged` | __ |
| [[/images/event.jpg]] | `SelectedItemContainerChanged` | _raised when root widget of item template is a 'ListItem' and this item is selected._ |
