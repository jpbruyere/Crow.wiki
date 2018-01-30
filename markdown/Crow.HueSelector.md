



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`ColorSelector`](Crow.ColorSelector)
      - `HueSelector`
#### Syntax

```csharp
public class HueSelector : ColorSelector
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` HueSelector (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Hue` | __ |
| [[/images/property.jpg]] | `Orientation` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void OnLayoutChanges(LayoutingType layoutType)` | _trigger dependant sizing component update_ |
| [[/images/method.jpg]] | `void Paint(ref Context ctx)` | _Chained painting routine on the parent context of the actual cached version of the widget_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
