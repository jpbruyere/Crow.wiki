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
public class Interface : ILayoutable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Interface ()` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `ActiveWidget` | _Widget is focused and button is down or another perif action is occuring , it can not lose focus while Active_ |
| [[/images/property.jpg]] | `ArrangeChildren` | __ |
| [[/images/property.jpg]] | `ClientRectangle` | __ |
| [[/images/property.jpg]] | `FocusedWidget` | _Widget has the keyboard or mouse focus_ |
| [[/images/property.jpg]] | `HostContainer` | __ |
| [[/images/property.jpg]] | `HoverWidget` | _Pointer is over the widget_ |
| [[/images/property.jpg]] | `LayoutingTries` | __ |
| [[/images/property.jpg]] | `LogicalParent` | __ |
| [[/images/property.jpg]] | `MouseCursor` | __ |
| [[/images/property.jpg]] | `Parent` | __ |
| [[/images/property.jpg]] | `RegisteredLayoutings` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `GraphicObject AddWidget(string path)` | _Create an instance of a GraphicObject and add it to the GraphicTree of this Interface_ |
| [[/images/method.jpg]] | `void AddWidget(GraphicObject g)` | _Add widget to the Graphic tree of this interface and register it for layouting_ |
| [[/images/method.jpg]] | `void ClearInterface()` | _Remove all Graphic objects from top container_ |
| [[/images/method.jpg]] | `Rectangle ContextCoordinates(Rectangle r)` | __ |
| [[/images/method.jpg]] | `void DeleteWidget(GraphicObject g)` | _Set visible state of widget to false and delete if from the graphic tree_ |
| [[/images/method.jpg]] | `void EnqueueForRepaint(GraphicObject g)` | _Enqueue Graphic object for Repaint, DrawingQueue is locked because GraphObj's property Set methods could trigger an update from another thread Once in that queue, that means that the layouting of obj and childs have succeed, the next step when dequeued will be clipping registration_ |
| [[/images/method.jpg]] | `GraphicObject FindByName(string nameToFind)` | _Search a Graphic object in the tree named 'nameToFind'_ |
| [[/images/method.jpg]] | `Instantiator GetInstantiator(string path)` | _Fetch instantiator from cache or create it._ |
| [[/images/method.jpg]] | `ItemTemplate GetItemTemplate(string path)` | _Item templates are derived from instantiator, this function try to fetch the requested one in the cache or create it. They have additional properties for recursivity and custom display per item type_ |
| [[/images/method.jpg]] | `Rectangle getSlot()` | __ |
| [[/images/method.jpg]] | `Stream GetStreamFromPath(string path)` | _Open file or find a resource from path string_ |
| [[/images/method.jpg]] | `GraphicObject Load(string path)` | _Create an instance of a GraphicObject linked to this interface but not added to the GraphicTree_ |
| [[/images/method.jpg]] | `void LoaderInvoker(object instance)` | __ |
| [[/images/method.jpg]] | `GraphicObject LoadIMLFragment(string imlFragment)` | _Add the content of the IML fragment to the graphic tree of this interface_ |
| [[/images/method.jpg]] | `bool PointIsIn(ref Point m)` | __ |
| [[/images/method.jpg]] | `bool ProcessKeyDown(int Key)` | _Forward key down event from the host to the crow interface_ |
| [[/images/method.jpg]] | `bool ProcessKeyPress(char Key)` | _Forward a translated key press event from the host to the crow interface_ |
| [[/images/method.jpg]] | `bool ProcessKeyUp(int Key)` | _Forward key up event from the host to the crow interface_ |
| [[/images/method.jpg]] | `bool ProcessMouseButtonDown(int button)` | _Forward the mouse down event from the host to the crow interface_ |
| [[/images/method.jpg]] | `bool ProcessMouseButtonUp(int button)` | _Forward the mouse up event from the host to the crow interface_ |
| [[/images/method.jpg]] | `bool ProcessMouseMove(int x, int y)` | _Processes mouse move events from the root container, this function should be called by the host on mouse move event to forward events to crow interfaces_ |
| [[/images/method.jpg]] | `bool ProcessMouseWheelChanged(float delta)` | _Forward the mouse wheel event from the host to the crow interface_ |
| [[/images/method.jpg]] | `void ProcessResize(Rectangle bounds)` | _Resize the interface. This function should be called by the host when window resize event occurs._ |
| [[/images/method.jpg]] | `void PutOnTop(GraphicObject g, bool isOverlay=false)` | _Put widget on top of other root widgets_ |
| [[/images/method.jpg]] | `void RegisterClip(Rectangle r)` | __ |
| [[/images/method.jpg]] | `void RegisterForLayouting(LayoutingType layoutType)` | __ |
| [[/images/method.jpg]] | `void RemoveWidget(GraphicObject g)` | _Set visible state of widget to false and remove if from the graphic tree_ |
| [[/images/method.jpg]] | `void Save< T >(string file, T graphicObject)` | __ |
| [[/images/method.jpg]] | `Rectangle ScreenCoordinates(Rectangle r)` | __ |
| [[/images/method.jpg]] | `void ShowContextMenu(GraphicObject go)` | __ |
| [[/images/method.jpg]] | `void Update()` | _Main Update loop, executed in this interface thread, protected by the UpdateMutex Steps:_ |
| [[/images/method.jpg]] | `bool UpdateLayout(LayoutingType layoutType)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `KeyboardKeyDown` | __ |
| [[/images/event.jpg]] | `KeyboardKeyUp` | __ |
| [[/images/event.jpg]] | `MouseButtonDown` | __ |
| [[/images/event.jpg]] | `MouseButtonUp` | __ |
| [[/images/event.jpg]] | `MouseClick` | __ |
| [[/images/event.jpg]] | `MouseCursorChanged` | __ |
| [[/images/event.jpg]] | `MouseMove` | __ |
| [[/images/event.jpg]] | `MouseWheelChanged` | __ |
| [[/images/event.jpg]] | `Quit` | __ |
