To connect the component declared in `IML` to your code in `c#`, attribute values of IML accept binding expressions enclosed in `{}`.

First, create a public property in your main application class:

```csharp
class MyApplication : Interface	{

  public string Message { get; set; }

  static void Main (string[] args) {
    using (MyApplication app = new MyApplication ())
      app.Run ();
```

Next, in your IML, this property may be accessed enclosed in `{}`:
```xml
<Label Text="{Message}"/>
```
This simple expression will try to find the requested member in the current `DataSource`. Usually, the top level datasource of IML is set on loading:

```csharp
Load ("test.crow").DataSource = this;
```
This is ok for constant value, but what if you want to track value changes. In crow, classes that will act as data provider should implement the `IValueChange` interface.
The `Interface` class already implement this interface, so you may notify changes by calling:

```csharp
NotifyValueChanged ("Message", "this is the new message content");
```
This notification is usualy donne in the property setter:
```csharp
  public string Message {
    get => message;
	  set {
      message = value;
	    NotifyValueChanged ("Message", message);
	  }
  }
```
You may also notify changes to the IML component without actually creating the property. This is called `property less bindings`.

As soon as a binding is expressed in IML, the binding system will listen to changes with that name.

If the class that you want to use as binding provider has not implemented the `IValueChange` interface, the initila value of the target member will be load on startup but not change will be noticed.

The typical implementation for value change is has follow, the only requirement is the `ValueChange event`, but it's common to add helper method to ease notification:

```csharp
public abstract class CommandBase : IValueChange
{
	#region IValueChange implementation
	public event EventHandler<ValueChangeEventArgs> ValueChanged;
	public virtual void NotifyValueChanged(string MemberName, object _value)
	{
		ValueChanged.Raise(this, new ValueChangeEventArgs(MemberName, _value));
	}
	#endregion
```
You may also use the `CallerMemberName` attribute of the `System.Runtime.CompilerServices`so that the member name in the notify call well be set automatically by the compiler:
```csharp
public void NotifyValueChanged (object _value, [CallerMemberName] string caller = null)
{
	NotifyValueChanged (caller, _value);
}
//the when you are in a property and wand to notify it's change, you may call the notify method with only the value argument, but only if the member name is the same as the property your're in
```csharp
public bool Status {
  get => status;
  set {
    status = value;
    NotifyValueChanged ("status");
  }
}


