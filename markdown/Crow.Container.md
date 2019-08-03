simple container accepting one child 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`Widget`](Crow.Widget)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - `Container`
        - [`Border`](Crow.Border)
        - [`Scroller`](Crow.Scroller)
#### Syntax

```csharp
public class Container : PrivateContainer
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Container (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Child` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void SetChild(Widget _child)` | _override this to handle specific steps in child addition in derived class, and don't forget to call the base.SetChild_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
