



**namespace**:  `Crow.IML2`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - [`Widget`](Crow.Widget)
    - [`PrivateContainer`](Crow.PrivateContainer)
      - [`TemplatedControl`](Crow.TemplatedControl)
        - [`TemplatedContainer`](Crow.TemplatedContainer)
          - `XmlTextReader`
            - `Reader`
#### Syntax

```csharp
public class Reader
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Reader (string path)` | __
| [[/images/method.jpg]] | ` Reader (Stream stream)` | __
| [[/images/method.jpg]] | ` Reader (Context ctx, string xmlFragment)` | _Used to parse xmlFrament with same code generator linked If ilGen=null, a new Code Generator will be created._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `InstanciatorInvoker GetLoader()` | _Finalize instatiator MSIL and return LoaderInvoker delegate_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
