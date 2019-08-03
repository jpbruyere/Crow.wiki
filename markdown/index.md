## `Crow` namespace

| class | description |
| --- | --- |
| [`AnalogMeter`](Crow.AnalogMeter) | __ |
| [`BmpPicture`](Crow.BmpPicture) | _Derived from FILL for loading and drawing bitmaps in the interface_ |
| [`Border`](Crow.Border) | _simple container with border_ |
| [`BubblingMouseButtonEventArg`](Crow.BubblingMouseButtonEventArg) | _Store focused widget while bubbling mouse down event to the top_ |
| [`Button`](Crow.Button) | _templated button control_ |
| [`CheckBox`](Crow.CheckBox) | _templated checkbox control_ |
| [`ColorPicker`](Crow.ColorPicker) | _templated color selector control_ |
| [`ColorSelector`](Crow.ColorSelector) | _simple squarred rgb color selector_ |
| [`ComboBox`](Crow.ComboBox) | _templated control for selecting value in a pop up list_ |
| [`Command`](Crow.Command) | _helper class to bind in one step icon, caption, action, and validity tests to a controls_ |
| [`ConfigItem`](Crow.ConfigItem) | _single element of configuration_ |
| [`Configuration`](Crow.Configuration) | _Application wide Configuration store utility_ |
| [`Container`](Crow.Container) | _simple container accepting one child_ |
| [`CrowThread`](Crow.CrowThread) | _Thread monitored by current interface with Finished event when state==Stopped_ |
| [`DataSourceChangeEventArgs`](Crow.DataSourceChangeEventArgs) | __ |
| [`DesignCategory`](Crow.DesignCategory) | __ |
| [`DesignIgnore`](Crow.DesignIgnore) | __ |
| [`DirectoryView`](Crow.DirectoryView) | _templated directory viewer_ |
| [`DockStack`](Crow.DockStack) | __ |
| [`DockWindow`](Crow.DockWindow) | __ |
| [`Docker`](Crow.Docker) | __ |
| [`DockingView`](Crow.DockingView) | __ |
| [`DocksView`](Crow.DocksView) | __ |
| [`DragDropEventArgs`](Crow.DragDropEventArgs) | __ |
| [`DrawingHelpers`](Crow.DrawingHelpers) | __ |
| [`DynAttribute`](Crow.DynAttribute) | __ |
| [`EnumSelector`](Crow.EnumSelector) | _Convenient widget for selecting value from enum_ |
| [`Expandable`](Crow.Expandable) | _templated control whose content can be hidden and shown on demand_ |
| [`ExtensionsMethods`](Crow.ExtensionsMethods) | __ |
| [`FileDialog`](Crow.FileDialog) | _templated control for selecting files_ |
| [`Fill`](Crow.Fill) | _base class for drawing content to paint on backend_ |
| [`Font`](Crow.Font) | __ |
| [`GenericStack`](Crow.GenericStack) | _group container that stacked its children horizontally or vertically_ |
| [`Gradient`](Crow.Gradient) | __ |
| [`GraduatedSlider`](Crow.GraduatedSlider) | __ |
| [`GraphicObject`](Crow.GraphicObject) | _The base class for all the graphic tree elements._ |
| [`Grid`](Crow.Grid) | _Simple grid container Allow symetric placement of children on a grid, excedental child (above grid sizing) are ignored and invisible child keep their place in the grid_ |
| [`Group`](Crow.Group) | __ |
| [`GroupBox`](Crow.GroupBox) | _templated container accepting one child_ |
| [`HorizontalStack`](Crow.HorizontalStack) | _group control stacking its children horizontally_ |
| [`HueSelector`](Crow.HueSelector) | __ |
| [`IMLContainer`](Crow.IMLContainer) | __ |
| [`Image`](Crow.Image) | _Base widget to display an image. Accepts bitmaps and SVGs._ |
| [`Instantiator`](Crow.Instantiator) | _Reflexion being very slow, the settings of the starting values for widgets are set by a dynamic method. This method is created on the first instacing and is recalled for further widget instancing._ |
| [`Interface`](Crow.Interface) | _The Interface Class is the root of crow graphic trees. It is thread safe allowing application to run multiple interfaces in different threads. It provides the Dirty bitmap and zone of the interface to be drawn on screen._ |
| [`ItemTemplate`](Crow.ItemTemplate) | _Derived from Instantiator with sub data fetching facilities for hierarchical data access._ |
| [`KeyEventArgs`](Crow.KeyEventArgs) | __ |
| [`KeyPressEventArgs`](Crow.KeyPressEventArgs) | _Defines the event arguments for KeyPress events. Instances of this class are cached: KeyPressEventArgs should only be used inside the relevant event, unless manually cloned._ |
| [`KeyboardKeyEventArgs`](Crow.KeyboardKeyEventArgs) | _Defines the event data for KeyboardDevice events._ |
| [`LQIList`](Crow.LQIList) | __ |
| [`Label`](Crow.Label) | __ |
| [`LayoutingEventArgs`](Crow.LayoutingEventArgs) | __ |
| [`LayoutingQueue`](Crow.LayoutingQueue) | __ |
| [`ListBox`](Crow.ListBox) | __ |
| [`ListChangedEventArg`](Crow.ListChangedEventArg) | __ |
| [`MDIContainer`](Crow.MDIContainer) | __ |
| [`Menu`](Crow.Menu) | __ |
| [`MenuItem`](Crow.MenuItem) | __ |
| [`MessageBox`](Crow.MessageBox) | __ |
| [`MouseButtonEventArgs`](Crow.MouseButtonEventArgs) | _Defines the event data for MouseDevice.ButtonDown and MouseDevice.ButtonUp events._ |
| [`MouseCursorChangedEventArgs`](Crow.MouseCursorChangedEventArgs) | __ |
| [`MouseEventArgs`](Crow.MouseEventArgs) | _Defines the event data for MouseDevice events._ |
| [`MouseMoveEventArgs`](Crow.MouseMoveEventArgs) | _Defines the event data for MouseDevice.Move events._ |
| [`MouseWheelEventArgs`](Crow.MouseWheelEventArgs) | _Defines the event data for MouseDevice.WheelChanged events._ |
| [`NumericControl`](Crow.NumericControl) | __ |
| [`ObservableList`](Crow.ObservableList) | __ |
| [`PathParser`](Crow.PathParser) | __ |
| [`PerformanceMeasure`](Crow.PerformanceMeasure) | __ |
| [`Picture`](Crow.Picture) | _virtual class for loading and drawing picture in the interface_ |
| [`Popper`](Crow.Popper) | __ |
| [`PrivateContainer`](Crow.PrivateContainer) | _Implement drawing and layouting for a single child, but does not expose child to allow reuse of container behaviour for widgets that have other xml hierarchy: example TemplatedControl may have 3 children (template,templateItem,content) but behave exactely as a container for layouting and drawing_ |
| [`ProgressBar`](Crow.ProgressBar) | __ |
| [`RadioButton`](Crow.RadioButton) | __ |
| [`Rectangles`](Crow.Rectangles) | __ |
| [`ReflexionExtensions`](Crow.ReflexionExtensions) | __ |
| [`SaturationValueSelector`](Crow.SaturationValueSelector) | __ |
| [`ScrollBar`](Crow.ScrollBar) | _templeted numeric control_ |
| [`Scroller`](Crow.Scroller) | _scrolling surface, to be contained in a smaller container in which it will be scrolled_ |
| [`ScrollingEventArgs`](Crow.ScrollingEventArgs) | __ |
| [`ScrollingObject`](Crow.ScrollingObject) | _generic class to build scrolling control in both directions_ |
| [`ScrollingTextBox`](Crow.ScrollingTextBox) | _Scrolling text box optimized for monospace fonts, for coding_ |
| [`SelectionChangeEventArgs`](Crow.SelectionChangeEventArgs) | __ |
| [`Shape`](Crow.Shape) | __ |
| [`Slider`](Crow.Slider) | _templated numeric control to select a value by slidding a cursor_ |
| [`SolidColor`](Crow.SolidColor) | __ |
| [`Spinner`](Crow.Spinner) | _templated control for selecting a numeric value by clicking on up and down buttons_ |
| [`Splitter`](Crow.Splitter) | _control to add between children of a Stack to allow them to be resized with the pointer_ |
| [`Style`](Crow.Style) | __ |
| [`StyleReader`](Crow.StyleReader) | _Parser for style files._ |
| [`SvgPicture`](Crow.SvgPicture) | _Derived from FILL for loading and drawing SVG images in the interface_ |
| [`TabItem`](Crow.TabItem) | __ |
| [`TabView`](Crow.TabView) | __ |
| [`TemplatedContainer`](Crow.TemplatedContainer) | _base class for new containers that will use templates._ |
| [`TemplatedControl`](Crow.TemplatedControl) | _Base class for all templated widget_ |
| [`TemplatedGroup`](Crow.TemplatedGroup) | __ |
| [`TestCairoPatch`](Crow.TestCairoPatch) | __ |
| [`TextBox`](Crow.TextBox) | __ |
| [`TextChangeEventArgs`](Crow.TextChangeEventArgs) | __ |
| [`TextRun`](Crow.TextRun) | __ |
| [`TreeView`](Crow.TreeView) | __ |
| [`Trend`](Crow.Trend) | __ |
| [`ValueChangeEventArgs`](Crow.ValueChangeEventArgs) | __ |
| [`VerticalStack`](Crow.VerticalStack) | _group control stacking its children vertically_ |
| [`Widget`](Crow.Widget) | _The base class for all the graphic tree elements._ |
| [`Window`](Crow.Window) | __ |
| [`Wrapper`](Crow.Wrapper) | _group control that arrange its children in a direction and jump to the next line or row when no room is left_ |
| [`XCursor`](Crow.XCursor) | __ |
| [`XCursorFile`](Crow.XCursorFile) | __ |
| [`XmlIgnoreAttribute`](Crow.XmlIgnoreAttribute) | __ |
| [`sharedPicture`](Crow.sharedPicture) | _store data and dimensions for resource sharing_ |
## `Crow.Coding` namespace

