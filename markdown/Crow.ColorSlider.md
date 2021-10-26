Color component slider with background gradient ranging from 0 to 1 for this component value. 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `ColorSlider`
#### Syntax

```csharp
public class ColorSlider : Widget
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` ColorSlider (Interface iface, string style=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Component` | __ |
| [[/images/property.jpg]] | `CurrentColor` | __ |
| [[/images/property.jpg]] | `CursorType` | __ |
| [[/images/property.jpg]] | `Orientation` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void OnLayoutChanges(LayoutingType layoutType)` | _trigger dependant sizing component update_ |
| [[/images/method.jpg]] | `void onMouseDown(object sender, MouseButtonEventArgs e)` | _Default mouse button press method. The `MouseDown` event is raised from withing it._ |
| [[/images/method.jpg]] | `void onMouseMove(object sender, MouseMoveEventArgs e)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
