



**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Popper`
#### Syntax

```csharp
public class Popper : TemplatedContainer, IToggle
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Popper (Interface iface, string style=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `CanPop` | __ |
| [[/images/property.jpg]] | `Content` | __ |
| [[/images/property.jpg]] | `IsPopped` | __ |
| [[/images/property.jpg]] | `IsToggleable` | __ |
| [[/images/property.jpg]] | `IsToggled` | __ |
| [[/images/property.jpg]] | `PopDirection` | __ |
| [[/images/property.jpg]] | `PopHeight` | __ |
| [[/images/property.jpg]] | `PopWidth` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void checkHoverWidget(MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `bool MouseIsIn(Point m)` | __ |
| [[/images/method.jpg]] | `void onMouseClick(object sender, MouseButtonEventArgs e)` | _Default mouse click method. A click is a press and release without mouving combination._ |
| [[/images/method.jpg]] | `void onMouseLeave(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onPop(object sender, EventArgs e)` | __ |
| [[/images/method.jpg]] | `void onUnpop(object sender, EventArgs e)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `Popped` | __ |
| [[/images/event.jpg]] | `ToggleOff` | __ |
| [[/images/event.jpg]] | `ToggleOn` | __ |
| [[/images/event.jpg]] | `Unpoped` | __ |
