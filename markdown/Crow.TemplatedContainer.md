base class for new containers that will use templates. 


TemplatedControl's **must** provide a widget of the [`Container`](Container) class named **_'Content'_** inside their template tree 


**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`TemplatedControl`](Crow.TemplatedControl)
        - `TemplatedContainer`
          - [`Button`](Crow.Button)
          - [`Expandable`](Crow.Expandable)
          - [`GroupBox`](Crow.GroupBox)
          - [`Popper`](Crow.Popper)
          - [`TabItem`](Crow.TabItem)
          - [`Window`](Crow.Window)
#### Syntax

```csharp
public class TemplatedContainer : TemplatedControl
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` TemplatedContainer (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Content` | _Single child of this templated container._ |
| [[/images/property.jpg]] | `HasContent` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `bool Contains(GraphicObject goToFind)` | __ |
| [[/images/method.jpg]] | `GraphicObject FindByName(string nameToFind)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