| class | description |
| --- | --- |
| [`ParserException`](Crow.Coding.ParserException) | __ |
## `Crow.Gradient` namespace

| class | description |
| --- | --- |
| [`ColorStop`](Crow.Gradient.ColorStop) | __ |
## `Crow.IML2` namespace

| class | description |
| --- | --- |
| [`Reader`](Crow.IML2.Reader) | __ |
## `Crow.IML` namespace

| class | description |
| --- | --- |
| [`BindingDefinition`](Crow.IML.BindingDefinition) | _store binding source and target addresses and member names_ |
| [`BindingMember`](Crow.IML.BindingMember) | _Binding expression parser._ |
| [`CompilerServices`](Crow.IML.CompilerServices) | __ |
| [`DataSourceBinding`](Crow.IML.DataSourceBinding) | __ |
| [`EventBinding`](Crow.IML.EventBinding) | __ |
| [`IMLContext`](Crow.IML.IMLContext) | _Context while parsing IML, this will store what's needed only while parsing and not during instancing_ |
| [`Instantiator`](Crow.IML.Instantiator) | _Reflexion being very slow, the settings of the starting values for widgets are set by a dynamic method. This method is created on the first instacing and is recalled for further widget instancing._ |
| [`InstantiatorException`](Crow.IML.InstantiatorException) | __ |
| [`NamedNodeAddress`](Crow.IML.NamedNodeAddress) | __ |
| [`NodeAddress`](Crow.IML.NodeAddress) | _Node address is a list of nodes from root to leaf defining a unique node_ |
| [`NodeStack`](Crow.IML.NodeStack) | __ |
## `Crow.XCursorFile` namespace

| class | description |
| --- | --- |
| [`toc`](Crow.XCursorFile.toc) | __ |
## `Rsvg` namespace

| class | description |
| --- | --- |
| [`Global`](Rsvg.Global) | __ |
| [`Handle`](Rsvg.Handle) | __ |
## `vkvg` namespace

| class | description |
| --- | --- |
| [`Context`](vkvg.Context) | __ |
| [`Device`](vkvg.Device) | __ |
| [`NativeMethods`](vkvg.NativeMethods) | __ |
| [`Pattern`](vkvg.Pattern) | __ |
| [`Surface`](vkvg.Surface) | __ |
| [`TextRun`](vkvg.TextRun) | __ |
