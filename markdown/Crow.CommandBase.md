Base class for Command and CommandGroup. 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `CommandBase`
  - [`Command`](Crow.Command)
  - [`CommandGroup`](Crow.CommandGroup)
#### Syntax

```csharp
public class CommandBase : IValueChange
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Caption` | _label to display in the bound control_ |
| [[/images/property.jpg]] | `Icon` | _Icon to display in the bound control_ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void NotifyValueChanged(string MemberName, object _value)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `ValueChanged` | __ |
