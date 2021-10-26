Application wide Configuration store utility 


configuration files are automatically stored in **_user/.config/appname/app.config_** on close and every minutes if some items have changed. New items are automaticaly added on first use. Configuration class expose one templated Get and one Templated Set, so creating, storing and retrieving config items is simple as:
```csharp
 //storing
 Configuration.Global.Set ("Option1", 42);
 //loading
 int op1 = Configuration.Global.Get<int> ("Option1");
```
**.config** file are simple text files with per line, a key/value pair of the form `option=value`. Keys have to be unique in the application scope.
When running the application for the first time, some default options may be necessary. Their can be defined in a special embedded resource text file with the key '**appname.default.config**' 


**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Configuration`
#### Syntax

```csharp
public class Configuration
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Configuration (string path, Stream defaultConf=null)` | __
| [[/images/method.jpg]] | ` Configuration (Stream defaultConf=null)` | _Create readonly configuration_
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `AppConfigPath` | __ |
| [[/images/property.jpg]] | `Global` | __ |
| [[/images/property.jpg]] | `Names` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `T Get< T >(string key)` | _retrive the value of the configuration key given in parameter_ |
| [[/images/method.jpg]] | `T Get< T >(string key, T defaultValue)` | _retrive the value of the configuration key given in parameter_ |
| [[/images/method.jpg]] | `void Save()` | __ |
| [[/images/method.jpg]] | `void Set< T >(string key, T value)` | _store the value of the configuration key given in parameter_ |
| [[/images/method.jpg]] | `bool TryGet< T >(string key, out T result)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
