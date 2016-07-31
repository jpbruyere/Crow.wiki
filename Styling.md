### Introduction.
Style define **property** and **event** list(s) for one or multiple **target class(es)**. Their are loaded at the **startup** of the application and **compiled** for a particular **style key** only after a **first instantiation** of that class.

Styles are defined in **embedded** resources **text files** ending with the **'.style'** extension.
All resources having **resource id** finishing with the **.style** extension are loaded.

Styling for a single **style key** may be split among multiple files, and the same member for that **key** may appear multiple times. Multiple **style keys** may also be defined in a single file.

The **Crow assembly** and the **entry assembly** (application **exe**) are searched for styles. Those defined in the **entry assembly** has the priority, and inside the same assembly, only the first occurrence of the pair **StyleKey/Property** is kept.

### Syntax
#####Definition
    StyleKey[, StyleKey...]{
        MemberName = expression;
        ...;
    }
#####Example
    CheckBox, RadioButton {
        Focusable = true;
        Height = Fit;
    }
####Style Key
Style key's are case sensitive.

Styling informations are concatenated for a particular class, and the style for a property appearing multiple times with different **style key's** targeting the same class will be chosen in the following order:

1. **Style** property.
2. full class name (including namespace).
3. Simple class name.

#####Examples
You may define a generic style targeting the **Label** class in all namespaces, and define another style for a Label class in a particular namespace. In the following example, the second one will have priority for the **Font** member, but both backgrounds will be **DimGray**:

    Label { Background = DimGray; Font = droid, 12; }
    Crow.Label { Font = droid bold, 14; } 

To make a new style for a bunch of labels sharing the same config, You may than add a **Style** attribute to your **XML** code, which will have priority on all other styling:
```xml
<Label Text="normal label"/>
<Label Style="BlueLabel" Text="this one will surely be blue"/>
```

**Style key** may also be omitted inside the style file, and it may than contain only properties:

    MemberName = expression;
    ...;

In this case, the **resource id** is used as the **Style Key**.

####Member Name
Valid members include public **properties** (having a **Set** accessor) and **Events**. Their are case sensitive.

####Expression
Expression could be any of the notations accepted in **XML**.
* value type
* binding :construction: 
* Event handler :construction:
* Inline delegates :construction:

Expression must end with a '**;**', and all opening curly brace should have its closing correspondant.

For a complete example you may have a look to the [default style](https://github.com/jpbruyere/Crow/blob/master/Default.style) of Crow.