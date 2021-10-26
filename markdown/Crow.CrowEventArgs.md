Base class for Crow interface events. 


By default, device (mouse, keyboard) events are bubbled through the logical tree unless the `Handled` field of the `CrowEventArgs` is set to `true`, or if an event handler is registered for the Event. For example if you have a templated button that received a mouse event in a `Label` widget inside its tempate, the event may be bubbled to the `Button` widget where a `MouseClick` event may be registered which will cause the bubbling to stop at that level. 


**namespace**:  `Crow`


#### Inheritance Hierarchy

- `CrowEventArgs`
  - [`KeyEventArgs`](Crow.KeyEventArgs)
  - [`KeyPressEventArgs`](Crow.KeyPressEventArgs)
  - [`MouseEventArgs`](Crow.MouseEventArgs)
#### Syntax

```csharp
public class CrowEventArgs
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
