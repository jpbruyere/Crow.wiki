



**namespace**:  `vkvg`


#### Inheritance Hierarchy

- `IDisposable`
  - `Pattern`
#### Syntax

```csharp
public class Pattern
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Pattern ()` | __
| [[/images/method.jpg]] | ` Pattern (float r, float g, float b)` | __
| [[/images/method.jpg]] | ` Pattern (float r, float g, float b, float a)` | __
| [[/images/method.jpg]] | ` Pattern (Surface surf)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Extend` | __ |
| [[/images/property.jpg]] | `Filter` | __ |
| [[/images/property.jpg]] | `Handle` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddColorStop(float offset, float r, float g, float b, float a=1f)` | __ |
| [[/images/method.jpg]] | `void AddColorStop(float offset, Crow.Color c)` | __ |
| [[/images/method.jpg]] | `void AddReference()` | __ |
| [[/images/method.jpg]] | `Pattern CreateLinearGradient(float x0, float y0, float x1, float y1)` | __ |
| [[/images/method.jpg]] | `Pattern CreateRadialGradient(float cx0, float cy0, float radius0, float cx1, float cy1, float radius1)` | __ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `uint References()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
