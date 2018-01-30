A Template splits the internals of a control and its graphical representation. Control's internals are program in **c#** and its templates in [**IML**](interface-markup-language), the declarative interface language of **CROW**.

[TemplatedControl](Crow.TemplatedControl) class is the base for all templated controls and is derived from [PrivateContainer](Crow.PrivateContaner). The single child of the private container is the root of the template's graphic tree. It is not accessible for binding nore name searching from outside of it, but binding from inside is allowed.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/jpbruyere/Crow/svg/template-tree.svg">
    <img Width="360" src="https://raw.githubusercontent.com/wiki/jpbruyere/Crow/svg/template-tree.svg?sanitize=true">
  </a>
</p>

TemplatedControl may be used for controls without children. For your control to accept a single child, derive [TemplatedContainer](Crow.TemplatedContainer) and for handling multiple children, use the [TemplatedGroup](Crow.TemplatedGroup) as base class.

Templates could be set through the **Template** property of **TemplatedControl** (_which accept the path of the template either as a regular file on disk or as an embedded ressource_) or inlined inside a `<Template>` tag. This last one has priority.

Naming of user templates (not the default one, see below) is left to the discretion of the programmer.
##### Examples:
> ```xml
>//setting template through the use of the Template attribute
><Button Template="/data/buttonTemp.xml"/>
> ```

>```xml
>//inline template definition
><Button>
>    <Template>
>        <Border Name="Content" Background="{./Background}"
>            MouseEnter="{Foreground=Red}" MouseLeave="{Foreground=Transparent}">
>            <Label Font="{./Font}" Text="{./Caption}"/>
>        </Border>
>    </Template>
></Button>
>```

### Default Template

Each templated control **should** provide a **default template**, if not, it **must** implement the inlined `<Template>` tag, or set a template explicitly for each occurence of the templated widget with the **Template**  path attribute of the TemplatedControl.

**Default template** could be provided either as a **regular xml file** or as an **embedded ressource**. The **naming rule** for the file or the ressource ID **must** be the **fully qualified class name** (case sensitive)of the templated control with the **".template"** extention (lowercase).

##### Exemple: _resource ID of default template for the `Crow.Button` class embedded as a resource._
> **`Crow.Button.template`**

Default templates are search **recursively** once at the startup of the application in the following locations and only the first occurence will be kept:

1. application executable directory
2. crow configuration directory (userdir/.config/crow/defaultTemplates)
3. embedded ressources in entry assembly
4. embedded ressources in crow assembly

### Binding template's properties
Binding to TemplatedControl top level properties from inside the template is simplified with the special syntax **`{./property}`**, (_see below how the foreground of the border inside the groupbox template receives its value from the template root._)

### TemplatedContainer
Templated containers  **must** provide a container widget named **_'Content'_** inside their template tree to handle child addition. 
```xml
//exemple of a GroupBox template
<Border  CornerRadius="5" BorderWidth="1" Margin="10" Foreground="{./Foreground}">
    <Container Name="Content" Margin="0" MinimumSize="70,10"/>
</Border>
```
### TemplatedGroup
Templated groups **must** provide in their template's tree a widget derived from the [Group](Group) class named **`ItemsContainer`**, it is mandatory.

In addition to their normal templates, they introduce **_'Items Templates'_** which can be choosen at runtime among several ones depending on the type of data it is used for or on a member value  of the data item.

Item templates may be set through the **ItemTemplate**  property of the TemplatedGroup or defined inlined enclosed in `<ItemTemplate>` tags.

The `ItemTemplate` tag accept 3 facultative attributes:

- **`Path`**: pointing to an IML file containing a **single item template** without enclosing `<ItemTemplate>` tag. If `Path` attribute is set, the `<ItemTemplate>`tag **must** be a [**self-closing tag**](https://www.w3schools.com/xml/xml_elements.asp). 
- **`DataType`**: Usage is affected by the value of the **`DataTest`** property of the TemplatedGroup.
  - DataTest="TypeOf": Fully qualified type name that trigger the selection of this item template to display the data element.
  - DataTest=a property name of input data: value for that property that will trigger the selection of this template.
- **`Data`**: Used only for hierarchical datas, name of the method to call for fetching children of that node when `expand` is triggered. If **Data** is defined, item template **must** contains an element derived from the [Group](Crow.Group) class named **ItemsContainer**.

If **`DataType`** is not specified for an Item template, this one will be used as default. If no item template is defined at all, crow include a default one (`#Crow.DefaultItem.template`).

ItemTemplate files may be composed of a single item template with or without enclosing `<ItemTemplate>` tag, or may include multiple templates each imperatively enclosed in that tag.

### Further readings

Check the [tutorials](Tutorials) for examples of creating new templated controls.

##### Examples:
```xml
//default ItemTemplate
<Container Fit="true" Margin="0" Focusable="true" HorizontalAlignment="Left"
 MouseEnter="{Background=SteelBlue}" MouseLeave="{Background=Transparent}">
    <Label Text="{}"/>
</Container>
```

```xml
//example using ItemTemplate attribute
<ListBox Data="{TestList}"
         ItemTemplate="#Tests.Interfaces.colorItem.crow"
         Template="#Crow.Templates.ScrollingListBox.goml"/>
```

```xml
//example of inlined item templates, the one without DataType attribute will
//be used as default if data is not of the Color nor Gradient type.
<ListBox Data="{TestList}">
    <Template>
        <VerticalStack Name="ItemsContainer"/>
    </Template>
    <ItemTemplate>
        <Label Text="{}" Foreground="Gray"/>
    </ItemTemplate>
    <ItemTemplate DataType="Crow.Color">
        <Label Text="{}" Foreground="Red"/>
    </ItemTemplate>
    <ItemTemplate DataType="Crow.Gradient">
        <Label Text="{}" Foreground="Blue"/>
    </ItemTemplate>
</ListBox>
```

```xml
//example of inlined item templates with the path attribute
//if data is not of the Color nor Gradient type.
<ListBox Data="{TestList}">
    <Template>
        <VerticalStack Name="ItemsContainer"/>
    </Template>
    <ItemTemplate Path="#Tests.ColorItem.template" DataType="Crow.Color"/>
    <ItemTemplate Path="#Tests.GradientItem.template" DataType="Crow.Gradient"/>
</ListBox>

//example of what could contains the file #Tests.ColorItem.template
//no enclosing ItemTemplate is allowed in this case
<Label Text="{}" Foreground="Red"/>
```

```xml
//example of item templates grouped in a single IML file referenced with
//the ItemTemplate property of the TemplatedGroup
<ItemTemplate>
	<Label Text="{}" Foreground="Gray"/>
</ItemTemplate>
<ItemTemplate DataType="Crow.Color">
	<Label Text="{}" Foreground="Red"/>
</ItemTemplate>
<ItemTemplate DataType="Crow.Gradient">
	<Label Text="{}" Foreground="Blue"/>
</ItemTemplate>
```
