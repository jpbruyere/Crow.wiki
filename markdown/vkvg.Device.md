



**namespace**:  `vkvg`


#### Inheritance Hierarchy

- `IDisposable`
  - `Device`
#### Syntax

```csharp
public class Device
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Device (IntPtr instance, IntPtr phy, IntPtr dev, uint qFamIdx, SampleCount samples=SampleCount.Sample_1, uint qIndex=0)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Handle` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddReference()` | __ |
| [[/images/method.jpg]] | `void DestroySvg(IntPtr nsvgImage)` | __ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `void GetDpy(out int hdpy, out int vdpy)` | __ |
| [[/images/method.jpg]] | `IntPtr LoadSvg(string path)` | __ |
| [[/images/method.jpg]] | `IntPtr LoadSvgFragment(string fragment)` | __ |
| [[/images/method.jpg]] | `uint References()` | __ |
| [[/images/method.jpg]] | `void SetDpy(int hdpy, int vdpy)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
