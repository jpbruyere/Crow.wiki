



**namespace**:  `Crow`


#### Inheritance Hierarchy

- `TextBox`
#### Syntax

```csharp
public class TextBox : Label
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` TextBox (Interface iface, string style=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `MaxScrollX` | _Horizontal Scrolling maximum value_ |
| [[/images/property.jpg]] | `MaxScrollY` | _Vertical Scrolling maximum value_ |
| [[/images/property.jpg]] | `MouseWheelSpeed` | _Mouse Wheel Scrolling multiplier_ |
| [[/images/property.jpg]] | `ScrollX` | _Horizontal Scrolling Position_ |
| [[/images/property.jpg]] | `ScrollY` | _Vertical Scrolling Position_ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Copy()` | __ |
| [[/images/method.jpg]] | `void Cut()` | __ |
| [[/images/method.jpg]] | `void onKeyDown(object sender, KeyEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onKeyPress(object sender, KeyPressEventArgs e)` | __ |
| [[/images/method.jpg]] | `void OnLayoutChanges(LayoutingType layoutType)` | _trigger dependant sizing component update_ |
| [[/images/method.jpg]] | `void onMouseMove(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseWheel(object sender, MouseWheelEventArgs e)` | _Process scrolling vertically, or if shift is down, vertically_ |
| [[/images/method.jpg]] | `void OnValidate(Object sender, ValidateEventArgs e)` | __ |
| [[/images/method.jpg]] | `void Paste()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `Validate` | _Validate content of the text box. Occurs in non multiline TextBox when 'Enter' key is pressed._ |
