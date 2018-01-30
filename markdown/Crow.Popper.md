



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`TemplatedControl`](Crow.TemplatedControl)
        - [`TemplatedContainer`](Crow.TemplatedContainer)
          - `Popper`
#### Syntax

```csharp
public class Popper : TemplatedContainer
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Popper (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `CanPop` | __ |
| [[/images/property.jpg]] | `Content` | __ |
| [[/images/property.jpg]] | `IsPopped` | __ |
| [[/images/property.jpg]] | `PopDirection` | __ |
| [[/images/property.jpg]] | `PopHeight` | __ |
| [[/images/property.jpg]] | `PopWidth` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void checkHoverWidget(MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `bool MouseIsIn(Point m)` | __ |
| [[/images/method.jpg]] | `void onMouseLeave(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onPop(object sender, EventArgs e)` | __ |
| [[/images/method.jpg]] | `void onUnpop(object sender, EventArgs e)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `Popped` | __ |
| [[/images/event.jpg]] | `Unpoped` | __ |
