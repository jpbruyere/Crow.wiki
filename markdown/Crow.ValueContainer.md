Container for net primitive value type implementing IValueChange 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `ValueContainer`
#### Syntax

```csharp
public class ValueContainer : IValueChange
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` ValueContainer (T _val)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Value` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `bool Equals(T other)` | __ |
| [[/images/method.jpg]] | `bool Equals(object obj)` | __ |
| [[/images/method.jpg]] | `int GetHashCode()` | __ |
| [[/images/method.jpg]] | `implicit operator T(ValueContainer< T > v)` | __ |
| [[/images/method.jpg]] | `implicit operator ValueContainer< T >(T v)` | __ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `ValueChanged` | __ |
