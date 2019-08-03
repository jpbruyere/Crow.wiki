



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`GraphicObject`](Crow.GraphicObject)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`TemplatedControl`](Crow.TemplatedControl)
        - [`TemplatedContainer`](Crow.TemplatedContainer)
          - [`Window`](Crow.Window)
            - `MessageBox`
#### Syntax

```csharp
public class MessageBox : Window
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` MessageBox (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `CancelMessage` | __ |
| [[/images/property.jpg]] | `Message` | __ |
| [[/images/property.jpg]] | `MsgIcon` | __ |
| [[/images/property.jpg]] | `MsgType` | __ |
| [[/images/property.jpg]] | `NoMessage` | __ |
| [[/images/property.jpg]] | `OkMessage` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `MessageBox Show(Interface iface, Type msgBoxType, string message, string okMsg="", string cancelMsg="")` | __ |
| [[/images/method.jpg]] | `MessageBox ShowModal(Interface iface, Type msgBoxType, string message)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `Cancel` | __ |
| [[/images/event.jpg]] | `No` | __ |
| [[/images/event.jpg]] | `Yes` | __ |
