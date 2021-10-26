



**namespace**:  `Crow.Drawing`


#### Inheritance Hierarchy

- `Device`
  - [`DRMDevice`](Crow.Drawing.DRMDevice)
  - [`EGLDevice`](Crow.Drawing.EGLDevice)
  - [`GLXDevice`](Crow.Drawing.GLXDevice)
  - [`WGLDevice`](Crow.Drawing.WGLDevice)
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
| [[/images/property.jpg]] | `Status` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `Status Acquire()` | __ |
| [[/images/method.jpg]] | `void AddReference()` | __ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `void GetDpy(out int hdpy, out int vdpy)` | __ |
| [[/images/method.jpg]] | `uint References()` | __ |
| [[/images/method.jpg]] | `void Release()` | __ |
| [[/images/method.jpg]] | `void SetDpy(int hdpy, int vdpy)` | __ |
| [[/images/method.jpg]] | `void SetThreadAware(bool value)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
