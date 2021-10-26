



**namespace**:  `Crow`


#### Inheritance Hierarchy

- `ObservableList`
#### Syntax

```csharp
public class ObservableList : IObservableList, IValueChange
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` ObservableList ()` | __
| [[/images/method.jpg]] | ` ObservableList (IEnumerable< T > collection)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Count` | __ |
| [[/images/property.jpg]] | `IsReadOnly` | __ |
| [[/images/property.jpg]] | `IsSynchronized` | __ |
| [[/images/property.jpg]] | `SelectedIndex` | __ |
| [[/images/property.jpg]] | `SelectedItem` | __ |
| [[/images/property.jpg]] | `SyncRoot` | __ |
| [[/images/property.jpg]] | `this[int index]` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Add(T elem)` | __ |
| [[/images/method.jpg]] | `void Clear()` | __ |
| [[/images/method.jpg]] | `bool Contains(T item)` | __ |
| [[/images/method.jpg]] | `void CopyTo(T[] array, int arrayIndex)` | __ |
| [[/images/method.jpg]] | `void CopyTo(Array array, int index)` | __ |
| [[/images/method.jpg]] | `> GetEnumerator()` | __ |
| [[/images/method.jpg]] | `int IndexOf(T item)` | __ |
| [[/images/method.jpg]] | `void Insert(int index, T elem)` | __ |
| [[/images/method.jpg]] | `void Insert()` | __ |
| [[/images/method.jpg]] | `void NotifyValueChanged(string MemberName, object _value)` | __ |
| [[/images/method.jpg]] | `> Parse(string str)` | __ |
| [[/images/method.jpg]] | `void RaiseEdit()` | __ |
| [[/images/method.jpg]] | `void RaiseEditAt(int index)` | __ |
| [[/images/method.jpg]] | `bool Remove(T elem)` | __ |
| [[/images/method.jpg]] | `void Remove()` | __ |
| [[/images/method.jpg]] | `void RemoveAt(int index)` | __ |
| [[/images/method.jpg]] | `void Replace(T oldValue, T newValue)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `ListAdd` | __ |
| [[/images/event.jpg]] | `ListClear` | __ |
| [[/images/event.jpg]] | `ListEdit` | __ |
| [[/images/event.jpg]] | `ListRemove` | __ |
| [[/images/event.jpg]] | `ValueChanged` | __ |
