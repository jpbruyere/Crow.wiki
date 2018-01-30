### Introduction.
Styles are an easy way to set default values for your controls. Changing the look of you application is easy as embedding another style file.

Style files accept **property** and **event** list(s) for one or multiple **target class(es)**. Their are loaded at the **startup** of the application and **compiled** for a particular **style key** only after a **first instantiation** of that class.

Styles are defined in **embedded** resources **text files** ending with the **`.style`** extension.
All resources having **resource id** finishing with the **`.style`** extension are loaded.

Styling statements may target a **class** or all the controls having their [Style](Style) property equal to a **style name**. The target is called the **style key**.

Styling for a single **style key** may be split among multiple `.style` files, and the same member for that **key** may appear multiple times. Multiple **style keys** may also be defined in a single file.

The **Crow assembly** and the **entry assembly** (application **exe**) are searched for styles. Those defined in the **entry assembly** has the priority, and inside the same assembly, only the first occurrence of the pair **StyleKey/Property** is kept.

### Syntax
##### Definition
    StyleKey[, StyleKey...]{
        MemberName = expression;
        ...;
    }

StyleKey may be any valid string not including ',' and '{'  and white chars.
Multiple StyleKeys are separated with a comma.

Member names are any valid c# property name.
Expression could be any of the notations accepted in **XML**.

* value type
* binding 
* Event handler
* Inline delegates

Expression must end with a '**;**', and all opening curly brace should have its closing correspondant.

Expression are not enclosed quotes or double quotes, their are delimited by the equal sign and the semicolon.
##### Example
    CheckBox, RadioButton {
        Focusable = true;
        Height = Fit;
    }
#### Style Key
Style key's are case sensitive.

Styling informations are concatenated for a particular class, and the style for a property appearing multiple times with different **style key's** targeting the same class will be chosen in the following order:

1. **Style** property.
2. fully qualified class name (including namespace).
3. Simple class name.

##### Examples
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

#### Members
Valid members include public **properties** (having a **Set** accessor) and **Events**. Their are case sensitive.
>**Remark:**
>Some properties (like **Fit**) store value in other properties (Fit => set **Width** and **Height** to **Measure.Fit**). It's a good idea to avoid using those kind of properties in style files, because their would override other styling properties even if their are redefined with a more specific style key:
>Imagine the default Label has the **Fit** property set to true in its default style, and you want a more specific style with fixed width to 150 for example, the **Fit** property style will reapply **Measure.Fit** value to Width and Height after having been set to 150 by the Width property style.

>So, to set the default sizing policy in a style, consider using `Width=Fit;Height=Fit` instead of `Fit=true`.

#### Expressions


##### Examples


For a complete example you may have a look to the [default style](https://github.com/jpbruyere/Crow/blob/master/Default.style) of Crow.