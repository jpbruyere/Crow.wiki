



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`Widget`](Crow.Widget)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`TemplatedControl`](Crow.TemplatedControl)
        - [`TemplatedGroup`](Crow.TemplatedGroup)
          - [`Menu`](Crow.Menu)
            - `MenuItem`
#### Syntax

```csharp
public class MenuItem : Menu
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` MenuItem (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Caption` | __ |
| [[/images/property.jpg]] | `Command` | __ |
| [[/images/property.jpg]] | `Icon` | __ |
| [[/images/property.jpg]] | `IsEnabled` | __ |
| [[/images/property.jpg]] | `IsOpened` | __ |
| [[/images/property.jpg]] | `PopHeight` | __ |
| [[/images/property.jpg]] | `PopWidth` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddItem(Widget g)` | __ |
| [[/images/method.jpg]] | `bool MouseIsIn(Point m)` | __ |
| [[/images/method.jpg]] | `void onMouseClick(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseEnter(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseLeave(object sender, MouseMoveEventArgs e)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `Close` | __ |
| [[/images/event.jpg]] | `Open` | __ |
