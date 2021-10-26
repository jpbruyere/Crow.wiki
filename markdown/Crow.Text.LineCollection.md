



**namespace**:  `Crow.Text`


#### Inheritance Hierarchy

- `LineCollection`
#### Syntax

```csharp
public class LineCollection
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` LineCollection (int capacity)` | __
| [[/images/method.jpg]] | ` LineCollection (TextLine[] _lines, int capacity=-1)` | __
| [[/images/method.jpg]] | ` LineCollection (string _text, int capacity=4)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Count` | __ |
| [[/images/property.jpg]] | `IsEmpty` | __ |
| [[/images/property.jpg]] | `IsReadOnly` | __ |
| [[/images/property.jpg]] | `this[int index]` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Add(TextLine item)` | __ |
| [[/images/method.jpg]] | `void Clear()` | __ |
| [[/images/method.jpg]] | `bool Contains(TextLine item)` | __ |
| [[/images/method.jpg]] | `void CopyTo(TextLine[] array, int arrayIndex)` | __ |
| [[/images/method.jpg]] | `int GetAbsolutePosition(CharLocation loc)` | __ |
| [[/images/method.jpg]] | `> GetEnumerator()` | __ |
| [[/images/method.jpg]] | `CharLocation GetLocation(int absolutePosition)` | __ |
| [[/images/method.jpg]] | `int IndexOf(TextLine item)` | __ |
| [[/images/method.jpg]] | `void Insert(int index, TextLine item)` | __ |
| [[/images/method.jpg]] | `bool Remove(TextLine item)` | __ |
| [[/images/method.jpg]] | `void RemoveAt(int index)` | __ |
| [[/images/method.jpg]] | `void RemoveAt(int index, int count)` | __ |
| [[/images/method.jpg]] | `void Update(ReadOnlySpan< char > _text)` | __ |
| [[/images/method.jpg]] | `void Update(TextChange change)` | __ |
| [[/images/method.jpg]] | `void UpdateLineLengthInPixel(int index, int lengthInPixel)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
