# Global architecture

**CROW** is entirely programmed in **C#**. The drawing commands are done with **Cairo**
through **Mono.Cairo** net wrapper. For now, the resulting interface is available in a byte
array, but I'm working on a vulkan replacement lib for cairo (which could be used maybe as
a starting point for  the cairo's vulkan backend) to leave all the drawing artifacts on the gpu side.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jpbruyere/Crow/images/arch.png">
    <img src="https://raw.githubusercontent.com/wiki/jpbruyere/Crow/images/arch.png">
  </a>
</p>

The [Interface class](Interface) is the main controler, it's thread safe, so it can
run in a dedicated thread. It provides the entry points for loading, mouse and keyboard
events, resizing, etc. The OpenTK Renderer provide an additionnal layer (InterfaceControler)
which allow to create multiple interfaces in a 3d scene with dedicated mvp matricies.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jpbruyere/Crow/images/otkrenderer.png">
    <img src="https://raw.githubusercontent.com/wiki/jpbruyere/Crow/images/otkrenderer.png">
  </a>
</p>

The main update loop has 3 steps
1. **layouting**

   the layouting queue is processed, it contains lqi's (for layouting queue items)
   which are individual layouting requests for all the dimensions and positions of
   a widget. Failed lqi's are requeued until a
   certain threshold. There is a two steps discard, the first one requeued the item
   for the next update, and after several tries, it is completely discarded and will,
   never be rendered at all. Drawing will be queued only if layouting succeeds.
2. **clipping**

   the drawing queue is processed, and for each widget dequeued, last rendering rectangle
   (slot) and new slot are registered at each ascendant levels. CROW implement a complete
   compositing engine which
   allows transparency at each levels of the graphic tree but this increases the complexity
   of the drawing routine and mandates a fine grained clipping system at each levels to
   minimize redrawn zone.
3. **drawing**

   drawing is processed from root to leafs testing each widget against the
   clipping zones registered at the parent's level and intersecting widgets are
   repainted. Content of widgets could be cached in a backend's surface to prevent
   redrawing all the children.