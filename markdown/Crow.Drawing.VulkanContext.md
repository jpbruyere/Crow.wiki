Base class to build vulkan application. Provide default swapchain with its command pool and buffers per image and the main present queue 




**namespace**:  `Crow.Drawing`


#### Inheritance Hierarchy

- `VulkanContext`
#### Syntax

```csharp
public class VulkanContext : VulkanContextBase
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` VulkanContext (Interface iface, IntPtr hWin, uint _width, uint _height, bool vsync=false)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `WindowHandle` | _readonly GLFW window handle_ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void CreateSurface(int width, int height, ref Surface surf)` | __ |
| [[/images/method.jpg]] | `bool render()` | _Main render method called each frame. get next swapchain image, process resize if needed, submit and present to the presentQueue. Wait QueueIdle after presenting._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
