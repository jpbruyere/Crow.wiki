helper class to bind in one step icon, caption, action, and validity tests to a controls 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `ToggleCommand`
#### Syntax

```csharp
public class ToggleCommand : Command, IToggle
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` ToggleCommand (ICommandHost _host, string caption, Binding< bool > toggleBinding, string icon=null, KeyBinding _keyBinding=null, Binding< bool > _canExecuteBinding=null)` | __
| [[/images/method.jpg]] | ` ToggleCommand (ICommandHost _host, string caption, Binding< bool > toggleBinding, string icon=null, KeyBinding _keyBinding=null, bool _canExecute=true)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `IsToggleable` | __ |
| [[/images/property.jpg]] | `IsToggled` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Execute(object sender=null)` | _trigger the execution of the command_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `ToggleOff` | __ |
| [[/images/event.jpg]] | `ToggleOn` | __ |
