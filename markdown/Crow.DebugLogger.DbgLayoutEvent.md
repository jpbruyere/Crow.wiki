



**namespace**:  `Crow.DebugLogger`


#### Inheritance Hierarchy

- `DbgLayoutEvent`
#### Syntax

```csharp
public class DbgLayoutEvent : DbgWidgetEvent
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` DbgLayoutEvent ()` | __
| [[/images/method.jpg]] | ` DbgLayoutEvent (long timeStamp, DbgEvtType evt, int widgetInstanceIndex, LayoutingType layouting, LayoutingQueueItem.Result result, Rectangle oldSlot, Rectangle newSlot)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Color` | __ |
| [[/images/property.jpg]] | `IsLayoutEvent` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `string Print()` | __ |
| [[/images/method.jpg]] | `void SetLQI(LayoutingType layouting, LayoutingQueueItem.Result result, Rectangle oldSlot, Rectangle newSlot)` | __ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
