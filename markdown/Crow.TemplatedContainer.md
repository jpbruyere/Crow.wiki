base class for new containers that will use templates. 


TemplatedControl's **must** provide a widget of the [`Container`](Container) class named **_'Content'_** inside their template tree


**namespace**:  `Crow`


#### Inheritance Hierarchy

- `TemplatedContainer`
  - [`Button`](Crow.Button)
  - [`Expandable`](Crow.Expandable)
  - [`GroupBox`](Crow.GroupBox)
  - [`Popper`](Crow.Popper)
  - [`Window`](Crow.Window)
#### Syntax

```csharp
public class TemplatedContainer : TemplatedControl
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` TemplatedContainer (Interface iface, string style=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Content` | _Single child of this templated container._ |
| [[/images/property.jpg]] | `HasContent` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `bool Contains(Widget goToFind)` | __ |
| [[/images/method.jpg]] | `Widget FindByName(string nameToFind)` | __ |
| [[/images/method.jpg]] | `T FindByType< T >()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
