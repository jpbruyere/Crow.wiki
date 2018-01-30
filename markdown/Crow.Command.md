helper class to bind in one step icon, caption, action, and validity tests to a controls 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`IValueChange`](Crow.IValueChange)
  - `Command`
#### Syntax

```csharp
public class Command : IValueChange
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Command (Action _executeAction)` | _Initializes a new instance of Command with the action pass as argument._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `CanExecute` | _if true, action defined in this command may be executed,_ |
| [[/images/property.jpg]] | `Caption` | _label to display in the bound control_ |
| [[/images/property.jpg]] | `Icon` | _Icon to display in the bound control_ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Execute()` | _trigger the execution of the command_ |
| [[/images/method.jpg]] | `void NotifyValueChanged(string MemberName, object _value)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `ValueChanged` | __ |
