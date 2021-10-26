Base abstract class for commands with an execute method. 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Command`
  - [`ToggleCommand`](Crow.ToggleCommand)
#### Syntax

```csharp
public class Command : CommandBase
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Command ()` | __
| [[/images/method.jpg]] | ` Command (string caption, string icon=null, bool _canExecute=true)` | __
| [[/images/method.jpg]] | ` Command (ICommandHost _host, string caption, string icon, KeyBinding _keyBinding=null, bool _canExecute=true)` | __
| [[/images/method.jpg]] | ` Command (ICommandHost _host, string caption, string icon, KeyBinding _keyBinding=null, Binding< bool > _canExecuteBinding=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `CanExecute` | _if true, command may be executed,_ |
| [[/images/property.jpg]] | `HasCanExecuteBinding` | __ |
| [[/images/property.jpg]] | `HasKeyBinding` | __ |
| [[/images/property.jpg]] | `KeyBinding` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `void Execute(object sender=null)` | _trigger the execution of the command_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
