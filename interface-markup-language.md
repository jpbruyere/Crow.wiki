`IML` is a declarative language based on [XML](https://en.wikipedia.org/wiki/XML) for defining user interfaces.

```xml
<HorizontalStack DataSource="{CurrentSolution}">
	<TreeView Name="treeview" Width="20%" Height="100%" IsRoot="true"
		Data="{Projects}" SelectedItemChanged="onSelectedItemChanged"
		ItemTemplate="#CrowIDE.ui.ProjectTree.template"/>
	<Splitter/>
	<EditPane Data="{OpenedItems}" DataTest="Extension"
		SelectedItem="{²SelectedItem}"	SelectedItemElement="{²SelectedItemElement}"
		ItemTemplate="#CrowIDE.ui.EditPaneItems.template"/>
	<Splitter/>
	<MembersView Width="30%" Background="DimGray"
		DataTest="Type"  Instance="{SelectedItemElement}"
		ItemTemplate="#CrowIDE.ui.MembersItem.template"/>
</HorizontalStack>
```

> _`IML` files are compiled into a single dynamic method on their first load, further instantiations are done through [Instantiators](Crow.IML.Instantiator) that holds all the logic for parsing and compilation, this mechanic is transparent for normal uses. This allows interface visuals to be modified by end user without changing the internals._

# XML Elements

XML elements may be any class derived from [Widget](Crow.Widget) plus several special tags:

- [Template](Templates)
- [ItemTemplate](Crow.ItemTemplate)

Depending on the base class derived, an element may accept or not single or multiple children following those rules:

- [Widget](Crow.Widget): no child.
- [Container](Crow.Container): single child.
- [Group](Crow.Group): multiple children.
- [TemplatedControl](Crow.TemplatedControl): only one Template element.
- [TemplatedContainer](Crow.TemplatedContainer): maximum 2 children, one graphic object and one Template tag.
- [TemplatedGroup](Crow.TemplatedGroup): multiple children, a single template tag, and multiple ItemTemplate tags

# XML Attributes

Attributes may be any of the **public properties or events** of the subclass of `Widget` used as element.

Attribute values are converted automatically in the decalring type of the property. Overriding the `ToString` method and providing a `public static **Parse** ` method accepting 1 `string` as argument will control the process for special class or struct used as attribute and requesting a special syntax.

```csharp
//implementation of string conversions in the Size class
public override string ToString()
{
	return string.Format("{0},{1}", Width, Height);
}
public static Size Parse(string s)
{
	string[] d = s.Split(new char[] { ',' });
	return d.Length == 1 ? new Size(int.Parse(d[0])) : new Size(
		int.Parse(d[0]),
		int.Parse(d[1]));
}
```
This will allow to read and write [Size](Crow.Size) attributes in IML with an integer pair separated with a comma.

```xml
<Widget MinimumSize="50,50"/>
```


Enum` value may be specified with their single name.

```xml
<Widget HorizontalAlignment="Left"/>
```

Properties accepting a file path, may also accept the hashtag(**#**) prefix for targeting embedded resources inside loaded assemblies.

```xml
<Image Path="#resource.id.png"/>
```
Events attribute accept handler method name (private or public) having corresponding signature.

```xml
<Widget MouseClick="onMouseClick1"/>
```

All attribute values may accept [binding expressions](The-binding-system) enclosed in curly brackets.

```xml
<Label Text="{DSProperty}" DataSource="{CurrentDS}"/>
```

### Further readings:
- [The binding system](The-binding-system)
- [Templates](Templates)
- [Tutorials](Tutorials)
