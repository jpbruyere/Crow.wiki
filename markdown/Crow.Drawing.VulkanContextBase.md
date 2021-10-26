Base class for offscreen vulkan context without swapchain 




**namespace**:  `Crow.Drawing`


#### Inheritance Hierarchy

- `VulkanContextBase`
  - [`OffscreenVulkanContext`](Crow.Drawing.OffscreenVulkanContext)
  - [`VulkanContext`](Crow.Drawing.VulkanContext)
#### Syntax

```csharp
public class VulkanContextBase
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` VulkanContextBase (Interface iface)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `height` | __ |
| [[/images/property.jpg]] | `VkvgDevice` | __ |
| [[/images/property.jpg]] | `width` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void CreateSurface(int width, int height, ref Surface surf)` | __ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `bool render()` | __ |
| [[/images/method.jpg]] | `void WaitIdle()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
