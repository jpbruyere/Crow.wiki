# Introduction

The ability to bind graphic objects properties to some other value in the program is an important feature of modern toolkits. _For example, Microsoft Presentation Foundation use _Dependency properties_ and _ValueChanged_ events to allow this_.

In **CROW**, bindings are realized through code injection of dynamic methods for event handler of the **ValueChanged** event of object if implemented. If **IValueChanged** interface is not implemented, dynamic updates will not be possible, but the the initial value of the origin of the binding will be set as value for the destination object member.

# Binding definition

Binding definition is done through serialization facilities. For example, in **XML** bindings are defined using the accolades. _Note that when bindings are set up directly in code, it's not consider as a binding definition, but as the binding itself._

When setting up a new binding, we define two things:

* the **source**: which object is declaring the binding, important for binding path resolution
* the **target**: could be expressed as a binding path which will be resolved once the source is added to the logical tree of widgets

## Binding Path

**Binding resolution** is the binding path resolution, the finding of the target.

The source of the binding, which has to be a graphic object has two particularities:

* It define a **Data Source**, used as default target for binding resolution.
* It's (as a graphical object of CROW) part of the logical tree, defining one Parent, and possibly some children.

<p align="center">
  <img src ="https://github.com/jpbruyere/WikiFiles/blob/master/binding.png"  alt="binding picture"/>
</p>

The target could be expressed as a binding path expression, which has the same syntax as file directory parsing:

