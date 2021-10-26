



**namespace**:  `Crow`


#### Inheritance Hierarchy

- `CommandGroup`
#### Syntax

```csharp
public class CommandGroup : CommandBase
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` CommandGroup ()` | __
| [[/images/method.jpg]] | ` CommandGroup (string caption, string icon, params CommandBase[] commands)` | __
| [[/images/method.jpg]] | ` CommandGroup (string caption, params CommandBase[] commands)` | __
| [[/images/method.jpg]] | ` CommandGroup (params CommandBase[] commands)` | __
| [[/images/method.jpg]] | ` CommandGroup (ICommandHost host)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Commands` | __ |
| [[/images/property.jpg]] | `Count` | __ |
| [[/images/property.jpg]] | `IsReadOnly` | __ |
| [[/images/property.jpg]] | `this[int index]` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Add(CommandBase item)` | __ |
| [[/images/method.jpg]] | `void Add(params CommandBase[] items)` | __ |
| [[/images/method.jpg]] | `void Clear()` | __ |
| [[/images/method.jpg]] | `bool Contains(CommandBase item)` | __ |
| [[/images/method.jpg]] | `void CopyTo(CommandBase[] array, int arrayIndex)` | __ |
| [[/images/method.jpg]] | `IEnumerator GetEnumerator()` | __ |
| [[/images/method.jpg]] | `int IndexOf(CommandBase item)` | __ |
| [[/images/method.jpg]] | `void Insert(int index, CommandBase item)` | __ |
| [[/images/method.jpg]] | `bool Remove(CommandBase item)` | __ |
| [[/images/method.jpg]] | `void Remove(params CommandBase[] items)` | __ |
| [[/images/method.jpg]] | `void RemoveAt(int index)` | __ |
| [[/images/method.jpg]] | `void ToggleAllCommand(bool canExecute)` | _Set boolean value for the CanExecute state of all commands_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
