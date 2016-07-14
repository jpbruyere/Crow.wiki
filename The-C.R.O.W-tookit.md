# Global architecture

The main idea behind **CROW** is to have a simple toolkit entirely programmed in **C#**. The drawing commands are done with **Cairo** through **Mono.Cairo** net wrapper.

Usually, widget toolkits are programmed in c and NET wrapper has to handle complex structure interop duplicating basic widget structure definition.

<p align="center">
  <img src ="https://github.com/jpbruyere/WikiFiles/blob/master/arch.png"  alt="binding picture"/>
</p>

With **Crow**, the widgets are entirely programmed in **C#**, using all the facilities essential for easy interface programming:

* Full **OO** programming, ideal for toolkit elements.
* Easy serialization, easy XML facilities implementation.
* High level base programming objects (list, dictionaries, etc)
* Full introspection, code injection.
* NET bytecode portability
* High level programming tools

Those facilities makes CROW very simple and clean, without all usual C interop standings of other toolkits. Using _cairo_ (or other graphic lib) for drawing command makes the critical part optimized as much as the 2d graphic lib is.
