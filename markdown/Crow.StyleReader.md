Parser for style files. Only the first occurence of a key/value pair is kept. Theme styles will override any style, then the startup application styles have priority. 


<remark> The order of style loading during application startup is as follow:
* Optional theme styles
* Style from entry assembly, the executable
* crowAssemblies list are loaded in order.
* default style from the crow assembly. </remark> 



**namespace**:  `Crow`


#### Inheritance Hierarchy

- `StyleReader`
#### Syntax

```csharp
public class StyleReader
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` StyleReader (Stream stream)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Parse(Dictionary< string, string > StylingConstants, Dictionary< string, Style > Styling, string resId)` | _Parse the full style stream and load the result in 'Styling' and 'StylingConstant' fields of the interface passed as argument._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
