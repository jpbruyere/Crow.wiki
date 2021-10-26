



**namespace**:  `Crow.DebugLogger`


#### Inheritance Hierarchy

- `DbgEvent`
  - [`DbgWidgetEvent`](Crow.DebugLogger.DbgWidgetEvent)
#### Syntax

```csharp
public class DbgEvent : DbgEventSource
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` DbgEvent ()` | __
| [[/images/method.jpg]] | ` DbgEvent (long timeStamp, DbgEvtType evt, string message=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `BeginMS` | __ |
| [[/images/property.jpg]] | `Category` | __ |
| [[/images/property.jpg]] | `Color` | __ |
| [[/images/property.jpg]] | `Duration` | __ |
| [[/images/property.jpg]] | `DurationMS` | __ |
| [[/images/property.jpg]] | `EndMS` | __ |
| [[/images/property.jpg]] | `HasChildEvents` | __ |
| [[/images/property.jpg]] | `HasMessage` | __ |
| [[/images/property.jpg]] | `IsLayoutEvent` | __ |
| [[/images/property.jpg]] | `IsWidgetEvent` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddEvent(DbgEvent evt)` | __ |
| [[/images/method.jpg]] | `DbgEvent Parse(string str)` | __ |
| [[/images/method.jpg]] | `string Print()` | __ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
