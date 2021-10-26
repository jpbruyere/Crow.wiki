templated button control 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Button`
#### Syntax

```csharp
public class Button : TemplatedContainer
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Button (Interface iface, string style=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Caption` | __ |
| [[/images/property.jpg]] | `Command` | __ |
| [[/images/property.jpg]] | `Icon` | __ |
| [[/images/property.jpg]] | `IsEnabled` | __ |
| [[/images/property.jpg]] | `IsPressed` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void onMouseClick(object sender, MouseButtonEventArgs e)` | _Default mouse click method. A click is a press and release without mouving combination._ |
| [[/images/method.jpg]] | `void onMouseDown(object sender, MouseButtonEventArgs e)` | _Default mouse button press method. The `MouseDown` event is raised from withing it._ |
| [[/images/method.jpg]] | `void onMouseUp(object sender, MouseButtonEventArgs e)` | _Default mouse button release method. The `MouseUp` event is raised from withing it._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `Pressed` | __ |
| [[/images/event.jpg]] | `Released` | __ |
