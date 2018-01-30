Base class for all templated widget 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - `TemplatedControl`
        - [`CheckBox`](Crow.CheckBox)
        - [`ColorPicker`](Crow.ColorPicker)
        - [`DirectoryView`](Crow.DirectoryView)
        - [`NumericControl`](Crow.NumericControl)
        - [`RadioButton`](Crow.RadioButton)
        - [`TemplatedContainer`](Crow.TemplatedContainer)
        - [`TemplatedGroup`](Crow.TemplatedGroup)
#### Syntax

```csharp
public class TemplatedControl : PrivateContainer
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` TemplatedControl (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Caption` | _a caption being recurrent need in templated widget, it is declared here._ |
| [[/images/property.jpg]] | `Template` | _Template path_ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `GraphicObject FindByName(string nameToFind)` | _override search method from GraphicObject to prevent searching inside template_ |
| [[/images/method.jpg]] | `void Initialize()` | _Initialize this Graphic object instance by setting style and default values and loading template if required_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
