### Introduction.
Style define **property** and **event** list(s) for one or multiple **target class(es)**. Their are loaded at the **startup** of the application and **compiled** for a particular **style key** only after a **first instantiation** of that class.

Styles are defined in **embedded** resources **text files** ending with the **'.style'** extension.
All resources having **resource id** finishing with the **.style** extension are loaded.

Styling for a single **class** may be split among multiple files, and the same member for a class may appear multiple times. Multiple target **classes** may also be defined in a single style resource.

The **Crow assembly** and the **entry assembly** (application **exe**) are searched for styles. Those defined in the **entry assembly** has the priority, and inside the same assembly, only the first occurrence of the pair **Class/Property** is kept.

### Syntax
#####Definition
    ClassName[, ClassName...]{
        PropertyName = expression;
        ...;
    }
#####Example
    CheckBox, RadioButton {
        Focusable = true;
        Height = Fit;
    }
####Target class(es) Id
Class Id's are first resolved with the **Style** attribute. If empty, the **full name** (including namespace) of the class will be used as styling key. If none of those are defined, the simple **name** of the class is used. Style target are **case sensitive**.

For example you may define a generic style targeting the **Label** class in all namespaces, and define other styles for a Label class in a particular namespace. In the following example, the second one will have priority:

    Label { Font = droid, 12; }
    Crow.Label { Font = droid bold, 14; } 

To make a new style for a bunch of labels sharing the same config, You may than add a **Style** attribute to your **XML** code:
```xml
<Label Text="normal label"/>
<Label Style="BlueLabel" Text="this one will surely be blue"/>
```

Class name(s) may also be omitted inside the style file, and it may than contain only properties:

    PropertyName = expression;
    ...;

In this case, the **resource id** is used to target a single class. It has to match the class's **full name**. For example, if you want to target the **Label** class of Crow, you may add a resource with:
* Resource Id = Crow.Label.style

For a complete example you may have a look to the [default style](https://github.com/jpbruyere/Crow/blob/master/Default.style) of Crow.