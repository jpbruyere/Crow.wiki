In **crow** everything is template. Due to the high performance of the binding system that compile expression in `MSIL`, it is transprent for normal users, and all the interface may be completely visually reworked without touching code.

When working with template, you have to divide your your analysis in two steps:

- What functionality my control should offer.
- What visual appearance should it have.

The second being very flexible, due to the `onload` compilation of `IML`, if you decide not to embed your template into your assembly, the final user would have the possibility to completely rework the ui to better fits his needs, without modifying it's internal.

### Let's start with a simple example

We will create a simple numeric control, with:
- a current value
- a minimum
- a maximum

Typically those kind of control could be represented on screen in a lot of manner, so it's perfect four our example.
To create the control, just derive your class from [TemplatedControl](Crow.TemplatedControl) class instead of Widget, and add the required properties for our example:
Note that because the actual drawing will be performed by the controls inside the template, there's no need here to query for a redraw with a call `RegisterForRedraw ()`. Controls inside the template will be notified of changed thanks to the `IValueChange` interface.
(Note that I add some bound checks too)
```csharp
public class MyNumericControl : TemplatedControl {
  protected double actualValue, minValue, maxValue;
  public double Minimum {
    get => minValue;
    set {
      minValue = value;
      if (Value < minValue)
        Value = minValue;
      NotifyValueChangedAuto (minValue);
    }
  }
  public double Maximum {
    get => maxValue;
    set {
      maxValue = value;
      NotifyValueChangedAuto (maxValue);

      if (Value > maxValue)
        Value = maxValue;
    }
  }
  public virtual double Value	{
    get => actualValue;
    set	{
      if (value < minValue)
        actualValue = minValue;
      else if (value > maxValue)
        actualValue = maxValue;
      else
        actualValue = value;
      NotifyValueChangedAuto (actualValue);
    }
  }

```
Once your control is ready, it's time to test it in `IML`:
```xml
<MyNumericControl/>
```
But wait, **crow** is searching for the default template wich should be embedded with the full name of the class ending with the `template`extension. (`#MyNumericControl.MyNumericControl.template`). But no problem, you may still define an inline template in `IML` without actually creating the default one:
```xml
<MyNumericControl>
  <Template>
    <Label/>
  </Template>
</MyNumericControl>
```
(Note that the template tag must have at least one widget, or crow will still search for the default one)

In the [first binding tutorial](first-binding), we learn about linking to the `DataSource`. Here we have to link to another control in the graphic tree. Templates binding has a special syntax to allow binding from inside at any level with the same syntax: "`./templateMember`", and don't forget the `{}` as for all binding expressions.
```xml
<MyNumericControl Minimum="0" Maximum="100" Value="50">
  <Template>
    <Label Text="{./Value}"/>
  </Template>
</MyNumericControl>
```
Now, it would be nice to have our three properties on screen, there are several controls in crow to arrange multiple widgets, all derived from the [Group](Crow.Group) class.
Let's try with an [HorizontalStack](Crow.HorizontalStack)
```xml
<MyNumericControl Minimum="0" Maximum="100" Value="50">
  <Template>
    <HorizontalStack Spacing="20">
      <Label Text="{./Minimum}"/>
      <Label Text="{./Value}"/>
      <Label Text="{./Maximum}"/>
    </HorizontalStack>
  </Template>
</MyNumericControl>
```
Great, but what if you want to edit those values. With the `NotifyValueChangedAuto` called, notifications will go from one control to the other indefinitely, except if we check first that we receive a different value. That's why in **crow**, nearly all properties that need 2 way binding will have an equality test first, and it's a good practice to always do it:
```csharp
public virtual double Value	{
    get => actualValue;
    set	{
        if (value == actualValue)
            return;
        if (value < minValue)
            actualValue = minValue;
        else if (value > maxValue)
            actualValue = maxValue;
        else
            actualValue = value;
        NotifyValueChangedAuto (actualValue);
    }
}
```
Make the same test for all 3 properties (min, max and value). And now you are ready to edit with 2 way binding. The syntax to achieve this is as simple as the template binding, just add "`²`" in front of your binding expression to make it works in both ways, also labels are not editables, so let use [TextBox](Crow.TextBox):
```csharp
<MyNumericControl Minimum="0" Maximum="100" Value="50">
  <Template>
    <HorizontalStack Spacing="20">
      <TextBox Text="{²./Minimum}" Width="30%"/>
      <TextBox Text="{²./Value}" Width="30%"/>
      <TextBox Text="{²./Maximum}" Width="30%"/>
    </HorizontalStack>
  </Template>
</MyNumericControl>
```
To make things a bit more visual, we could use the [Gauge](Crow.Gauge) class of **crow**. And because the `Gauge` control is not an editable one, no need to make a 2 way binding to be notify of changes in the `Gauge` values.
```csharp
<MyNumericControl Minimum="0" Maximum="100" Value="50">
  <Template>
    <VerticalStack>
      <HorizontalStack Spacing="20" Height="Fit">
        <TextBox Text="{²./Minimum}" Width="30%"/>
        <TextBox Text="{²./Value}" Width="30%"/>
        <TextBox Text="{²./Maximum}" Width="30%"/>
      </HorizontalStack>
      <Gauge Height="20" Margin="5" Minimum="{./Minimum}" Maximum="{./Maximum}" Value="{./Value}"/>
    </VerticalStack>
  </Template>
</MyNumericControl>
```

[Source](../blob/master/Samples/common/src/MyNumericControl.cs)
[IML](../blob/master/Samples/common/ui/Interfaces/Tutorials/myNumericControlTest.crow)