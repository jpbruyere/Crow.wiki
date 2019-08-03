Scrolling text box optimized for monospace fonts, for coding 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`TemplatedControl`](Crow.TemplatedControl)
        - [`TemplatedGroup`](Crow.TemplatedGroup)
          - [`Fill`](Crow.Fill)
            - [`SolidColor`](Crow.SolidColor)
              - `ScrollingTextBox`
#### Syntax

```csharp
public class ScrollingTextBox : ScrollingObject
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` ScrollingTextBox (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `CurrentColumn` | __ |
| [[/images/property.jpg]] | `CurrentLine` | __ |
| [[/images/property.jpg]] | `CurrentPosition` | __ |
| [[/images/property.jpg]] | `Font` | __ |
| [[/images/property.jpg]] | `SelBegin` | _Selection begin position in char units (line, column)_ |
| [[/images/property.jpg]] | `SelectedText` | __ |
| [[/images/property.jpg]] | `SelectionBackground` | __ |
| [[/images/property.jpg]] | `selectionEnd` | __ |
| [[/images/property.jpg]] | `SelectionForeground` | __ |
| [[/images/property.jpg]] | `selectionIsEmpty` | __ |
| [[/images/property.jpg]] | `SelRelease` | _Selection release position in char units (line, column)_ |
| [[/images/property.jpg]] | `Text` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void DeleteChar()` | __ |
| [[/images/method.jpg]] | `void GotoWordEnd()` | __ |
| [[/images/method.jpg]] | `void GotoWordStart()` | __ |
| [[/images/method.jpg]] | `bool MoveLeft()` | _Moves cursor one char to the left._ |
| [[/images/method.jpg]] | `bool MoveRight()` | _Moves cursor one char to the right._ |
| [[/images/method.jpg]] | `void onKeyDown(object sender, KeyboardKeyEventArgs e)` | _Process scrolling with arrow keys, home and end keys._ |
| [[/images/method.jpg]] | `void onKeyPress(object sender, KeyPressEventArgs e)` | __ |
| [[/images/method.jpg]] | `void OnLayoutChanges(LayoutingType layoutType)` | _trigger dependant sizing component update_ |
| [[/images/method.jpg]] | `void onMouseDoubleClick(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseDown(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseEnter(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseLeave(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseMove(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseUp(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void OnTextChanged(Object sender, EventArgs e)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `TextChanged` | __ |
