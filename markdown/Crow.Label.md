Simple label widget possibly multiline but without tabulation handling. 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Label`
  - [`TextBox`](Crow.TextBox)
#### Syntax

```csharp
public class Label : Widget, IEditableTextWidget
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Label (Interface iface, string style=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `CurrentColumn` | __ |
| [[/images/property.jpg]] | `CurrentLine` | __ |
| [[/images/property.jpg]] | `Multiline` | _If 'true', linebreaks will be interpreted. If 'false', linebreaks are threated as unprintable unicode characters. Default value is 'False'._ |
| [[/images/property.jpg]] | `SelectedText` | __ |
| [[/images/property.jpg]] | `Selection` | _Current Selected text span. May be used to set current position, or current selection._ |
| [[/images/property.jpg]] | `SelectionBackground` | _Background color for selected text inside this label._ |
| [[/images/property.jpg]] | `SelectionForeground` | _Selected text color inside this label._ |
| [[/images/property.jpg]] | `SelectionIsEmpty` | __ |
| [[/images/property.jpg]] | `Text` | _Text to display in this label. May include linebreaks if Multiline is 'true'. If Multiline is false, linebreaks will be treated as unrecognized unicode char._ |
| [[/images/property.jpg]] | `TextAlignment` | _If measure is not 'Fit', align text inside the bounds of this label._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `bool DrawCursor(Context ctx, out Rectangle rect)` | _Draw text cursor in widget with screen coordinates. This interface when implemented is called automatically by the Interface to make the cursor blink. The blinking frequency is controlled by Interface.TEXT_CURSOR_BLINK_FREQUENCY static field._ |
| [[/images/method.jpg]] | `void GotoWordEnd()` | __ |
| [[/images/method.jpg]] | `void GotoWordStart()` | __ |
| [[/images/method.jpg]] | `bool LineMove(int lineDiff)` | __ |
| [[/images/method.jpg]] | `int measureRawSize(LayoutingType lt)` | _return size of content + margins_ |
| [[/images/method.jpg]] | `bool MoveLeft()` | _Moves cursor one char to the left._ |
| [[/images/method.jpg]] | `bool MoveRight()` | __ |
| [[/images/method.jpg]] | `void onKeyDown(object sender, KeyEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseDoubleClick(object sender, MouseButtonEventArgs e)` | _Default mouse double click method. A double click is two consecutive press and release without mouving combination. within a delay defined by `Interface.DOUBLECLICK_TRESHOLD`_ |
| [[/images/method.jpg]] | `void onMouseDown(object sender, MouseButtonEventArgs e)` | _Default mouse button press method. The `MouseDown` event is raised from withing it._ |
| [[/images/method.jpg]] | `void onMouseEnter(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseMove(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseUp(object sender, MouseButtonEventArgs e)` | _Default mouse button release method. The `MouseUp` event is raised from withing it._ |
| [[/images/method.jpg]] | `void OnTextChanged(Object sender, TextChangeEventArgs e)` | __ |
| [[/images/method.jpg]] | `void SetCursorPosition(int position)` | _Set current cursor position in label._ |
| [[/images/method.jpg]] | `bool UpdateLayout(LayoutingType layoutType)` | _Update layout component only one at a time, this is where the computation of alignement and size take place. The redrawing will only be triggered if final slot size has changed_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `TextChanged` | _Occurs when Text has changed._ |
