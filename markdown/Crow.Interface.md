The Interface Class is the root of crow graphic trees. It is thread safe allowing application to run multiple interfaces in different threads. It provides the Dirty bitmap and zone of the interface to be drawn on screen. 


The Interface contains :
* rendering and layouting queues and logic.
* helpers to load XML interfaces files directely bound to this interface
* global static constants and variables of CROW
* Keyboard and Mouse logic
* the resulting bitmap of the interface

the master branch and the nuget package includes an OpenTK renderer which allows the creation of multiple threaded interfaces.
If you intend to create another renderer (GDK, vulkan, etc) the minimal step is to put an interface instance as member of your root object and call (optionally in another thread) the update function at regular interval. Then you have to call mouse, keyboard and resize functions of the interface when those events occurs in the host app.
The resulting surface (a byte array in the OpenTK renderer) is made available and protected with the RenderMutex of the interface. 


**namespace**:  `Crow`


#### Inheritance Hierarchy

- [`ILayoutable`](Crow.ILayoutable)
  - `Interface`
#### Syntax

```csharp
public class Interface : ILayoutable, IValueChange
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Interface (vkvg.Device dev, int width=800, int height=600)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `ActiveWidget` | _Widget is focused and button is down or another perif action is occuring , it can not lose focus while Active_ |
| [[/images/property.jpg]] | `Alt` | __ |
| [[/images/property.jpg]] | `ArrangeChildren` | __ |
| [[/images/property.jpg]] | `ClientRectangle` | __ |
| [[/images/property.jpg]] | `Ctrl` | __ |
| [[/images/property.jpg]] | `FocusedWidget` | _Widget has the keyboard or mouse focus_ |
| [[/images/property.jpg]] | `HostContainer` | __ |
| [[/images/property.jpg]] | `HoverWidget` | _Pointer is over the widget_ |
| [[/images/property.jpg]] | `LayoutingTries` | __ |
| [[/images/property.jpg]] | `LogicalParent` | __ |
| [[/images/property.jpg]] | `MouseCursor` | __ |
| [[/images/property.jpg]] | `Parent` | __ |
| [[/images/property.jpg]] | `RegisteredLayoutings` | __ |
| [[/images/property.jpg]] | `Shift` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `Widget AddWidget(Widget g)` | _Add widget to the Graphic tree of this interface and register it for layouting_ |
| [[/images/method.jpg]] | `void ClearDragImage()` | __ |
| [[/images/method.jpg]] | `void ClearInterface()` | _Remove all Graphic objects from top container_ |
| [[/images/method.jpg]] | `Rectangle ContextCoordinates(Rectangle r)` | __ |
| [[/images/method.jpg]] | `Widget CreateInstance(string path)` | _Create an instance of a GraphicObject linked to this interface but not added to the GraphicTree_ |
| [[/images/method.jpg]] | `Instantiator CreateITorFromIMLFragment(string imlFragment)` | _Create an instantiator bound to this interface from the IML fragment_ |
| [[/images/method.jpg]] | `Widget CreateTemplateInstance(string path, Type declaringType)` | _Create an instance of a GraphicObject linked to this interface but not added to the GraphicTree_ |
| [[/images/method.jpg]] | `void DeleteWidget(Widget g)` | _Set visible state of widget to false and delete if from the graphic tree_ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `void EnqueueForRepaint(Widget g)` | _Enqueue Graphic object for Repaint, DrawingQueue is locked because GraphObj's property Set methods could trigger an update from another thread Once in that queue, that means that the layouting of obj and childs have succeed, the next step when dequeued will be clipping registration_ |
| [[/images/method.jpg]] | `Widget FindByName(string nameToFind)` | _Search a Graphic object in the tree named 'nameToFind'_ |
| [[/images/method.jpg]] | `Instantiator GetInstantiator(string path)` | _Fetch instantiator from cache or create it._ |
| [[/images/method.jpg]] | `ItemTemplate GetItemTemplate(string path, Type declaringType)` | _Item templates are derived from instantiator, this function try to fetch the requested one in the cache or create it. They have additional properties for recursivity and custom display per item type_ |
| [[/images/method.jpg]] | `Rectangle getSlot()` | __ |
| [[/images/method.jpg]] | `Stream GetStreamFromPath(string path)` | _Open file or find a resource from path string_ |
| [[/images/method.jpg]] | `Stream GetTemplateStreamFromPath(string path, Type declaringType)` | _get template stream from path providing the declaring type for which this template is loaded. If not found in entry assembly, the assembly where the type is defined will be searched_ |
| [[/images/method.jpg]] | `void Init()` | __ |
| [[/images/method.jpg]] | `bool IsKeyDown(Key key)` | __ |
| [[/images/method.jpg]] | `Widget Load(string path)` | _Create an instance of a GraphicObject and add it to the GraphicTree of this Interface_ |
| [[/images/method.jpg]] | `void LoaderInvoker(object instance)` | __ |
| [[/images/method.jpg]] | `Widget LoadIMLFragment(string imlFragment)` | _Add the content of the IML fragment to the graphic tree of this interface_ |
| [[/images/method.jpg]] | `void NotifyValueChanged(string MemberName, object _value)` | __ |
| [[/images/method.jpg]] | `bool PointIsIn(ref Point m)` | __ |
| [[/images/method.jpg]] | `void ProcessEvents()` | __ |
| [[/images/method.jpg]] | `bool ProcessKeyDown(Key key)` | __ |
| [[/images/method.jpg]] | `bool ProcessKeyPress(char c)` | __ |
| [[/images/method.jpg]] | `bool ProcessKeyUp(Key key)` | __ |
| [[/images/method.jpg]] | `bool ProcessMouseButtonDown(MouseButton button)` | _Forward the mouse down event from the host to the crow interface_ |
| [[/images/method.jpg]] | `bool ProcessMouseButtonUp(Crow.MouseButton button)` | _Forward the mouse up event from the host to the crow interface_ |
| [[/images/method.jpg]] | `bool ProcessMouseMove(int x, int y)` | _Processes mouse move events from the root container, this function should be called by the host on mouse move event to forward events to crow interfaces_ |
| [[/images/method.jpg]] | `bool ProcessMouseWheelChanged(float delta)` | _Forward the mouse wheel event from the host to the crow interface_ |
| [[/images/method.jpg]] | `void ProcessResize(Rectangle bounds)` | _Resize the interface. This function should be called by the host when window resize event occurs._ |
| [[/images/method.jpg]] | `void PutOnTop(Widget g, bool isOverlay=false)` | _Put widget on top of other root widgets_ |
| [[/images/method.jpg]] | `void RegisterClip(Rectangle r)` | __ |
| [[/images/method.jpg]] | `void RegisterForLayouting(LayoutingType layoutType)` | __ |
| [[/images/method.jpg]] | `void RemoveWidget(Widget g)` | _Set visible state of widget to false and remove if from the graphic tree_ |
| [[/images/method.jpg]] | `void Run()` | __ |
| [[/images/method.jpg]] | `Rectangle ScreenCoordinates(Rectangle r)` | __ |
| [[/images/method.jpg]] | `void ShowContextMenu(Widget go)` | __ |
| [[/images/method.jpg]] | `Stream StaticGetStreamFromPath(string path)` | __ |
| [[/images/method.jpg]] | `void Update()` | _Main Update loop, executed in this interface thread, protected by the UpdateMutex Steps:_ |
| [[/images/method.jpg]] | `bool UpdateLayout(LayoutingType layoutType)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `MouseCursorChanged` | _Connect to this event to receive mouse cursor change request from crom._ |
| [[/images/event.jpg]] | `ValueChanged` | __ |
