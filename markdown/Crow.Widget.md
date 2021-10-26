The base class for all the ui components. 




**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Widget`
  - [`ColorSelector`](Crow.ColorSelector)
  - [`ColorSlider`](Crow.ColorSlider)
  - [`Gauge`](Crow.Gauge)
  - [`GroupBase`](Crow.GroupBase)
  - [`Label`](Crow.Label)
  - [`PrivateContainer`](Crow.PrivateContainer)
  - [`Scalable`](Crow.Scalable)
  - [`ScrollingObject`](Crow.ScrollingObject)
  - [`Splitter`](Crow.Splitter)
#### Syntax

```csharp
public class Widget : ILayoutable, ICommandHost
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Widget (Interface iface, string style=null)` | _This constructor **must** be used when creating widget from code._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `AllowDrag` | _If true, allow widget to be dragged and dropped._ |
| [[/images/property.jpg]] | `AllowDrop` | _If true, allow widgets of type listed in 'AllowedDropTypes' to be dropped in this widget during drag and drop operations._ |
| [[/images/property.jpg]] | `AllowedDropTypes` | _Semicolon separated list of accepted types as dropped widget._ |
| [[/images/property.jpg]] | `ArrangeChildren` | __ |
| [[/images/property.jpg]] | `Background` | _background fill of the control, maybe solid color, gradient, image, or svg_ |
| [[/images/property.jpg]] | `BubbleEvents` | _if false, prevent mouse events to bubble to the parent in any case._ |
| [[/images/property.jpg]] | `CacheEnabled` | _If enabled, resulting bitmap of graphic object is cached speeding up rendering of complex object. Default is enabled._ |
| [[/images/property.jpg]] | `ClientRectangle` | _Local coordinates of the client rectangle. The x and y are equal to the margin._ |
| [[/images/property.jpg]] | `ClipToClientRect` | _If true, rendering of Widget is clipped inside client rectangle_ |
| [[/images/property.jpg]] | `ContextCommands` | __ |
| [[/images/property.jpg]] | `CornerRadius` | _to get rounded corners_ |
| [[/images/property.jpg]] | `DataSource` | _Seek first logical tree upward if logicalParent is set, or seek graphic tree for a not null dataSource that will be active for all descendants having dataSource=null_ |
| [[/images/property.jpg]] | `DataSourceType` | _Fully qualify type name of expected data source. If set, datasource bindings will be speedup by avoiding reflexion in generated dyn methods. If an object of a different type is set as datasource, bindings will be canceled. It accepts all derived type._ |
| [[/images/property.jpg]] | `Fit` | _Helper property used to set width and height to fit in one call_ |
| [[/images/property.jpg]] | `Focusable` | _Indicate that this object may received focus or not, if not focusable all the descendants are affected._ |
| [[/images/property.jpg]] | `Font` | _Font being used in many controls, it is defined in the base Widget class._ |
| [[/images/property.jpg]] | `Foreground` | _Foreground fill of the control, usage may be different among derived controls_ |
| [[/images/property.jpg]] | `HasFocus` | _True when this control has the focus, only one control per interface may have it._ |
| [[/images/property.jpg]] | `Height` | _Height of this control, by default inherited from parent. May have special values such as Stretched or Fit. It may be proportionnal or absolute._ |
| [[/images/property.jpg]] | `HeightPolicy` | _Was Used for binding on dimensions, this property will never hold fixed size, but instead only Fit or Stretched, **with inherited state implementation, it is not longer used in binding**_ |
| [[/images/property.jpg]] | `HorizontalAlignment` | _Horizontal alignment inside parent, disabled if width is stretched or left coordinate is not null_ |
| [[/images/property.jpg]] | `IsActive` | _true if this control is active, this means that mouse has been pressed in it and not yet released. It could be used for other two states periferic action._ |
| [[/images/property.jpg]] | `IsDragged` | __ |
| [[/images/property.jpg]] | `IsDropTarget` | __ |
| [[/images/property.jpg]] | `IsEnabled` | _get or set the enabled state, disabling a control will affect focuability and also it's rendering which will be grayed_ |
| [[/images/property.jpg]] | `IsHover` | _true if this control has the pointer hover_ |
| [[/images/property.jpg]] | `IsVisible` | _set the visible state of the control, invisible controls does reserve space in the layouting system._ |
| [[/images/property.jpg]] | `Left` | _x position inside parent_ |
| [[/images/property.jpg]] | `localLogicalParentIsNull` | __ |
| [[/images/property.jpg]] | `LogicalParent` | _Logical parenting is used to override the default Graphic tree hierarchy for datasource resolution._ |
| [[/images/property.jpg]] | `Margin` | _This is a single integer for the 4 direction, a gap between the control and it's container, by default it is filled with the background._ |
| [[/images/property.jpg]] | `MaximumSize` | _Maximum width and height for this control, unlimited if null._ |
| [[/images/property.jpg]] | `MinimumSize` | _Minimal width and height for this control_ |
| [[/images/property.jpg]] | `MouseCursor` | _Determine Cursor when mouse is Hover._ |
| [[/images/property.jpg]] | `MouseRepeat` | _true if holding mouse button down should trigger multiple click events_ |
| [[/images/property.jpg]] | `Name` | _Name is used in binding to reference other GraphicObjects inside the graphic tree and by template controls to find special element in their template implementation such as a container or a group to put children in._ |
| [[/images/property.jpg]] | `Parent` | _Parent in the graphic tree, used for rendering and layouting_ |
| [[/images/property.jpg]] | `RegisteredLayoutings` | _Curently queued layouting passes._ |
| [[/images/property.jpg]] | `RequiredLayoutings` | _Required layouting passes before this widget may be renderend._ |
| [[/images/property.jpg]] | `RootDataLevel` | _If true, lock datasource seeking upward in logic or graphic tree to this widget._ |
| [[/images/property.jpg]] | `StickyMouse` | _When StickyMouse value is greater than zero and StickyMouseEnabled is true, mouse will be sticked over the widget until x or y delta is greater than the StickyMouse value. This is usefulle for very thin (1 pixel) border that need to be grabbed with the mouse._ |
| [[/images/property.jpg]] | `StickyMouseEnabled` | _Boolean for enabling or not the sticky mouse mechanic_ |
| [[/images/property.jpg]] | `Style` | _Style key to use for this control_ |
| [[/images/property.jpg]] | `Tag` | _Random value placeholder_ |
| [[/images/property.jpg]] | `Tooltip` | _Gets or sets a tooltip to show when mouse stay still over the control._ |
| [[/images/property.jpg]] | `Top` | _y position inside parent_ |
| [[/images/property.jpg]] | `VerticalAlignment` | _Vertical alignment inside parent, disabled if height is stretched or top coordinate is not null_ |
| [[/images/property.jpg]] | `Visible` | _set the visible state of the control, invisible controls does reserve space in the layouting system._ |
| [[/images/property.jpg]] | `Width` | _Width of this control, by default inherited from parent. May have special values such as Stretched or Fit. It may be proportionnal or absolute._ |
| [[/images/property.jpg]] | `WidthPolicy` | _Was Used for binding on dimensions, this property will never hold fixed size, but instead only Fit or Stretched, **with inherited state implementation, it is not longer used in binding**_ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `bool AcceptDrop(Widget droppedWidget)` | __ |
| [[/images/method.jpg]] | `void checkHoverWidget(MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void ChildrenLayoutingConstraints(ILayoutable layoutable, ref LayoutingType layoutType)` | _Used to prevent some layouting type in children. For example, in the GenericStack, x layouting is dismissed in the direction of the stacking to let the parent arrange children in the x direction._ |
| [[/images/method.jpg]] | `void ClippingRegistration()` | _Register old and new slot for clipping_ |
| [[/images/method.jpg]] | `bool Contains(Widget goToFind)` | __ |
| [[/images/method.jpg]] | `Rectangle ContextCoordinates(Rectangle r)` | _Compute rectangle position on surface of the context. It ma be the first cached surface in parenting chain, or the top backend surface if no cached widget is part of the current widget tree._ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `Widget FindByName(string nameToFind)` | __ |
| [[/images/method.jpg]] | `T FindByType< T >()` | __ |
| [[/images/method.jpg]] | `Rectangle GetClientRectangleForChild(ILayoutable child)` | __ |
| [[/images/method.jpg]] | `Rectangle getSlot()` | __ |
| [[/images/method.jpg]] | `void Initialize()` | _Initialize this Graphic object instance by setting style and default values and loading template if required._ |
| [[/images/method.jpg]] | `bool IsOrIsInside(Widget go)` | _return true if this is contained inside go_ |
| [[/images/method.jpg]] | `void loadDefaultValues()` | _Loads the default values from XML attributes default_ |
| [[/images/method.jpg]] | `int measureRawSize(LayoutingType lt)` | _return size of content + margins_ |
| [[/images/method.jpg]] | `bool MouseIsIn(Point m)` | __ |
| [[/images/method.jpg]] | `void NotifyValueChanged(string MemberName, object _value)` | _Helper function to raise the value changed event_ |
| [[/images/method.jpg]] | `void NotifyValueChangedAuto(object _value, [CallerMemberName] string caller=null)` | __ |
| [[/images/method.jpg]] | `void OnDataSourceChanged(object sender, DataSourceChangeEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onDisable(object sender, EventArgs e)` | __ |
| [[/images/method.jpg]] | `void onDrag(object sender, MouseMoveEventArgs e)` | _equivalent to mouse move for a dragged widget, no bubbling._ |
| [[/images/method.jpg]] | `void onDragLeave(object sender, DragDropEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onDrop(object sender, DragDropEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onEnable(object sender, EventArgs e)` | __ |
| [[/images/method.jpg]] | `void onEndDrag(object sender, DragDropEventArgs e)` | _Occured when dragging ends without dropping_ |
| [[/images/method.jpg]] | `void onKeyDown(object sender, KeyEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onKeyPress(object sender, KeyPressEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onKeyUp(object sender, KeyEventArgs e)` | __ |
| [[/images/method.jpg]] | `void OnLayoutChanges(LayoutingType layoutType)` | _trigger dependant sizing component update_ |
| [[/images/method.jpg]] | `void onMouseClick(object sender, MouseButtonEventArgs e)` | _Default mouse click method. A click is a press and release without mouving combination._ |
| [[/images/method.jpg]] | `void onMouseDoubleClick(object sender, MouseButtonEventArgs e)` | _Default mouse double click method. A double click is two consecutive press and release without mouving combination. within a delay defined by `Interface.DOUBLECLICK_TRESHOLD`_ |
| [[/images/method.jpg]] | `void onMouseDown(object sender, MouseButtonEventArgs e)` | _Default mouse button press method. The `MouseDown` event is raised from withing it._ |
| [[/images/method.jpg]] | `void onMouseEnter(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseLeave(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseMove(object sender, MouseMoveEventArgs e)` | __ |
| [[/images/method.jpg]] | `void onMouseUp(object sender, MouseButtonEventArgs e)` | _Default mouse button release method. The `MouseUp` event is raised from withing it._ |
| [[/images/method.jpg]] | `void onMouseWheel(object sender, MouseWheelEventArgs e)` | __ |
| [[/images/method.jpg]] | `void Paint(Context ctx)` | _Chained painting routine on the parent context of the actual cached version of the widget_ |
| [[/images/method.jpg]] | `bool PointIsIn(ref Point m)` | _Recursive local coordinate point test. After test on parent, point m is in local coord system._ |
| [[/images/method.jpg]] | `void RegisterClip(Rectangle clip)` | _Add clip rectangle to this.clipping and propagate up to root_ |
| [[/images/method.jpg]] | `void RegisterForGraphicUpdate()` | _Full update, if width or height is 'Fit' a layouting is requested, and a redraw is done in any case._ |
| [[/images/method.jpg]] | `void RegisterForLayouting(LayoutingType layoutType)` | __ |
| [[/images/method.jpg]] | `void RegisterForRedraw()` | _query an update of the content without layouting changes_ |
| [[/images/method.jpg]] | `void RegisterForRepaint()` | _query a repaint, if control is cached, cache will not be updated and simply repainted. if not cached, repaint will trigger the onDraw method._ |
| [[/images/method.jpg]] | `Rectangle RelativeSlot(Widget target)` | _Compute coordintates relative to another widget._ |
| [[/images/method.jpg]] | `Rectangle ScreenCoordinates(Rectangle r)` | _Widget coordintate relative to the main drawing surface, normally a GLFW window._ |
| [[/images/method.jpg]] | `Point ScreenPointToLocal(Point p)` | _Used to convert top window coordinate to widget local ones (for mouse for example)._ |
| [[/images/method.jpg]] | `string ToString()` | __ |
| [[/images/method.jpg]] | `bool UpdateLayout(LayoutingType layoutType)` | _Update layout component only one at a time, this is where the computation of alignement and size take place. The redrawing will only be triggered if final slot size has changed_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `DataSourceChanged` | _Occurs when DataSource changed_ |
| [[/images/event.jpg]] | `Disabled` | _Occurs when the enabled state this object is set to false_ |
| [[/images/event.jpg]] | `Drag` | __ |
| [[/images/event.jpg]] | `DragEnter` | __ |
| [[/images/event.jpg]] | `DragLeave` | __ |
| [[/images/event.jpg]] | `Drop` | __ |
| [[/images/event.jpg]] | `Enabled` | _Occurs when this widget is enabled_ |
| [[/images/event.jpg]] | `EndDrag` | __ |
| [[/images/event.jpg]] | `Focused` | _Occurs when this object received focus_ |
| [[/images/event.jpg]] | `Hover` | _Occurs when this widget is hovered by the mouse_ |
| [[/images/event.jpg]] | `Initialized` | _Occurs when default value and styling are loaded, and for templated control, template is also loaded. Bindings should be functionnal as well._ |
| [[/images/event.jpg]] | `KeyDown` | _Occurs when key is pressed when this object is active_ |
| [[/images/event.jpg]] | `KeyPress` | _Occurs when translated key event occurs in the host when this object is active_ |
| [[/images/event.jpg]] | `KeyUp` | _Occurs when key is released when this object is active_ |
| [[/images/event.jpg]] | `LayoutChanged` | _Occurs when one part of the rendering slot changed_ |
| [[/images/event.jpg]] | `LogicalParentChanged` | _Occurs when the logical parent has changed_ |
| [[/images/event.jpg]] | `MouseClick` | _Occurs when mouse button has been pressed then relesed in this object. It bubbles to the root_ |
| [[/images/event.jpg]] | `MouseDoubleClick` | _Occurs when mouse button has been pressed then relesed 2 times in this object. It bubbles to the root_ |
| [[/images/event.jpg]] | `MouseDown` | _Occurs when mouse button is pressed in this object. It bubbles to the root_ |
| [[/images/event.jpg]] | `MouseEnter` | _Occurs when mouse enter the bounding rectangle of this object_ |
| [[/images/event.jpg]] | `MouseLeave` | _Occurs when mouse leave the bounds of this object_ |
| [[/images/event.jpg]] | `MouseMove` | _Occurs when mouse mouve in this object. It bubbles to the root_ |
| [[/images/event.jpg]] | `MouseUp` | _Occurs when mouse button is released in this object. It bubbles to the root_ |
| [[/images/event.jpg]] | `MouseWheelChanged` | _Occurs when mouse wheel is rolled in this object. It bubbles to the root_ |
| [[/images/event.jpg]] | `Painted` | __ |
| [[/images/event.jpg]] | `ParentChanged` | _Occurs when the parent has changed_ |
| [[/images/event.jpg]] | `StartDrag` | __ |
| [[/images/event.jpg]] | `Unfocused` | _Occurs when this object loose focus_ |
| [[/images/event.jpg]] | `Unhover` | _Occurs when this widget is no longuer the hover one_ |
| [[/images/event.jpg]] | `ValueChanged` | _Raise to notify that the value of a property has changed, the binding system rely mainly on this event. the member name may not be present in the class, this is used in **propertyless** bindings, this allow to raise custom named events without needing to create an new one in the class or a new property._ |
