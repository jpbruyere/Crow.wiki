Table column definition 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Column`
#### Syntax

```csharp
public class Column : IValueChange
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Caption` | __ |
| [[/images/property.jpg]] | `Width` | _column width, special value 'Inherit' will be used to share table width equaly among columns_ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void NotifyValueChanged(string MemberName, object _value)` | __ |
| [[/images/method.jpg]] | `Column Parse(string str)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `ValueChanged` | __ |
