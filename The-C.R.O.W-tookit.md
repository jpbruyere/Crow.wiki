# Global architecture

**CROW** is entirely programmed in **C#**. The drawing commands are done with **Cairo** through **Mono.Cairo** net wrapper. For now, the resulting interface is available in a byte array, but I'm working on a vulkan replacement lib for cairo (which could be used maybe to start the cairo's vulkan backend) to leave all the drawing artifacts on the gpu side.

[[/images/arch.png|crow arch picture]]

The Interface class is the main controler, it's thread safe, so it can run in a dedicated thread. It provides the entry points for loading, mouse and keyboard events, resizing, etc.
The OpenTK Renderer provide an additionnal layer (InterfaceControler) which allow to create multiple interfaces in a 3d scene with dedicated mvp matricies.

[[/images/otkrenderer.png|crow arch picture]] [[/images/chess.jpg|chess interface example]]