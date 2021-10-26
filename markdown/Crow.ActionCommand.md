helper class to bind in one step icon, caption, action, and validity tests to a controls 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `ActionCommand`
#### Syntax

```csharp
public class ActionCommand : Command
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` ActionCommand ()` | __
| [[/images/method.jpg]] | ` ActionCommand (Action _executeAction)` | _Initializes a new instance of Command with the action passed as argument._
| [[/images/method.jpg]] | ` ActionCommand (Action< object > _executeAction)` | _Initializes a new instance of Command with the action<object> passed as argument._
| [[/images/method.jpg]] | ` ActionCommand (string caption, Action executeAction, string icon=null, bool _canExecute=true)` | __
| [[/images/method.jpg]] | ` ActionCommand (string caption, Action< object > executeAction, string icon=null, bool _canExecute=true)` | __
| [[/images/method.jpg]] | ` ActionCommand (ICommandHost _host, string caption, Action executeAction, string icon=null, KeyBinding _keyBinding=null, Binding< bool > _canExecuteBinding=null)` | __
| [[/images/method.jpg]] | ` ActionCommand (ICommandHost _host, string caption, Action< object > executeAction, string icon=null, KeyBinding _keyBinding=null, Binding< bool > _canExecuteBinding=null)` | __
| [[/images/method.jpg]] | ` ActionCommand (Action< T > _executeAction)` | __
| [[/images/method.jpg]] | ` ActionCommand (string caption, Action< T > executeAction, string icon=null, bool _canExecute=true)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Execute(object sender=null)` | _trigger the execution of the command_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
