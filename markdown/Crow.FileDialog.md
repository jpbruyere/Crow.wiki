templated control for selecting files 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`Group`](Crow.Group)
      - [`ILayoutable`](Crow.ILayoutable)
        - [`Widget`](Crow.Widget)
          - [`PrivateContainer`](Crow.PrivateContainer)
            - [`TemplatedControl`](Crow.TemplatedControl)
              - [`TemplatedContainer`](Crow.TemplatedContainer)
                - [`Window`](Crow.Window)
                  - `FileDialog`
#### Syntax

```csharp
public class FileDialog : Window
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` FileDialog (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `CurrentDirectory` | __ |
| [[/images/property.jpg]] | `SearchPattern` | __ |
| [[/images/property.jpg]] | `SelectedDirectory` | __ |
| [[/images/property.jpg]] | `SelectedFile` | __ |
| [[/images/property.jpg]] | `SelectedFileFullPath` | __ |
| [[/images/property.jpg]] | `ShowFiles` | __ |
| [[/images/property.jpg]] | `ShowHidden` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void goUpDirClick(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onDVSelectedItemChanged(object sender, SelectionChangeEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onFVSelectedItemChanged(object sender, SelectionChangeEventArgs e)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `OkClicked` | __ |
