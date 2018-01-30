



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - `Label`
      - [`TextBox`](Crow.TextBox)
#### Syntax

```csharp
public class Label : GraphicObject
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Label (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `CurrentColumn` | __ |
| [[/images/property.jpg]] | `CurrentLine` | __ |
| [[/images/property.jpg]] | `CurrentPosition` | __ |
| [[/images/property.jpg]] | `HorizontalStretch` | __ |
| [[/images/property.jpg]] | `Multiline` | __ |
| [[/images/property.jpg]] | `SelBegin` | _Selection begin position in char units_ |
| [[/images/property.jpg]] | `Selectable` | __ |
| [[/images/property.jpg]] | `SelectedText` | __ |
| [[/images/property.jpg]] | `SelectionBackground` | __ |
| [[/images/property.jpg]] | `selectionEnd` | __ |
| [[/images/property.jpg]] | `SelectionForeground` | __ |
| [[/images/property.jpg]] | `selectionIsEmpty` | __ |
| [[/images/property.jpg]] | `SelRelease` | __ |
| [[/images/property.jpg]] | `Text` | __ |
| [[/images/property.jpg]] | `TextAlignment` | __ |
| [[/images/property.jpg]] | `VerticalStretch` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void DeleteChar()` | __ |
| [[/images/method.jpg]] | `void GotoWordEnd()` | __ |
| [[/images/method.jpg]] | `void GotoWordStart()` | __ |
| [[/images/method.jpg]] | `bool MoveLeft()` | _Moves cursor one char to the left._ |
| [[/images/method.jpg]] | `bool MoveRight()` | _Moves cursor one char to the right._ |
| [[/images/method.jpg]] | `void onMouseDoubleClick(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseDown(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseEnter(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseLeave(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseMove(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseUp(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void OnTextChanged(Object sender, TextChangeEventArgs e)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `TextChanged` | __ |
