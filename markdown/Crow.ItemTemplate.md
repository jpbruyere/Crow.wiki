Derived from Instantiator with sub data fetching facilities for hierarchical data access. 


ItemTemplate stores the dynamic method for instantiating the control tree defined in a valid IML file.


**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`Instantiator`](Crow.IML.Instantiator)
  - `ItemTemplate`
#### Syntax

```csharp
public class ItemTemplate : Instantiator
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` ItemTemplate (Interface _iface, string path, Type declaringType, string _dataTest="TypeOf", string _dataType="default", string _fetchDataMethod=null)` | _Initializes a new instance of the `Crow.ItemTemplate` class by parsing the file passed as argument._
| [[/images/method.jpg]] | ` ItemTemplate (Interface _iface, Stream ImlFragment, string _dataTest, string _dataType, string _fetchDataMethod)` | _Initializes a new instance of the `Crow.ItemTemplate` class by parsing the IML fragment passed as arg._
| [[/images/method.jpg]] | ` ItemTemplate (Interface _iface, XmlReader reader, string _dataTest="TypeOf", string _dataType=null, string _fetchDataMethod=null)` | _Initializes a new instance of the `Crow.ItemTemplate` class using the opened XmlReader in args._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void CreateExpandDelegate(TemplatedGroup host)` | _Creates the expand delegate._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
