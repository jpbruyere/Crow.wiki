



**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`IValueChange`](Crow.IValueChange)
  - `PerformanceMeasure`
#### Syntax

```csharp
public class PerformanceMeasure : IValueChange
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` PerformanceMeasure (string name="unamed", long _cancelLimit=0)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void NotifyChanges()` | __ |
| [[/images/method.jpg]] | `void NotifyValueChanged(string MemberName, object _value)` | __ |
| [[/images/method.jpg]] | `void StartCycle()` | __ |
| [[/images/method.jpg]] | `void StopCycle()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `ValueChanged` | __ |
