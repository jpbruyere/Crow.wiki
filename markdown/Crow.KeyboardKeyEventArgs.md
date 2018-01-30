Defines the event data for KeyboardDevice events. 


Do not cache instances of this type outside their event handler. If necessary, you can clone a KeyboardEventArgs instance using the `KeyboardKeyEventArgs(KeyboardKeyEventArgs)` constructor. 


**namespace**:  `Crow`


#### Inheritance Hierarchy

- `EventArgs`
  - `KeyboardKeyEventArgs`
#### Syntax

```csharp
public class KeyboardKeyEventArgs
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` KeyboardKeyEventArgs (Key _key, bool _repeat, KeyboardState _state)` | _Constructs a new KeyboardEventArgs instance._
| [[/images/method.jpg]] | ` KeyboardKeyEventArgs (KeyboardKeyEventArgs args)` | _Constructs a new KeyboardEventArgs instance._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Alt` | _Gets a value indicating whether OpenTK.Input.KeyModifiers.Alt is pressed._ |
| [[/images/property.jpg]] | `Control` | _Gets a value indicating whether OpenTK.Input.KeyModifiers.Control is pressed._ |
| [[/images/property.jpg]] | `IsRepeat` | _Gets a System.Boolean indicating whether this key event is a repeat._ |
| [[/images/property.jpg]] | `Key` | _Gets the `Key` that generated this event._ |
| [[/images/property.jpg]] | `Keyboard` | _Gets the current OpenTK.Input.KeyboardState._ |
| [[/images/property.jpg]] | `Modifiers` | _Gets a bitwise combination representing the OpenTK.Input.KeyModifiers that are currently pressed._ |
| [[/images/property.jpg]] | `ScanCode` | _Gets the scancode which generated this event._ |
| [[/images/property.jpg]] | `Shift` | _Gets a value indicating whether OpenTK.Input.KeyModifiers.Shift is pressed._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
