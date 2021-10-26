



**namespace**:  `Crow`


#### Inheritance Hierarchy

- `DbgLogger`
#### Syntax

```csharp
public class DbgLogger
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
| [[/images/method.jpg]] | `void AddEvent(DbgEvtType evtType, params object[] data)` | _End event by reference to cancel unended events on failure_ |
| [[/images/method.jpg]] | `void AddEventWithMsg(DbgEvtType evtType, string message, params object[] data)` | __ |
| [[/images/method.jpg]] | `void EndEvent(DbgEvtType evtType, bool discardIfNoChildEvents=false)` | __ |
| [[/images/method.jpg]] | `void EndEvent(DbgEvtType evtType, LayoutingQueueItem lqi)` | __ |
| [[/images/method.jpg]] | `void Load(string logFile, List< DbgEvent > events, List< DbgWidgetRecord > widgets)` | __ |
| [[/images/method.jpg]] | `void Load(Stream stream, List< DbgEvent > events, List< DbgWidgetRecord > widgets)` | __ |
| [[/images/method.jpg]] | `void Reset()` | _Clear all recorded events from logger._ |
| [[/images/method.jpg]] | `void Save(Interface iface, string dbgLogFilePath="debug.log")` | _Save recorded events to disk_ |
| [[/images/method.jpg]] | `void Save(Interface iface, Stream stream, int startingWidgetsIndex=-1, bool saveEvents=true)` | __ |
| [[/images/method.jpg]] | `void SetMsg(DbgEvtType evtType, string message)` | __ |
| [[/images/method.jpg]] | `void StartEvent(DbgEvtType evtType, params object[] data)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
