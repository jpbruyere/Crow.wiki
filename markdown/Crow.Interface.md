Interface is the base class for building crow application. It is thread safe allowing application to run multiple interfaces in different threads. 


The Interface contains :
* rendering and layouting queues and logic.
* helpers to load IML interfaces files directely bound to this interface
* global static constants and variables of CROW
* Keyboard and Mouse logic



**namespace**:  `Crow`


#### Inheritance Hierarchy

- `Interface`
#### Syntax

```csharp
public class Interface : ILayoutable, ICommandHost
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Interface (int width, int height, IntPtr glfwWindowHandle)` | _Create a new Crow Interface by providing an existing valid GLFW window handle. UI thread will not be started, and the main surface will not be initialized. This is used to give crow support to existing glfw application by providing a custom suface creation, and a custom update thread._
| [[/images/method.jpg]] | ` Interface (int width=800, int height=600, bool startUIThread=true, bool createSurface=true)` | _Create a standard Crow interface._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `ActiveWidget` | _Widget is focused and button is down or another perif action is occuring , it can not lose focus while Active_ |
| [[/images/property.jpg]] | `Alt` | __ |
| [[/images/property.jpg]] | `ArrangeChildren` | __ |
| [[/images/property.jpg]] | `ClientRectangle` | __ |
| [[/images/property.jpg]] | `Clipboard` | __ |
| [[/images/property.jpg]] | `CrowAssemblyNames` | _Each time this array is set, the resolved Assemblies will be added to the CrowAssemblies list, see 'AddCrowAssembly' for details._ |
| [[/images/property.jpg]] | `Ctrl` | __ |
| [[/images/property.jpg]] | `DragAndDropInProgress` | __ |
| [[/images/property.jpg]] | `DropTarget` | __ |
| [[/images/property.jpg]] | `FocusedWidget` | _Widget has the keyboard or mouse focus_ |
| [[/images/property.jpg]] | `HostContainer` | __ |
| [[/images/property.jpg]] | `HoverWidget` | _Pointer is over the widget_ |
| [[/images/property.jpg]] | `LayoutingTries` | __ |
| [[/images/property.jpg]] | `LogicalParent` | __ |
| [[/images/property.jpg]] | `MouseCursor` | __ |
| [[/images/property.jpg]] | `MousePosition` | __ |
| [[/images/property.jpg]] | `Parent` | __ |
| [[/images/property.jpg]] | `RegisteredLayoutings` | __ |
| [[/images/property.jpg]] | `RequiredLayoutings` | __ |
| [[/images/property.jpg]] | `Running` | __ |
| [[/images/property.jpg]] | `Shift` | __ |
| [[/images/property.jpg]] | `SolidBackground` | __ |
| [[/images/property.jpg]] | `SurfacePointer` | __ |
| [[/images/property.jpg]] | `Theme` | __ |
| [[/images/property.jpg]] | `WindowHandle` | _Native GLFW window handle bound to this interface._ |
| [[/images/property.jpg]] | `WindowTitle` | __ |
| [[/images/property.jpg]] | `ZoomFactor` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddCrowAssembly(Assembly a)` | _Add Assembly that may contains CROW ui ressources like custom widget classes, IML, images, ... Styling fond in those assemblies are automatically loaded on addition; This assembly will be searched for embedded ressource resolution, extension methods, and custom widgets. For those assemblies to be added by simple name, see 'CrowAssemblyNames'._ |
| [[/images/method.jpg]] | `Widget AddWidget(Widget g)` | _Add widget to the Graphic tree of this interface and register it for layouting_ |
| [[/images/method.jpg]] | `void ChildrenLayoutingConstraints(ILayoutable layoutable, ref LayoutingType layoutType)` | __ |
| [[/images/method.jpg]] | `void ClearDragImage()` | __ |
| [[/images/method.jpg]] | `void ClearInterface()` | _Remove all Graphic objects from top container_ |
| [[/images/method.jpg]] | `Rectangle ContextCoordinates(Rectangle r)` | __ |
| [[/images/method.jpg]] | `void CreateDragImage(Surface img, Rectangle bounds, bool followMouse=true)` | __ |
| [[/images/method.jpg]] | `Widget CreateInstance(string path)` | _Create an instance of a Widget linked to this interface but not added to the GraphicTree_ |
| [[/images/method.jpg]] | `T CreateInstance< T >(string path)` | __ |
| [[/images/method.jpg]] | `Instantiator CreateITorFromIMLFragment(string imlFragment)` | _Create an instantiator bound to this interface from the IML fragment_ |
| [[/images/method.jpg]] | `void CreateMainSurface(ref Rectangle r)` | _??_ |
| [[/images/method.jpg]] | `Surface CreateSurface(ref Rectangle r)` | __ |
| [[/images/method.jpg]] | `Surface CreateSurface(int width, int height)` | __ |
| [[/images/method.jpg]] | `Surface CreateSurface(IntPtr existingSurfaceHandle)` | __ |
| [[/images/method.jpg]] | `Surface CreateSurfaceForData(IntPtr data, int width, int height)` | __ |
| [[/images/method.jpg]] | `void DeleteWidget(Widget g)` | _Set visible state of widget to false and delete if from the graphic tree_ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `void EnqueueForRepaint(Widget g)` | _Enqueue Graphic object for Repaint, DrawingQueue is locked because GraphObj's property Set methods could trigger an update from another thread Once in that queue, that means that the layouting of obj and childs have succeed, the next step when dequeued will be clipping registration_ |
| [[/images/method.jpg]] | `Widget FindByName(string nameToFind)` | _Search a Graphic object in the tree named 'nameToFind'_ |
| [[/images/method.jpg]] | `void ForceMousePosition()` | _Ask OS to force the mouse position to the actual coordinate of Interface.MousePosition_ |
| [[/images/method.jpg]] | `Rectangle GetClientRectangleForChild(ILayoutable child)` | __ |
| [[/images/method.jpg]] | `Instantiator GetInstantiator(string path)` | _Fetch instantiator from cache or create it._ |
| [[/images/method.jpg]] | `ItemTemplate GetItemTemplate(string path)` | _Item templates are derived from instantiator, this function try to fetch the requested one in the cache or create it. They have additional properties for recursivity and custom display per item type_ |
| [[/images/method.jpg]] | `Rectangle getSlot()` | __ |
| [[/images/method.jpg]] | `Stream GetStreamFromPath(string path)` | __ |
| [[/images/method.jpg]] | `Type GetWidgetTypeFromName(string typeName)` | _search for graphic object type in crow assembly, if not found, search for type independently of namespace in all the loaded assemblies_ |
| [[/images/method.jpg]] | `void Init()` | _load styling, init default tooltips and context menus, load main.crow resource if exists._ |
| [[/images/method.jpg]] | `void InterfaceThread()` | __ |
| [[/images/method.jpg]] | `bool IsDown(MouseButton button)` | __ |
| [[/images/method.jpg]] | `bool IsKeyDown(Key key)` | __ |
| [[/images/method.jpg]] | `Widget Load(string path)` | _Create an instance of a Widget and add it to the GraphicTree of this Interface_ |
| [[/images/method.jpg]] | `T Load< T >(string path)` | __ |
| [[/images/method.jpg]] | `void LoaderInvoker(object instance)` | _Main Cairo context_ |
| [[/images/method.jpg]] | `Widget LoadIMLFragment(string imlFragment)` | _Add the content of the IML fragment to the graphic tree of this interface_ |
| [[/images/method.jpg]] | `T LoadIMLFragment< T >(string imlFragment)` | __ |
| [[/images/method.jpg]] | `void LoadStyle(string stylePath)` | __ |
| [[/images/method.jpg]] | `void LoadStyle(Stream stream, string resId)` | __ |
| [[/images/method.jpg]] | `void NotifyValueChanged(string MemberName, object _value)` | __ |
| [[/images/method.jpg]] | `void NotifyValueChanged(object _value, [CallerMemberName] string caller=null)` | __ |
| [[/images/method.jpg]] | `bool OnKeyDown(KeyEventArgs e)` | __ |
| [[/images/method.jpg]] | `bool OnKeyPress(char c)` | __ |
| [[/images/method.jpg]] | `bool OnKeyUp(KeyEventArgs e)` | __ |
| [[/images/method.jpg]] | `bool OnMouseButtonDown(MouseButton button)` | _Forward the mouse down event from the host to the hover widget in the crow interface_ |
| [[/images/method.jpg]] | `bool OnMouseButtonUp(MouseButton button)` | _Forward the mouse up event from the host to the crow interface_ |
| [[/images/method.jpg]] | `bool OnMouseMove(int x, int y)` | _Processes mouse move events from the root container, this function should be called by the host on mouse move event to forward events to crow interfaces_ |
| [[/images/method.jpg]] | `bool OnMouseWheelChanged(float delta)` | _Forward the mouse wheel event from the host to the crow interface_ |
| [[/images/method.jpg]] | `bool PointIsIn(ref Point m)` | __ |
| [[/images/method.jpg]] | `void ProcessResize(Rectangle bounds)` | _Resize the interface. This function should be called by the host when window resize event occurs._ |
| [[/images/method.jpg]] | `void PutOnTop(Widget g, bool isOverlay=false)` | _Put widget on top of other root widgets_ |
| [[/images/method.jpg]] | `void Quit()` | __ |
| [[/images/method.jpg]] | `void RegisterClip(Rectangle r)` | __ |
| [[/images/method.jpg]] | `void RegisterForLayouting(LayoutingType layoutType)` | __ |
| [[/images/method.jpg]] | `void RemoveCrowAssembly(Assembly a)` | _Remove Assembly from the CrowAssembly list. See 'AddCrowAssembly' for details._ |
| [[/images/method.jpg]] | `void RemoveWidget(Widget g)` | _Set visible state of widget to false and remove if from the graphic tree_ |
| [[/images/method.jpg]] | `void Run()` | _call Init() then enter the running loop performing ProcessEvents until running==false._ |
| [[/images/method.jpg]] | `Rectangle ScreenCoordinates(Rectangle r)` | __ |
| [[/images/method.jpg]] | `MethodInfo SearchExtMethod(Type t, string methodName)` | __ |
| [[/images/method.jpg]] | `void SetWindowIcon(string path)` | _Set the main GLFW window icon._ |
| [[/images/method.jpg]] | `void ShowContextMenu(Widget go)` | __ |
| [[/images/method.jpg]] | `void Terminate()` | __ |
| [[/images/method.jpg]] | `void Update(Context ctx=null)` | _Main Update loop, executed in this interface thread, protected by the UpdateMutex Steps:_ |
| [[/images/method.jpg]] | `void UpdateFrame()` | __ |
| [[/images/method.jpg]] | `bool UpdateLayout(LayoutingType layoutType)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/event.jpg]] | `EndDragOperation` | __ |
| [[/images/event.jpg]] | `Initialized` | _Each control need a ref to the root interface containing it, if not set in Widget.currentInterface, the ref of this one will be stored in Widget.currentInterface_ |
| [[/images/event.jpg]] | `KeyDown` | __ |
| [[/images/event.jpg]] | `KeyUp` | __ |
| [[/images/event.jpg]] | `StartDragOperation` | __ |
| [[/images/event.jpg]] | `ValueChanged` | __ |
