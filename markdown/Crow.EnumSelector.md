Convenient widget for selecting value among enum values. This is a templated control expecting a 'Group' widget named 'Content' inside the template to handle the enum values display. 


Instanced RadioButton's names are set to enum values, and Tags are populated with a string build with 'IconsPrefix+EnumValueName+IconsExtension to ease associating icons with values. There's many other way to use this control, for examples see 'testEnumSelector.crow' in the samples directory. 


**namespace**:  `Crow`


#### Inheritance Hierarchy

- `EnumSelector`
#### Syntax

```csharp
public class EnumSelector : TemplatedControl
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` EnumSelector (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `BitFieldExcludeMask` | _Include mask for bitfields. Used to ignore enum values in display._ |
| [[/images/property.jpg]] | `EnumValue` | _Current Selected Value(s)._ |
| [[/images/property.jpg]] | `ForceRadioButton` | _if enum has the 'Flag' attribte, CheckBox will be used. RadioButton may still be forced by setting 'ForceRadioButton'='true'_ |
| [[/images/property.jpg]] | `IconsExtension` | __ |
| [[/images/property.jpg]] | `IconsPrefix` | __ |
| [[/images/property.jpg]] | `ItemStyle` | _Enum values are presented with RadioButton or CheckBox controls. Here you may specify a template to use for the radio buttons._ |
| [[/images/property.jpg]] | `RadioButtonStyle` | _Enum values are presented with RadioButton or CheckBox controls. Here you may specify a template to use for the radio buttons._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
