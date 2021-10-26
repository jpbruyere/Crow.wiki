Base class for all templated widget 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `TemplatedControl`
  - [`CheckBox`](Crow.CheckBox)
  - [`ColorPicker`](Crow.ColorPicker)
  - [`ColorPicker2`](Crow.ColorPicker2)
  - [`DirectoryView`](Crow.DirectoryView)
  - [`EnumSelector`](Crow.EnumSelector)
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
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Caption` | _a caption being recurrent need in templated widget, it is declared here._ |
| [[/images/property.jpg]] | `Template` | _Template path or IML fragment._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `Widget FindByName(string nameToFind)` | _override search method from Widget to prevent searching inside template_ |
| [[/images/method.jpg]] | `Widget FindByNameInTemplate(string nameToFind)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
