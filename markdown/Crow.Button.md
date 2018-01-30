templated button control 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`TemplatedControl`](Crow.TemplatedControl)
        - [`TemplatedContainer`](Crow.TemplatedContainer)
          - `Button`
#### Syntax

```csharp
public class Button : TemplatedContainer
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Button (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Image` | __ |
| [[/images/property.jpg]] | `IsPressed` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void onMouseDown(object sender, MouseButtonEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseUp(object sender, MouseButtonEventArgs e)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `Pressed` | __ |
| [[/images/event.jpg]] | `Released` | __ |
