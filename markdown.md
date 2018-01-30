# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`namespace `[`Crow`](#namespaceCrow) | 
`namespace `[`Crow::IML`](#namespaceCrow_1_1IML) | 
`namespace `[`Crow::IML2`](#namespaceCrow_1_1IML2) | 
`namespace `[`go`](#namespacego) | 
`class `[`Crow::Gradient::ColorStop`](#classCrow_1_1Gradient_1_1ColorStop) | 
`class `[`Crow::XCursorFile::toc`](#classCrow_1_1XCursorFile_1_1toc) | 

# namespace `Crow` {#namespaceCrow}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`enum `[`Orientation`](#namespaceCrow_1abcdcfd0cfe1c60b04a516e65cd6fe573)            | 
`enum `[`Alignment`](#namespaceCrow_1afb3f227b2ed0b96c86ed0e4fa9ad2e57)            | 
`enum `[`HorizontalAlignment`](#namespaceCrow_1a95b7e1c8192ae0fed330595e892d1d27)            | 
`enum `[`VerticalAlignment`](#namespaceCrow_1a5ecd2df5ed47c782351ba3a2f2d2c28f)            | 
`enum `[`FontStyle`](#namespaceCrow_1a43a73666309330ff4318344490b3533b)            | 
`enum `[`BorderStyle`](#namespaceCrow_1a5d70eee73ab74019f3ed26a258bf00c8)            | 
`enum `[`Buttons`](#namespaceCrow_1ae42baf5cf6f85febb406768af6bde23a)            | Enumerates available buttons for a `GamePad` device.
`enum `[`ButtonState`](#namespaceCrow_1a7d5aa2b697ca19b3d5a60845484051a0)            | Enumerates possible mouse button states.
`enum `[`Key`](#namespaceCrow_1a7845aa9377a91305ec2ae50b8a1ea3a3)            | The available keyboard keys.
`enum `[`KeyModifiers`](#namespaceCrow_1a1ee4f75e44389de61da8f985ff2753b9)            | Enumerates modifier keys.
`enum `[`MouseButton`](#namespaceCrow_1ab75a6ce3788c6add50600d6b392b0bb4)            | Enumerates all possible mouse buttons.
`enum `[`LayoutingType`](#namespaceCrow_1aeebb8609891924c39f797e0c23059a6b)            | 
`enum `[`Unit`](#namespaceCrow_1ae726619236e6699864a1846573135c15)            | Measurement unit
`public delegate object `[`InstanciatorInvoker`](#namespaceCrow_1acaf11d18d508416d952a5f4d50c8f5d7)`(`[`Interface`](#classCrow_1_1Interface)` iface)`            | 
`public delegate bool `[`BooleanTestOnInstance`](#namespaceCrow_1a08839bb13804f21311f5645c46dcb286)`(object instance)`            | Test func on data, return yes if there's children
`class `[`Crow::AnalogMeter`](#classCrow_1_1AnalogMeter) | 
`class `[`Crow::BindingMember`](#classCrow_1_1BindingMember) | Expression token, a variable, a string constant or a parsable constant (having a static Parse method) '../' => 1 level up in graphic tree './' or '/' => template root level '.Name1.Name2' current level properties 'name.prop' named descendant in graphic tree, search with 'FindByName' method of GraphicObject
`class `[`Crow::BmpPicture`](#classCrow_1_1BmpPicture) | 
`class `[`Crow::Border`](#classCrow_1_1Border) | 
`class `[`Crow::BubblingMouseButtonEventArg`](#classCrow_1_1BubblingMouseButtonEventArg) | 
`class `[`Crow::Button`](#classCrow_1_1Button) | 
`class `[`Crow::CheckBox`](#classCrow_1_1CheckBox) | 
`class `[`Crow::ColorPicker`](#classCrow_1_1ColorPicker) | 
`class `[`Crow::ColorSelector`](#classCrow_1_1ColorSelector) | 
`class `[`Crow::ComboBox`](#classCrow_1_1ComboBox) | 
`class `[`Crow::Command`](#classCrow_1_1Command) | 
`class `[`Crow::CompilerServices`](#classCrow_1_1CompilerServices) | 
`class `[`Crow::ConfigItem`](#classCrow_1_1ConfigItem) | 
`class `[`Crow::Configuration`](#classCrow_1_1Configuration) | Application wide Configuration utility
`class `[`Crow::Container`](#classCrow_1_1Container) | 
`class `[`Crow::CrowThread`](#classCrow_1_1CrowThread) | Thread monitored by current interface with Finished event when state==Stopped
`class `[`Crow::DataSourceChangeEventArgs`](#classCrow_1_1DataSourceChangeEventArgs) | 
`class `[`Crow::DirectoryView`](#classCrow_1_1DirectoryView) | 
`class `[`Crow::DynAttribute`](#classCrow_1_1DynAttribute) | 
`class `[`Crow::Expandable`](#classCrow_1_1Expandable) | 
`class `[`Crow::ExtensionsMethods`](#classCrow_1_1ExtensionsMethods) | 
`class `[`Crow::FileDialog`](#classCrow_1_1FileDialog) | 
`class `[`Crow::Fill`](#classCrow_1_1Fill) | 
`class `[`Crow::Font`](#classCrow_1_1Font) | 
`class `[`Crow::GenericStack`](#classCrow_1_1GenericStack) | 
`class `[`Crow::Gradient`](#classCrow_1_1Gradient) | 
`class `[`Crow::GraduatedSlider`](#classCrow_1_1GraduatedSlider) | 
`class `[`Crow::GraphicObject`](#classCrow_1_1GraphicObject) | 
`class `[`Crow::Grid`](#classCrow_1_1Grid) | Simple grid container Allow symetric placement of children on a grid, excedental child (above grid sizing) are ignored and invisible child keep their place in the grid
`class `[`Crow::Group`](#classCrow_1_1Group) | 
`class `[`Crow::GroupBox`](#classCrow_1_1GroupBox) | 
`class `[`Crow::HorizontalStack`](#classCrow_1_1HorizontalStack) | 
`class `[`Crow::HueSelector`](#classCrow_1_1HueSelector) | 
`class `[`Crow::Image`](#classCrow_1_1Image) | 
`class `[`Crow::Instantiator`](#classCrow_1_1Instantiator) | Reflexion being very slow, the settings of the starting values for widgets are set by a dynamic method. This method is created on the first instacing and is recalled for further widget instancing. It include
`class `[`Crow::Interface`](#classCrow_1_1Interface) | The [Interface](#classCrow_1_1Interface) Class is the top container of the application. It provides the Dirty bitmap and zone of the interface to be drawn on screen
`class `[`Crow::ItemTemplate`](#classCrow_1_1ItemTemplate) | Derived from [Instantiator](#classCrow_1_1Instantiator) with sub data fetching facilities for hierarchical data access.
`class `[`Crow::KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs) | Defines the event data for KeyboardDevice events.
`class `[`Crow::KeyPressEventArgs`](#classCrow_1_1KeyPressEventArgs) | Defines the event arguments for KeyPress events. Instances of this class are cached: [KeyPressEventArgs](#classCrow_1_1KeyPressEventArgs) should only be used inside the relevant event, unless manually cloned.
`class `[`Crow::Label`](#classCrow_1_1Label) | 
`class `[`Crow::LayoutingEventArgs`](#classCrow_1_1LayoutingEventArgs) | 
`class `[`Crow::LayoutingQueue`](#classCrow_1_1LayoutingQueue) | 
`class `[`Crow::ListBox`](#classCrow_1_1ListBox) | 
`class `[`Crow::LQIList`](#classCrow_1_1LQIList) | 
`class `[`Crow::Menu`](#classCrow_1_1Menu) | 
`class `[`Crow::MenuItem`](#classCrow_1_1MenuItem) | 
`class `[`Crow::MessageBox`](#classCrow_1_1MessageBox) | 
`class `[`Crow::MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs) | Defines the event data for MouseDevice.ButtonDown and MouseDevice.ButtonUp events.
`class `[`Crow::MouseCursorChangedEventArgs`](#classCrow_1_1MouseCursorChangedEventArgs) | 
`class `[`Crow::MouseEventArgs`](#classCrow_1_1MouseEventArgs) | Defines the event data for MouseDevice events.
`class `[`Crow::MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs) | Defines the event data for MouseDevice.Move events.
`class `[`Crow::MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs) | Defines the event data for MouseDevice.WheelChanged events.
`class `[`Crow::NumericControl`](#classCrow_1_1NumericControl) | 
`class `[`Crow::PerformanceMeasure`](#classCrow_1_1PerformanceMeasure) | 
`class `[`Crow::Picture`](#classCrow_1_1Picture) | 
`class `[`Crow::Popper`](#classCrow_1_1Popper) | 
`class `[`Crow::PrivateContainer`](#classCrow_1_1PrivateContainer) | Implement drawing and layouting for a single child, but does not implement IXmlSerialisation to allow reuse of container behaviour for widgets that have other xml hierarchy: example TemplatedControl may have 3 children (template,templateItem,content) but behave exactely as a container for layouting and drawing
`class `[`Crow::ProgressBar`](#classCrow_1_1ProgressBar) | 
`class `[`Crow::RadioButton`](#classCrow_1_1RadioButton) | 
`class `[`Crow::ReflexionExtensions`](#classCrow_1_1ReflexionExtensions) | 
`class `[`Crow::SaturationValueSelector`](#classCrow_1_1SaturationValueSelector) | 
`class `[`Crow::ScrollBar`](#classCrow_1_1ScrollBar) | 
`class `[`Crow::Scroller`](#classCrow_1_1Scroller) | 
`class `[`Crow::ScrollingEventArgs`](#classCrow_1_1ScrollingEventArgs) | 
`class `[`Crow::ScrollingObject`](#classCrow_1_1ScrollingObject) | 
`class `[`Crow::ScrollingTextBox`](#classCrow_1_1ScrollingTextBox) | Scrolling text box optimized for monospace fonts, for coding
`class `[`Crow::SelectionChangeEventArgs`](#classCrow_1_1SelectionChangeEventArgs) | 
`class `[`Crow::Slider`](#classCrow_1_1Slider) | 
`class `[`Crow::SolidColor`](#classCrow_1_1SolidColor) | 
`class `[`Crow::Spinner`](#classCrow_1_1Spinner) | 
`class `[`Crow::Splitter`](#classCrow_1_1Splitter) | 
`class `[`Crow::Style`](#classCrow_1_1Style) | 
`class `[`Crow::StyleReader`](#classCrow_1_1StyleReader) | 
`class `[`Crow::SvgPicture`](#classCrow_1_1SvgPicture) | 
`class `[`Crow::TabItem`](#classCrow_1_1TabItem) | 
`class `[`Crow::TabView`](#classCrow_1_1TabView) | 
`class `[`Crow::TemplatedContainer`](#classCrow_1_1TemplatedContainer) | 
`class `[`Crow::TemplatedControl`](#classCrow_1_1TemplatedControl) | 
`class `[`Crow::TemplatedGroup`](#classCrow_1_1TemplatedGroup) | 
`class `[`Crow::TextBox`](#classCrow_1_1TextBox) | 
`class `[`Crow::TextChangeEventArgs`](#classCrow_1_1TextChangeEventArgs) | 
`class `[`Crow::TextRun`](#classCrow_1_1TextRun) | 
`class `[`Crow::TreeView`](#classCrow_1_1TreeView) | 
`class `[`Crow::Trend`](#classCrow_1_1Trend) | 
`class `[`Crow::ValueChangeEventArgs`](#classCrow_1_1ValueChangeEventArgs) | 
`class `[`Crow::VerticalStack`](#classCrow_1_1VerticalStack) | 
`class `[`Crow::Window`](#classCrow_1_1Window) | 
`class `[`Crow::Wrapper`](#classCrow_1_1Wrapper) | 
`class `[`Crow::XCursor`](#classCrow_1_1XCursor) | 
`class `[`Crow::XCursorFile`](#classCrow_1_1XCursorFile) | 
`struct `[`Crow::Color`](#structCrow_1_1Color) | Universal [Color](#structCrow_1_1Color) structure
`struct `[`Crow::KeyboardState`](#structCrow_1_1KeyboardState) | Encapsulates the state of a Keyboard device.
`struct `[`Crow::LayoutingQueueItem`](#structCrow_1_1LayoutingQueueItem) | Element class of the LayoutingQueue
`struct `[`Crow::Measure`](#structCrow_1_1Measure) | [Measure](#structCrow_1_1Measure) class allow proportional sizes as well as stretched and fit on content.
`struct `[`Crow::MouseScroll`](#structCrow_1_1MouseScroll) | Represents the state of a mouse wheel.
`struct `[`Crow::MouseState`](#structCrow_1_1MouseState) | Encapsulates the state of a mouse device.
`struct `[`Crow::Point`](#structCrow_1_1Point) | 
`struct `[`Crow::Rectangle`](#structCrow_1_1Rectangle) | 
`struct `[`Crow::Size`](#structCrow_1_1Size) | 

## Members

#### `enum `[`Orientation`](#namespaceCrow_1abcdcfd0cfe1c60b04a516e65cd6fe573) {#namespaceCrow_1abcdcfd0cfe1c60b04a516e65cd6fe573}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Horizontal            | 
Vertical            | 

#### `enum `[`Alignment`](#namespaceCrow_1afb3f227b2ed0b96c86ed0e4fa9ad2e57) {#namespaceCrow_1afb3f227b2ed0b96c86ed0e4fa9ad2e57}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Top            | 
Left            | 
TopLeft            | 
Right            | 
TopRight            | 
Bottom            | 
BottomLeft            | 
BottomRight            | 
Center            | 

#### `enum `[`HorizontalAlignment`](#namespaceCrow_1a95b7e1c8192ae0fed330595e892d1d27) {#namespaceCrow_1a95b7e1c8192ae0fed330595e892d1d27}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Left            | 
Right            | 
Center            | 

#### `enum `[`VerticalAlignment`](#namespaceCrow_1a5ecd2df5ed47c782351ba3a2f2d2c28f) {#namespaceCrow_1a5ecd2df5ed47c782351ba3a2f2d2c28f}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Top            | 
Bottom            | 
Center            | 

#### `enum `[`FontStyle`](#namespaceCrow_1a43a73666309330ff4318344490b3533b) {#namespaceCrow_1a43a73666309330ff4318344490b3533b}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Normal            | 
Bold            | 
Italic            | 
Underlined            | 

#### `enum `[`BorderStyle`](#namespaceCrow_1a5d70eee73ab74019f3ed26a258bf00c8) {#namespaceCrow_1a5d70eee73ab74019f3ed26a258bf00c8}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Normal            | 
Raised            | 
Sunken            | 

#### `enum `[`Buttons`](#namespaceCrow_1ae42baf5cf6f85febb406768af6bde23a) {#namespaceCrow_1ae42baf5cf6f85febb406768af6bde23a}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
DPadUp            | DPad up direction button
DPadDown            | DPad down direction button
DPadLeft            | DPad left direction button
DPadRight            | DPad right direction button
Start            | Start button
Back            | Back button
LeftStick            | Left stick button
RightStick            | Right stick button
LeftShoulder            | Left shoulder button
RightShoulder            | Right shoulder button
Home            | Home button
BigButton            | Home button
A            | A button
B            | B button
X            | X button
Y            | Y button
LeftThumbstickLeft            | Left thumbstick left direction button
RightTrigger            | Right trigger button
LeftTrigger            | Left trigger button
RightThumbstickUp            | Right thumbstick up direction button
RightThumbstickDown            | Right thumbstick down direction button
RightThumbstickRight            | Right stick right direction button
RightThumbstickLeft            | Right stick left direction button
LeftThumbstickUp            | Left stick up direction button
LeftThumbstickDown            | Left stick down direction button
LeftThumbstickRight            | Left stick right direction button

Enumerates available buttons for a `GamePad` device.

#### `enum `[`ButtonState`](#namespaceCrow_1a7d5aa2b697ca19b3d5a60845484051a0) {#namespaceCrow_1a7d5aa2b697ca19b3d5a60845484051a0}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Released            | Indicates that a mouse button is released.
Pressed            | Indicates that a mouse button is pressed.

Enumerates possible mouse button states.

#### `enum `[`Key`](#namespaceCrow_1a7845aa9377a91305ec2ae50b8a1ea3a3) {#namespaceCrow_1a7845aa9377a91305ec2ae50b8a1ea3a3}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Unknown            | A key outside the known keys.
ShiftLeft            | The left shift key.
LShift            | The left shift key (equivalent to ShiftLeft).
ShiftRight            | The right shift key.
RShift            | The right shift key (equivalent to ShiftRight).
ControlLeft            | The left control key.
LControl            | The left control key (equivalent to ControlLeft).
ControlRight            | The right control key.
RControl            | The right control key (equivalent to ControlRight).
AltLeft            | The left alt key.
LAlt            | The left alt key (equivalent to AltLeft.
AltRight            | The right alt key.
RAlt            | The right alt key (equivalent to AltRight).
WinLeft            | The left win key.
LWin            | The left win key (equivalent to WinLeft).
WinRight            | The right win key.
RWin            | The right win key (equivalent to WinRight).
Menu            | The menu key.
F1            | The F1 key.
F2            | The F2 key.
F3            | The F3 key.
F4            | The F4 key.
F5            | The F5 key.
F6            | The F6 key.
F7            | The F7 key.
F8            | The F8 key.
F9            | The F9 key.
F10            | The F10 key.
F11            | The F11 key.
F12            | The F12 key.
F13            | The F13 key.
F14            | The F14 key.
F15            | The F15 key.
F16            | The F16 key.
F17            | The F17 key.
F18            | The F18 key.
F19            | The F19 key.
F20            | The F20 key.
F21            | The F21 key.
F22            | The F22 key.
F23            | The F23 key.
F24            | The F24 key.
F25            | The F25 key.
F26            | The F26 key.
F27            | The F27 key.
F28            | The F28 key.
F29            | The F29 key.
F30            | The F30 key.
F31            | The F31 key.
F32            | The F32 key.
F33            | The F33 key.
F34            | The F34 key.
F35            | The F35 key.
Up            | The up arrow key.
Down            | The down arrow key.
Left            | The left arrow key.
Right            | The right arrow key.
Enter            | The enter key.
Escape            | The escape key.
Space            | The space key.
Tab            | The tab key.
BackSpace            | The backspace key.
Back            | The backspace key (equivalent to BackSpace).
Insert            | The insert key.
Delete            | The delete key.
PageUp            | The page up key.
PageDown            | The page down key.
Home            | The home key.
End            | The end key.
CapsLock            | The caps lock key.
ScrollLock            | The scroll lock key.
PrintScreen            | The print screen key.
Pause            | The pause key.
NumLock            | The num lock key.
Clear            | The clear key (Keypad5 with NumLock disabled, on typical keyboards).
Sleep            | The sleep key.
Keypad0            | The keypad 0 key.
Keypad1            | The keypad 1 key.
Keypad2            | The keypad 2 key.
Keypad3            | The keypad 3 key.
Keypad4            | The keypad 4 key.
Keypad5            | The keypad 5 key.
Keypad6            | The keypad 6 key.
Keypad7            | The keypad 7 key.
Keypad8            | The keypad 8 key.
Keypad9            | The keypad 9 key.
KeypadDivide            | The keypad divide key.
KeypadMultiply            | The keypad multiply key.
KeypadSubtract            | The keypad subtract key.
KeypadMinus            | The keypad minus key (equivalent to KeypadSubtract).
KeypadAdd            | The keypad add key.
KeypadPlus            | The keypad plus key (equivalent to KeypadAdd).
KeypadDecimal            | The keypad decimal key.
KeypadPeriod            | The keypad period key (equivalent to KeypadDecimal).
KeypadEnter            | The keypad enter key.
A            | The A key.
B            | The B key.
C            | The C key.
D            | The D key.
E            | The E key.
F            | The F key.
G            | The G key.
H            | The H key.
I            | The I key.
J            | The J key.
K            | The K key.
L            | The L key.
M            | The M key.
N            | The N key.
O            | The O key.
P            | The P key.
Q            | The Q key.
R            | The R key.
S            | The S key.
T            | The T key.
U            | The U key.
V            | The V key.
W            | The W key.
X            | The X key.
Y            | The Y key.
Z            | The Z key.
Number0            | The number 0 key.
Number1            | The number 1 key.
Number2            | The number 2 key.
Number3            | The number 3 key.
Number4            | The number 4 key.
Number5            | The number 5 key.
Number6            | The number 6 key.
Number7            | The number 7 key.
Number8            | The number 8 key.
Number9            | The number 9 key.
Tilde            | The tilde key.
Grave            | The grave key (equivaent to Tilde).
Minus            | The minus key.
Plus            | The plus key.
BracketLeft            | The left bracket key.
LBracket            | The left bracket key (equivalent to BracketLeft).
BracketRight            | The right bracket key.
RBracket            | The right bracket key (equivalent to BracketRight).
Semicolon            | The semicolon key.
Quote            | The quote key.
Comma            | The comma key.
Period            | The period key.
Slash            | The slash key.
BackSlash            | The backslash key.
NonUSBackSlash            | The secondary backslash key.
LastKey            | Indicates the last available keyboard key.

The available keyboard keys.

#### `enum `[`KeyModifiers`](#namespaceCrow_1a1ee4f75e44389de61da8f985ff2753b9) {#namespaceCrow_1a1ee4f75e44389de61da8f985ff2753b9}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
None            | 
Alt            | The alt key modifier (option on Mac).
Control            | The control key modifier.
Shift            | The shift key modifier.
AltGr            | The shift key modifier.

Enumerates modifier keys.

#### `enum `[`MouseButton`](#namespaceCrow_1ab75a6ce3788c6add50600d6b392b0bb4) {#namespaceCrow_1ab75a6ce3788c6add50600d6b392b0bb4}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Left            | The left mouse button.
Middle            | The middle mouse button.
Right            | The right mouse button.
Button1            | The first extra mouse button.
Button2            | The second extra mouse button.
Button3            | The third extra mouse button.
Button4            | The fourth extra mouse button.
Button5            | The fifth extra mouse button.
Button6            | The sixth extra mouse button.
Button7            | The seventh extra mouse button.
Button8            | The eigth extra mouse button.
Button9            | The ninth extra mouse button.
LastButton            | Indicates the last available mouse button.

Enumerates all possible mouse buttons.

#### `enum `[`LayoutingType`](#namespaceCrow_1aeebb8609891924c39f797e0c23059a6b) {#namespaceCrow_1aeebb8609891924c39f797e0c23059a6b}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
None            | 
X            | 
Y            | 
Positioning            | 
Width            | 
Height            | 
Sizing            | 
ArrangeChildren            | 
All            | 

#### `enum `[`Unit`](#namespaceCrow_1ae726619236e6699864a1846573135c15) {#namespaceCrow_1ae726619236e6699864a1846573135c15}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
Pixel            | 
Percent            | 
Inherit            | 

Measurement unit

#### `public delegate object `[`InstanciatorInvoker`](#namespaceCrow_1acaf11d18d508416d952a5f4d50c8f5d7)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#namespaceCrow_1acaf11d18d508416d952a5f4d50c8f5d7}

#### `public delegate bool `[`BooleanTestOnInstance`](#namespaceCrow_1a08839bb13804f21311f5645c46dcb286)`(object instance)` {#namespaceCrow_1a08839bb13804f21311f5645c46dcb286}

Test func on data, return yes if there's children

# class `Crow::AnalogMeter` {#classCrow_1_1AnalogMeter}

```
class Crow::AnalogMeter
  : public Crow.NumericControl
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`AnalogMeter`](#classCrow_1_1AnalogMeter_1a0a5aee16dc877240f4285faad9fe352f)`()` | 
`public inline  `[`AnalogMeter`](#classCrow_1_1AnalogMeter_1a56476a0a08f289c0ab4625f8000b05d8)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1AnalogMeter_1a2caf9bc152ae0fd0728a55f89b7abb80)`(Context gr)` | 

## Members

#### `public inline  `[`AnalogMeter`](#classCrow_1_1AnalogMeter_1a0a5aee16dc877240f4285faad9fe352f)`()` {#classCrow_1_1AnalogMeter_1a0a5aee16dc877240f4285faad9fe352f}

#### `public inline  `[`AnalogMeter`](#classCrow_1_1AnalogMeter_1a56476a0a08f289c0ab4625f8000b05d8)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1AnalogMeter_1a56476a0a08f289c0ab4625f8000b05d8}

#### `protected inline override void `[`onDraw`](#classCrow_1_1AnalogMeter_1a2caf9bc152ae0fd0728a55f89b7abb80)`(Context gr)` {#classCrow_1_1AnalogMeter_1a2caf9bc152ae0fd0728a55f89b7abb80}

# class `Crow::BindingMember` {#classCrow_1_1BindingMember}

Expression token, a variable, a string constant or a parsable constant (having a static Parse method) '../' => 1 level up in graphic tree './' or '/' => template root level '.Name1.Name2' current level properties 'name.prop' named descendant in graphic tree, search with 'FindByName' method of GraphicObject

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool `[`IsStringConstant`](#classCrow_1_1BindingMember_1ab8c5f0fabecd1c0de330d6f06cfae75f) | true if expression was enclosed in '
`public int `[`LevelsUp`](#classCrow_1_1BindingMember_1a16882fe3bf2acb6fd3c1535a953a1d8b) | Nb level to go up, '-1' for template root
`public string [] `[`Tokens`](#classCrow_1_1BindingMember_1a1499b5dcf05f6eaaac4fb521971fe09c) | Remaining string after '/' split, splitted on '.'
`public inline  `[`BindingMember`](#classCrow_1_1BindingMember_1a667faea336620845897b4f7095814007)`()` | 
`public inline  `[`BindingMember`](#classCrow_1_1BindingMember_1a2d29d2422c4375539b45f8f2a4421424)`(string expression)` | 
`public inline void `[`emitGetTarget`](#classCrow_1_1BindingMember_1ab269b5c274faaee67f101395202b64ea)`(ILGenerator il,System.Reflection.Emit.Label cancel)` | 
`public inline void `[`emitGetProperty`](#classCrow_1_1BindingMember_1aa6cf34a79b450068ad15aea9d8dbfb21)`(ILGenerator il,System.Reflection.Emit.Label cancel)` | 
`public inline void `[`emitSetProperty`](#classCrow_1_1BindingMember_1affd608adbe29a42f3e6b2bcc8df636e9)`(ILGenerator il)` | 

## Members

#### `public bool `[`IsStringConstant`](#classCrow_1_1BindingMember_1ab8c5f0fabecd1c0de330d6f06cfae75f) {#classCrow_1_1BindingMember_1ab8c5f0fabecd1c0de330d6f06cfae75f}

true if expression was enclosed in '

#### `public int `[`LevelsUp`](#classCrow_1_1BindingMember_1a16882fe3bf2acb6fd3c1535a953a1d8b) {#classCrow_1_1BindingMember_1a16882fe3bf2acb6fd3c1535a953a1d8b}

Nb level to go up, '-1' for template root

#### `public string [] `[`Tokens`](#classCrow_1_1BindingMember_1a1499b5dcf05f6eaaac4fb521971fe09c) {#classCrow_1_1BindingMember_1a1499b5dcf05f6eaaac4fb521971fe09c}

Remaining string after '/' split, splitted on '.'

#### `public inline  `[`BindingMember`](#classCrow_1_1BindingMember_1a667faea336620845897b4f7095814007)`()` {#classCrow_1_1BindingMember_1a667faea336620845897b4f7095814007}

#### `public inline  `[`BindingMember`](#classCrow_1_1BindingMember_1a2d29d2422c4375539b45f8f2a4421424)`(string expression)` {#classCrow_1_1BindingMember_1a2d29d2422c4375539b45f8f2a4421424}

#### `public inline void `[`emitGetTarget`](#classCrow_1_1BindingMember_1ab269b5c274faaee67f101395202b64ea)`(ILGenerator il,System.Reflection.Emit.Label cancel)` {#classCrow_1_1BindingMember_1ab269b5c274faaee67f101395202b64ea}

#### `public inline void `[`emitGetProperty`](#classCrow_1_1BindingMember_1aa6cf34a79b450068ad15aea9d8dbfb21)`(ILGenerator il,System.Reflection.Emit.Label cancel)` {#classCrow_1_1BindingMember_1aa6cf34a79b450068ad15aea9d8dbfb21}

#### `public inline void `[`emitSetProperty`](#classCrow_1_1BindingMember_1affd608adbe29a42f3e6b2bcc8df636e9)`(ILGenerator il)` {#classCrow_1_1BindingMember_1affd608adbe29a42f3e6b2bcc8df636e9}

# class `Crow::BmpPicture` {#classCrow_1_1BmpPicture}

```
class Crow::BmpPicture
  : public Crow.Picture
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`BmpPicture`](#classCrow_1_1BmpPicture_1a4e249eee15c1c7ddcd532ed90c43bf37)`()` | 
`public inline  `[`BmpPicture`](#classCrow_1_1BmpPicture_1ab540a037228cbe46aff29b4b73a30c56)`(string path)` | 
`public inline override void `[`SetAsSource`](#classCrow_1_1BmpPicture_1af6680f7ffbb77114ba6c3de467dcd21a)`(Context ctx,Rectangle bounds) = default` | 
`public inline override void `[`Paint`](#classCrow_1_1BmpPicture_1af21ee4c01c4162094e5819c6a71c2481)`(Cairo.Context gr,Rectangle rect,string subPart)` | 
`protected inline override void `[`loadFromStream`](#classCrow_1_1BmpPicture_1a321e86bb26be65b05c3488883f824541)`(Stream stream)` | 

## Members

#### `public inline  `[`BmpPicture`](#classCrow_1_1BmpPicture_1a4e249eee15c1c7ddcd532ed90c43bf37)`()` {#classCrow_1_1BmpPicture_1a4e249eee15c1c7ddcd532ed90c43bf37}

#### `public inline  `[`BmpPicture`](#classCrow_1_1BmpPicture_1ab540a037228cbe46aff29b4b73a30c56)`(string path)` {#classCrow_1_1BmpPicture_1ab540a037228cbe46aff29b4b73a30c56}

#### `public inline override void `[`SetAsSource`](#classCrow_1_1BmpPicture_1af6680f7ffbb77114ba6c3de467dcd21a)`(Context ctx,Rectangle bounds) = default` {#classCrow_1_1BmpPicture_1af6680f7ffbb77114ba6c3de467dcd21a}

#### `public inline override void `[`Paint`](#classCrow_1_1BmpPicture_1af21ee4c01c4162094e5819c6a71c2481)`(Cairo.Context gr,Rectangle rect,string subPart)` {#classCrow_1_1BmpPicture_1af21ee4c01c4162094e5819c6a71c2481}

#### `protected inline override void `[`loadFromStream`](#classCrow_1_1BmpPicture_1a321e86bb26be65b05c3488883f824541)`(Stream stream)` {#classCrow_1_1BmpPicture_1a321e86bb26be65b05c3488883f824541}

# class `Crow::Border` {#classCrow_1_1Border}

```
class Crow::Border
  : public Crow.Container
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Border`](#classCrow_1_1Border_1a8d0ee111dd2554a7f6cbf4faa7ca614c)`()` | 
`public inline  `[`Border`](#classCrow_1_1Border_1a551476770b961f3de52ebfbc0a9a7c40)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`protected inline override int `[`measureRawSize`](#classCrow_1_1Border_1a7384d3849862aa2fb2f0f5a7d4645c6d)`(LayoutingType lt)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1Border_1a4607b54522e9e8d887a861e44852781d)`(Cairo.Context gr)` | 

## Members

#### `public inline  `[`Border`](#classCrow_1_1Border_1a8d0ee111dd2554a7f6cbf4faa7ca614c)`()` {#classCrow_1_1Border_1a8d0ee111dd2554a7f6cbf4faa7ca614c}

#### `public inline  `[`Border`](#classCrow_1_1Border_1a551476770b961f3de52ebfbc0a9a7c40)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Border_1a551476770b961f3de52ebfbc0a9a7c40}

#### `protected inline override int `[`measureRawSize`](#classCrow_1_1Border_1a7384d3849862aa2fb2f0f5a7d4645c6d)`(LayoutingType lt)` {#classCrow_1_1Border_1a7384d3849862aa2fb2f0f5a7d4645c6d}

#### `protected inline override void `[`onDraw`](#classCrow_1_1Border_1a4607b54522e9e8d887a861e44852781d)`(Cairo.Context gr)` {#classCrow_1_1Border_1a4607b54522e9e8d887a861e44852781d}

# class `Crow::BubblingMouseButtonEventArg` {#classCrow_1_1BubblingMouseButtonEventArg}

```
class Crow::BubblingMouseButtonEventArg
  : public Crow.MouseButtonEventArgs
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public GraphicObject `[`Focused`](#classCrow_1_1BubblingMouseButtonEventArg_1a7c8b2edc96d6b7a79dabcb291d382e85) | 
`public inline  `[`BubblingMouseButtonEventArg`](#classCrow_1_1BubblingMouseButtonEventArg_1ad958ed547192d5d24d380cdadfaf2201)`(`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` mbe)` | 

## Members

#### `public GraphicObject `[`Focused`](#classCrow_1_1BubblingMouseButtonEventArg_1a7c8b2edc96d6b7a79dabcb291d382e85) {#classCrow_1_1BubblingMouseButtonEventArg_1a7c8b2edc96d6b7a79dabcb291d382e85}

#### `public inline  `[`BubblingMouseButtonEventArg`](#classCrow_1_1BubblingMouseButtonEventArg_1ad958ed547192d5d24d380cdadfaf2201)`(`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` mbe)` {#classCrow_1_1BubblingMouseButtonEventArg_1ad958ed547192d5d24d380cdadfaf2201}

# class `Crow::Button` {#classCrow_1_1Button}

```
class Crow::Button
  : public Crow.TemplatedContainer
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Button`](#classCrow_1_1Button_1a102490e8de3a85d770e69b0cc90f6a63)`()` | 
`public inline  `[`Button`](#classCrow_1_1Button_1a2cdb710ab0a8997fbe6b1cbec9970df5)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`onMouseDown`](#classCrow_1_1Button_1a9f4581ac19ff1df29946d02949cbe3ea)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline override void `[`onMouseUp`](#classCrow_1_1Button_1a2fd042ea588ef7ced59316ea29467ed1)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`protected inline override void `[`loadTemplate`](#classCrow_1_1Button_1adc4d78654d512d64ca47ca85ec91ea6f)`(GraphicObject template)` | 

## Members

#### `public inline  `[`Button`](#classCrow_1_1Button_1a102490e8de3a85d770e69b0cc90f6a63)`()` {#classCrow_1_1Button_1a102490e8de3a85d770e69b0cc90f6a63}

#### `public inline  `[`Button`](#classCrow_1_1Button_1a2cdb710ab0a8997fbe6b1cbec9970df5)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Button_1a2cdb710ab0a8997fbe6b1cbec9970df5}

#### `public inline override void `[`onMouseDown`](#classCrow_1_1Button_1a9f4581ac19ff1df29946d02949cbe3ea)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1Button_1a9f4581ac19ff1df29946d02949cbe3ea}

#### `public inline override void `[`onMouseUp`](#classCrow_1_1Button_1a2fd042ea588ef7ced59316ea29467ed1)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1Button_1a2fd042ea588ef7ced59316ea29467ed1}

#### `protected inline override void `[`loadTemplate`](#classCrow_1_1Button_1adc4d78654d512d64ca47ca85ec91ea6f)`(GraphicObject template)` {#classCrow_1_1Button_1adc4d78654d512d64ca47ca85ec91ea6f}

# class `Crow::CheckBox` {#classCrow_1_1CheckBox}

```
class Crow::CheckBox
  : public Crow.TemplatedControl
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CheckBox`](#classCrow_1_1CheckBox_1a6e6df8d33f49c5641e3541799a5cf59d)`()` | 
`public inline  `[`CheckBox`](#classCrow_1_1CheckBox_1ac190c7fd0ef738cf27aba21ead8c25b0)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`onMouseClick`](#classCrow_1_1CheckBox_1a40690b7f53ffe7bf6d797ea6e28c5c61)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 

## Members

#### `public inline  `[`CheckBox`](#classCrow_1_1CheckBox_1a6e6df8d33f49c5641e3541799a5cf59d)`()` {#classCrow_1_1CheckBox_1a6e6df8d33f49c5641e3541799a5cf59d}

#### `public inline  `[`CheckBox`](#classCrow_1_1CheckBox_1ac190c7fd0ef738cf27aba21ead8c25b0)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1CheckBox_1ac190c7fd0ef738cf27aba21ead8c25b0}

#### `public inline override void `[`onMouseClick`](#classCrow_1_1CheckBox_1a40690b7f53ffe7bf6d797ea6e28c5c61)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1CheckBox_1a40690b7f53ffe7bf6d797ea6e28c5c61}

# class `Crow::ColorPicker` {#classCrow_1_1ColorPicker}

```
class Crow::ColorPicker
  : public Crow.TemplatedControl
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`ColorPicker`](#classCrow_1_1ColorPicker_1ab1b1844160358a036a8346ffddcd2d49)`()` | 
`public inline  `[`ColorPicker`](#classCrow_1_1ColorPicker_1a3466bef40be62075e45b7e45b4419ba8)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 

## Members

#### `public inline  `[`ColorPicker`](#classCrow_1_1ColorPicker_1ab1b1844160358a036a8346ffddcd2d49)`()` {#classCrow_1_1ColorPicker_1ab1b1844160358a036a8346ffddcd2d49}

#### `public inline  `[`ColorPicker`](#classCrow_1_1ColorPicker_1a3466bef40be62075e45b7e45b4419ba8)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1ColorPicker_1a3466bef40be62075e45b7e45b4419ba8}

# class `Crow::ColorSelector` {#classCrow_1_1ColorSelector}

```
class Crow::ColorSelector
  : public Crow.GraphicObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`ColorSelector`](#classCrow_1_1ColorSelector_1afbf7f2064aabb32b0397c2c21a64e7ce)`()` | 
`public inline  `[`ColorSelector`](#classCrow_1_1ColorSelector_1a65525159fdfb60137bfdedf1b1546749)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`onMouseMove`](#classCrow_1_1ColorSelector_1a46844350bb8e0991a614abf80540fe92)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override void `[`onMouseDown`](#classCrow_1_1ColorSelector_1a78e41fb7a7ce4a122fea30df3c42c939)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`protected Point `[`mousePos`](#classCrow_1_1ColorSelector_1ad437f016204eba2c03f7f34835224821) | 
`protected inline virtual void `[`updateMouseLocalPos`](#classCrow_1_1ColorSelector_1ae9407bb763835cc04367ca223545434b)`(Point mPos)` | 

## Members

#### `public inline  `[`ColorSelector`](#classCrow_1_1ColorSelector_1afbf7f2064aabb32b0397c2c21a64e7ce)`()` {#classCrow_1_1ColorSelector_1afbf7f2064aabb32b0397c2c21a64e7ce}

#### `public inline  `[`ColorSelector`](#classCrow_1_1ColorSelector_1a65525159fdfb60137bfdedf1b1546749)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1ColorSelector_1a65525159fdfb60137bfdedf1b1546749}

#### `public inline override void `[`onMouseMove`](#classCrow_1_1ColorSelector_1a46844350bb8e0991a614abf80540fe92)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1ColorSelector_1a46844350bb8e0991a614abf80540fe92}

#### `public inline override void `[`onMouseDown`](#classCrow_1_1ColorSelector_1a78e41fb7a7ce4a122fea30df3c42c939)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1ColorSelector_1a78e41fb7a7ce4a122fea30df3c42c939}

#### `protected Point `[`mousePos`](#classCrow_1_1ColorSelector_1ad437f016204eba2c03f7f34835224821) {#classCrow_1_1ColorSelector_1ad437f016204eba2c03f7f34835224821}

#### `protected inline virtual void `[`updateMouseLocalPos`](#classCrow_1_1ColorSelector_1ae9407bb763835cc04367ca223545434b)`(Point mPos)` {#classCrow_1_1ColorSelector_1ae9407bb763835cc04367ca223545434b}

# class `Crow::ComboBox` {#classCrow_1_1ComboBox}

```
class Crow::ComboBox
  : public Crow.ListBox
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`ComboBox`](#classCrow_1_1ComboBox_1aca8f46dd18bf34e2cce5654777b9db3f)`()` | 
`public inline  `[`ComboBox`](#classCrow_1_1ComboBox_1a5312fefb3c63635e5fab9a729213eee8)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`OnLayoutChanges`](#classCrow_1_1ComboBox_1ac899051af1c779a2918d74c27ed5955b)`(LayoutingType layoutType)` | 

## Members

#### `public inline  `[`ComboBox`](#classCrow_1_1ComboBox_1aca8f46dd18bf34e2cce5654777b9db3f)`()` {#classCrow_1_1ComboBox_1aca8f46dd18bf34e2cce5654777b9db3f}

#### `public inline  `[`ComboBox`](#classCrow_1_1ComboBox_1a5312fefb3c63635e5fab9a729213eee8)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1ComboBox_1a5312fefb3c63635e5fab9a729213eee8}

#### `public inline override void `[`OnLayoutChanges`](#classCrow_1_1ComboBox_1ac899051af1c779a2918d74c27ed5955b)`(LayoutingType layoutType)` {#classCrow_1_1ComboBox_1ac899051af1c779a2918d74c27ed5955b}

# class `Crow::Command` {#classCrow_1_1Command}

```
class Crow::Command
  : public Crow.IValueChange
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline virtual void `[`NotifyValueChanged`](#classCrow_1_1Command_1acdd6b5d2c0a9d327ab5a940914ad69bb)`(string MemberName,object _value)` | 
`public inline  `[`Command`](#classCrow_1_1Command_1a2bef075cd6bbc235f94473e39c160d28)`(Action _executeAction)` | 
`public inline void `[`Execute`](#classCrow_1_1Command_1aad1972ec73686a753aabaca9de8108b7)`()` | 

## Members

#### `public inline virtual void `[`NotifyValueChanged`](#classCrow_1_1Command_1acdd6b5d2c0a9d327ab5a940914ad69bb)`(string MemberName,object _value)` {#classCrow_1_1Command_1acdd6b5d2c0a9d327ab5a940914ad69bb}

#### `public inline  `[`Command`](#classCrow_1_1Command_1a2bef075cd6bbc235f94473e39c160d28)`(Action _executeAction)` {#classCrow_1_1Command_1a2bef075cd6bbc235f94473e39c160d28}

#### `public inline void `[`Execute`](#classCrow_1_1Command_1aad1972ec73686a753aabaca9de8108b7)`()` {#classCrow_1_1Command_1aad1972ec73686a753aabaca9de8108b7}

# class `Crow::CompilerServices` {#classCrow_1_1CompilerServices}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `Crow::ConfigItem` {#classCrow_1_1ConfigItem}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`ConfigItem`](#classCrow_1_1ConfigItem_1aa2157e2343ce7bdbbe037159274ac7d7)`(object newVal)` | 
`public inline  `[`ConfigItem`](#classCrow_1_1ConfigItem_1abf465550649579541aedd48a0d810c8c)`(string newVal)` | 
`public inline `[`T`](#namespaceCrow_1a7845aa9377a91305ec2ae50b8a1ea3a3ab9ece18c950afbfa6b0fdbfa4ff731d3)` `[`GetValue< T >`](#classCrow_1_1ConfigItem_1a273639b9caa6e85c25f09b20878d76eb)`()` | 
`public inline void `[`Set`](#classCrow_1_1ConfigItem_1a4f55778a12b405fc692e7778895706e2)`(object value)` | 

## Members

#### `public inline  `[`ConfigItem`](#classCrow_1_1ConfigItem_1aa2157e2343ce7bdbbe037159274ac7d7)`(object newVal)` {#classCrow_1_1ConfigItem_1aa2157e2343ce7bdbbe037159274ac7d7}

#### `public inline  `[`ConfigItem`](#classCrow_1_1ConfigItem_1abf465550649579541aedd48a0d810c8c)`(string newVal)` {#classCrow_1_1ConfigItem_1abf465550649579541aedd48a0d810c8c}

#### `public inline `[`T`](#namespaceCrow_1a7845aa9377a91305ec2ae50b8a1ea3a3ab9ece18c950afbfa6b0fdbfa4ff731d3)` `[`GetValue< T >`](#classCrow_1_1ConfigItem_1a273639b9caa6e85c25f09b20878d76eb)`()` {#classCrow_1_1ConfigItem_1a273639b9caa6e85c25f09b20878d76eb}

#### `public inline void `[`Set`](#classCrow_1_1ConfigItem_1a4f55778a12b405fc692e7778895706e2)`(object value)` {#classCrow_1_1ConfigItem_1a4f55778a12b405fc692e7778895706e2}

# class `Crow::Configuration` {#classCrow_1_1Configuration}

Application wide Configuration utility

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `Crow::Container` {#classCrow_1_1Container}

```
class Crow::Container
  : public Crow.PrivateContainer
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Container`](#classCrow_1_1Container_1a0d3527fa0c314e504b3eb414e54537c1)`()` | 
`public inline  `[`Container`](#classCrow_1_1Container_1a1597a5ab9126b87de622d28c582239b4)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline virtual void `[`SetChild`](#classCrow_1_1Container_1ac9b3904c8403f2e3febc066590014c77)`(GraphicObject _child)` | override this to handle specific steps in child addition in derived class, and don't forget to call the base.SetChild

## Members

#### `public inline  `[`Container`](#classCrow_1_1Container_1a0d3527fa0c314e504b3eb414e54537c1)`()` {#classCrow_1_1Container_1a0d3527fa0c314e504b3eb414e54537c1}

#### `public inline  `[`Container`](#classCrow_1_1Container_1a1597a5ab9126b87de622d28c582239b4)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Container_1a1597a5ab9126b87de622d28c582239b4}

#### `public inline virtual void `[`SetChild`](#classCrow_1_1Container_1ac9b3904c8403f2e3febc066590014c77)`(GraphicObject _child)` {#classCrow_1_1Container_1ac9b3904c8403f2e3febc066590014c77}

override this to handle specific steps in child addition in derived class, and don't forget to call the base.SetChild

# class `Crow::CrowThread` {#classCrow_1_1CrowThread}

Thread monitored by current interface with Finished event when state==Stopped

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool `[`cancelRequested`](#classCrow_1_1CrowThread_1a448fb8519678b751bf4c65e6225c8bd0) | 
`public GraphicObject `[`Host`](#classCrow_1_1CrowThread_1ac5ceea4bb808a29f68b545dd82adc198) | 
`public inline  `[`CrowThread`](#classCrow_1_1CrowThread_1a50c95f17225466cd9c562d4efb66f44a)`(GraphicObject host,ThreadStart start)` | 
`public inline void `[`CheckState`](#classCrow_1_1CrowThread_1ad5ac502bc3ec69c41d9f280e52caa5ab)`()` | 
`public inline void `[`Start`](#classCrow_1_1CrowThread_1a01367d65d8b1b93b4cbcd94063658d83)`()` | 
`public inline void `[`Cancel`](#classCrow_1_1CrowThread_1a52a49043c0cd03e101e55251c9b13d5a)`()` | 

## Members

#### `public bool `[`cancelRequested`](#classCrow_1_1CrowThread_1a448fb8519678b751bf4c65e6225c8bd0) {#classCrow_1_1CrowThread_1a448fb8519678b751bf4c65e6225c8bd0}

#### `public GraphicObject `[`Host`](#classCrow_1_1CrowThread_1ac5ceea4bb808a29f68b545dd82adc198) {#classCrow_1_1CrowThread_1ac5ceea4bb808a29f68b545dd82adc198}

#### `public inline  `[`CrowThread`](#classCrow_1_1CrowThread_1a50c95f17225466cd9c562d4efb66f44a)`(GraphicObject host,ThreadStart start)` {#classCrow_1_1CrowThread_1a50c95f17225466cd9c562d4efb66f44a}

#### `public inline void `[`CheckState`](#classCrow_1_1CrowThread_1ad5ac502bc3ec69c41d9f280e52caa5ab)`()` {#classCrow_1_1CrowThread_1ad5ac502bc3ec69c41d9f280e52caa5ab}

#### `public inline void `[`Start`](#classCrow_1_1CrowThread_1a01367d65d8b1b93b4cbcd94063658d83)`()` {#classCrow_1_1CrowThread_1a01367d65d8b1b93b4cbcd94063658d83}

#### `public inline void `[`Cancel`](#classCrow_1_1CrowThread_1a52a49043c0cd03e101e55251c9b13d5a)`()` {#classCrow_1_1CrowThread_1a52a49043c0cd03e101e55251c9b13d5a}

# class `Crow::DataSourceChangeEventArgs` {#classCrow_1_1DataSourceChangeEventArgs}

```
class Crow::DataSourceChangeEventArgs
  : public EventArgs
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public object `[`OldDataSource`](#classCrow_1_1DataSourceChangeEventArgs_1abcaa2d68f9670862775f16b41ae86b2a) | 
`public object `[`NewDataSource`](#classCrow_1_1DataSourceChangeEventArgs_1ad9efbd4bc0df0df929bd4fae84da8a8e) | 
`public inline  `[`DataSourceChangeEventArgs`](#classCrow_1_1DataSourceChangeEventArgs_1a0992e80d9687196b72b2836f4932a06f)`(object oldDataSource,object newDataSource)` | 
`public inline override string `[`ToString`](#classCrow_1_1DataSourceChangeEventArgs_1a2e00eda5add00feecb14911a11d1fd36)`()` | 

## Members

#### `public object `[`OldDataSource`](#classCrow_1_1DataSourceChangeEventArgs_1abcaa2d68f9670862775f16b41ae86b2a) {#classCrow_1_1DataSourceChangeEventArgs_1abcaa2d68f9670862775f16b41ae86b2a}

#### `public object `[`NewDataSource`](#classCrow_1_1DataSourceChangeEventArgs_1ad9efbd4bc0df0df929bd4fae84da8a8e) {#classCrow_1_1DataSourceChangeEventArgs_1ad9efbd4bc0df0df929bd4fae84da8a8e}

#### `public inline  `[`DataSourceChangeEventArgs`](#classCrow_1_1DataSourceChangeEventArgs_1a0992e80d9687196b72b2836f4932a06f)`(object oldDataSource,object newDataSource)` {#classCrow_1_1DataSourceChangeEventArgs_1a0992e80d9687196b72b2836f4932a06f}

#### `public inline override string `[`ToString`](#classCrow_1_1DataSourceChangeEventArgs_1a2e00eda5add00feecb14911a11d1fd36)`()` {#classCrow_1_1DataSourceChangeEventArgs_1a2e00eda5add00feecb14911a11d1fd36}

# class `Crow::DirectoryView` {#classCrow_1_1DirectoryView}

```
class Crow::DirectoryView
  : public Crow.TemplatedControl
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`DirectoryView`](#classCrow_1_1DirectoryView_1ae678678b8e1020b8240b955c8d745060)`()` | 
`public inline  `[`DirectoryView`](#classCrow_1_1DirectoryView_1a14b3e09187321feea842756c706f297e)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline void `[`onSelectedItemChanged`](#classCrow_1_1DirectoryView_1aea7c8f9e24220e6599c2eba0eaaf6843)`(object sender,SelectionChangeEventArgs e)` | 

## Members

#### `public inline  `[`DirectoryView`](#classCrow_1_1DirectoryView_1ae678678b8e1020b8240b955c8d745060)`()` {#classCrow_1_1DirectoryView_1ae678678b8e1020b8240b955c8d745060}

#### `public inline  `[`DirectoryView`](#classCrow_1_1DirectoryView_1a14b3e09187321feea842756c706f297e)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1DirectoryView_1a14b3e09187321feea842756c706f297e}

#### `public inline void `[`onSelectedItemChanged`](#classCrow_1_1DirectoryView_1aea7c8f9e24220e6599c2eba0eaaf6843)`(object sender,SelectionChangeEventArgs e)` {#classCrow_1_1DirectoryView_1aea7c8f9e24220e6599c2eba0eaaf6843}

# class `Crow::DynAttribute` {#classCrow_1_1DynAttribute}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public GraphicObject `[`Source`](#classCrow_1_1DynAttribute_1a0259d737b28aba9aedbe2f28e597e607) | 
`public string `[`MemberName`](#classCrow_1_1DynAttribute_1ac0097f778c13bb4b24cea534fe19e89d) | 
`public String `[`Value`](#classCrow_1_1DynAttribute_1a32cdff782e62d412fa82ce87bc0a1a95) | 

## Members

#### `public GraphicObject `[`Source`](#classCrow_1_1DynAttribute_1a0259d737b28aba9aedbe2f28e597e607) {#classCrow_1_1DynAttribute_1a0259d737b28aba9aedbe2f28e597e607}

#### `public string `[`MemberName`](#classCrow_1_1DynAttribute_1ac0097f778c13bb4b24cea534fe19e89d) {#classCrow_1_1DynAttribute_1ac0097f778c13bb4b24cea534fe19e89d}

#### `public String `[`Value`](#classCrow_1_1DynAttribute_1a32cdff782e62d412fa82ce87bc0a1a95) {#classCrow_1_1DynAttribute_1a32cdff782e62d412fa82ce87bc0a1a95}

# class `Crow::Expandable` {#classCrow_1_1Expandable}

```
class Crow::Expandable
  : public Crow.TemplatedContainer
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`BooleanTestOnInstance`](#namespaceCrow_1a08839bb13804f21311f5645c46dcb286)` `[`GetIsExpandable`](#classCrow_1_1Expandable_1ad5feab438107d35b23d745c90b60e1b1) | 
`public inline  `[`Expandable`](#classCrow_1_1Expandable_1ab9e350ce95ec78b4801545776842f81f)`()` | 
`public inline  `[`Expandable`](#classCrow_1_1Expandable_1aaba2f08ee0b488a234f0bd6856bd087f)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline void `[`onClickForExpand`](#classCrow_1_1Expandable_1a4b64b202d89e34bceda615d4ff087d72)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline virtual void `[`onExpand`](#classCrow_1_1Expandable_1a731561dfd50e33e761d1a5663a9b05c6)`(object sender,EventArgs e)` | 
`public inline virtual void `[`onCollapse`](#classCrow_1_1Expandable_1a8a52bfd000d1583397e7d4072bf694ef)`(object sender,EventArgs e)` | 
`protected inline override void `[`loadTemplate`](#classCrow_1_1Expandable_1a6c199961b1197d93090bcdd4707408af)`(GraphicObject template)` | 

## Members

#### `public `[`BooleanTestOnInstance`](#namespaceCrow_1a08839bb13804f21311f5645c46dcb286)` `[`GetIsExpandable`](#classCrow_1_1Expandable_1ad5feab438107d35b23d745c90b60e1b1) {#classCrow_1_1Expandable_1ad5feab438107d35b23d745c90b60e1b1}

#### `public inline  `[`Expandable`](#classCrow_1_1Expandable_1ab9e350ce95ec78b4801545776842f81f)`()` {#classCrow_1_1Expandable_1ab9e350ce95ec78b4801545776842f81f}

#### `public inline  `[`Expandable`](#classCrow_1_1Expandable_1aaba2f08ee0b488a234f0bd6856bd087f)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Expandable_1aaba2f08ee0b488a234f0bd6856bd087f}

#### `public inline void `[`onClickForExpand`](#classCrow_1_1Expandable_1a4b64b202d89e34bceda615d4ff087d72)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1Expandable_1a4b64b202d89e34bceda615d4ff087d72}

#### `public inline virtual void `[`onExpand`](#classCrow_1_1Expandable_1a731561dfd50e33e761d1a5663a9b05c6)`(object sender,EventArgs e)` {#classCrow_1_1Expandable_1a731561dfd50e33e761d1a5663a9b05c6}

#### `public inline virtual void `[`onCollapse`](#classCrow_1_1Expandable_1a8a52bfd000d1583397e7d4072bf694ef)`(object sender,EventArgs e)` {#classCrow_1_1Expandable_1a8a52bfd000d1583397e7d4072bf694ef}

#### `protected inline override void `[`loadTemplate`](#classCrow_1_1Expandable_1a6c199961b1197d93090bcdd4707408af)`(GraphicObject template)` {#classCrow_1_1Expandable_1a6c199961b1197d93090bcdd4707408af}

# class `Crow::ExtensionsMethods` {#classCrow_1_1ExtensionsMethods}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `Crow::FileDialog` {#classCrow_1_1FileDialog}

```
class Crow::FileDialog
  : public Crow.Window
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`FileDialog`](#classCrow_1_1FileDialog_1a3f7b87ae75603e2aa9f156df2a435a8b)`()` | 
`public inline  `[`FileDialog`](#classCrow_1_1FileDialog_1a43e0948ca993baef5e7427aec29abd0e)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline void `[`onFVSelectedItemChanged`](#classCrow_1_1FileDialog_1a40a981104029835899d8e307e3ec8048)`(object sender,SelectionChangeEventArgs e)` | 
`public inline void `[`onDVSelectedItemChanged`](#classCrow_1_1FileDialog_1aa7ce7b401ad0529a2a07c6fa699b1ec4)`(object sender,SelectionChangeEventArgs e)` | 
`public inline void `[`goUpDirClick`](#classCrow_1_1FileDialog_1a7c4f82073ae17fad6ea274e860e27fce)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 

## Members

#### `public inline  `[`FileDialog`](#classCrow_1_1FileDialog_1a3f7b87ae75603e2aa9f156df2a435a8b)`()` {#classCrow_1_1FileDialog_1a3f7b87ae75603e2aa9f156df2a435a8b}

#### `public inline  `[`FileDialog`](#classCrow_1_1FileDialog_1a43e0948ca993baef5e7427aec29abd0e)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1FileDialog_1a43e0948ca993baef5e7427aec29abd0e}

#### `public inline void `[`onFVSelectedItemChanged`](#classCrow_1_1FileDialog_1a40a981104029835899d8e307e3ec8048)`(object sender,SelectionChangeEventArgs e)` {#classCrow_1_1FileDialog_1a40a981104029835899d8e307e3ec8048}

#### `public inline void `[`onDVSelectedItemChanged`](#classCrow_1_1FileDialog_1aa7ce7b401ad0529a2a07c6fa699b1ec4)`(object sender,SelectionChangeEventArgs e)` {#classCrow_1_1FileDialog_1aa7ce7b401ad0529a2a07c6fa699b1ec4}

#### `public inline void `[`goUpDirClick`](#classCrow_1_1FileDialog_1a7c4f82073ae17fad6ea274e860e27fce)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1FileDialog_1a7c4f82073ae17fad6ea274e860e27fce}

# class `Crow::Fill` {#classCrow_1_1Fill}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public abstract void `[`SetAsSource`](#classCrow_1_1Fill_1a0031c10aaf1fd0c3c1841339d9877b9d)`(Cairo.Context ctx,Rectangle bounds) = default` | 

## Members

#### `public abstract void `[`SetAsSource`](#classCrow_1_1Fill_1a0031c10aaf1fd0c3c1841339d9877b9d)`(Cairo.Context ctx,Rectangle bounds) = default` {#classCrow_1_1Fill_1a0031c10aaf1fd0c3c1841339d9877b9d}

# class `Crow::Font` {#classCrow_1_1Font}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Font`](#classCrow_1_1Font_1afb04e2ddc456c87859b6546e79e3809d)`()` | 
`public inline override string `[`ToString`](#classCrow_1_1Font_1af433b2961408b89f01c106a88dd7b8ea)`()` | 

## Members

#### `public inline  `[`Font`](#classCrow_1_1Font_1afb04e2ddc456c87859b6546e79e3809d)`()` {#classCrow_1_1Font_1afb04e2ddc456c87859b6546e79e3809d}

#### `public inline override string `[`ToString`](#classCrow_1_1Font_1af433b2961408b89f01c106a88dd7b8ea)`()` {#classCrow_1_1Font_1af433b2961408b89f01c106a88dd7b8ea}

# class `Crow::GenericStack` {#classCrow_1_1GenericStack}

```
class Crow::GenericStack
  : public Crow.Group
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`GenericStack`](#classCrow_1_1GenericStack_1afb7602b39c02cfaaa764a0406d452fe3)`()` | 
`public inline  `[`GenericStack`](#classCrow_1_1GenericStack_1ae4182fe96c81c8f922df56295672cd01)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`ChildrenLayoutingConstraints`](#classCrow_1_1GenericStack_1a25358ad9cfe02c4acd09914894e58ad3)`(ref LayoutingType layoutType)` | 
`public inline virtual void `[`ComputeChildrenPositions`](#classCrow_1_1GenericStack_1a2182958a082f865616f175fda7fc23e1)`()` | 
`public inline override bool `[`UpdateLayout`](#classCrow_1_1GenericStack_1af7479ed33f23a13aa009b91122f2501c)`(LayoutingType layoutType)` | 
`public inline override void `[`OnChildLayoutChanges`](#classCrow_1_1GenericStack_1a391d5eb55240bc0714c1776829f75a79)`(object sender,LayoutingEventArgs arg)` | 
`protected inline override int `[`measureRawSize`](#classCrow_1_1GenericStack_1a226986ca8cd47ef300cddfc88ea7bf6c)`(LayoutingType lt)` | 

## Members

#### `public inline  `[`GenericStack`](#classCrow_1_1GenericStack_1afb7602b39c02cfaaa764a0406d452fe3)`()` {#classCrow_1_1GenericStack_1afb7602b39c02cfaaa764a0406d452fe3}

#### `public inline  `[`GenericStack`](#classCrow_1_1GenericStack_1ae4182fe96c81c8f922df56295672cd01)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1GenericStack_1ae4182fe96c81c8f922df56295672cd01}

#### `public inline override void `[`ChildrenLayoutingConstraints`](#classCrow_1_1GenericStack_1a25358ad9cfe02c4acd09914894e58ad3)`(ref LayoutingType layoutType)` {#classCrow_1_1GenericStack_1a25358ad9cfe02c4acd09914894e58ad3}

#### `public inline virtual void `[`ComputeChildrenPositions`](#classCrow_1_1GenericStack_1a2182958a082f865616f175fda7fc23e1)`()` {#classCrow_1_1GenericStack_1a2182958a082f865616f175fda7fc23e1}

#### `public inline override bool `[`UpdateLayout`](#classCrow_1_1GenericStack_1af7479ed33f23a13aa009b91122f2501c)`(LayoutingType layoutType)` {#classCrow_1_1GenericStack_1af7479ed33f23a13aa009b91122f2501c}

#### `public inline override void `[`OnChildLayoutChanges`](#classCrow_1_1GenericStack_1a391d5eb55240bc0714c1776829f75a79)`(object sender,LayoutingEventArgs arg)` {#classCrow_1_1GenericStack_1a391d5eb55240bc0714c1776829f75a79}

#### `protected inline override int `[`measureRawSize`](#classCrow_1_1GenericStack_1a226986ca8cd47ef300cddfc88ea7bf6c)`(LayoutingType lt)` {#classCrow_1_1GenericStack_1a226986ca8cd47ef300cddfc88ea7bf6c}

# class `Crow::Gradient` {#classCrow_1_1Gradient}

```
class Crow::Gradient
  : public Crow.Fill
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Gradient.Type `[`GradientType`](#classCrow_1_1Gradient_1aef3e44dd7831c2fdfa661eb159c024c8) | 
`public List< ColorStop > `[`Stops`](#classCrow_1_1Gradient_1aa5a77ba61fae10b44012f24a84ca5086) | 
`public inline  `[`Gradient`](#classCrow_1_1Gradient_1a69cbcb681ee84d16069006fbbbed73d8)`(Gradient.Type _type)` | 
`public inline override void `[`SetAsSource`](#classCrow_1_1Gradient_1aba2f9bd939db6bf8903843b40d957982)`(Cairo.Context ctx,Rectangle bounds) = default` | 

## Members

#### `public Gradient.Type `[`GradientType`](#classCrow_1_1Gradient_1aef3e44dd7831c2fdfa661eb159c024c8) {#classCrow_1_1Gradient_1aef3e44dd7831c2fdfa661eb159c024c8}

#### `public List< ColorStop > `[`Stops`](#classCrow_1_1Gradient_1aa5a77ba61fae10b44012f24a84ca5086) {#classCrow_1_1Gradient_1aa5a77ba61fae10b44012f24a84ca5086}

#### `public inline  `[`Gradient`](#classCrow_1_1Gradient_1a69cbcb681ee84d16069006fbbbed73d8)`(Gradient.Type _type)` {#classCrow_1_1Gradient_1a69cbcb681ee84d16069006fbbbed73d8}

#### `public inline override void `[`SetAsSource`](#classCrow_1_1Gradient_1aba2f9bd939db6bf8903843b40d957982)`(Cairo.Context ctx,Rectangle bounds) = default` {#classCrow_1_1Gradient_1aba2f9bd939db6bf8903843b40d957982}

# class `Crow::GraduatedSlider` {#classCrow_1_1GraduatedSlider}

```
class Crow::GraduatedSlider
  : public Crow.Slider
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`GraduatedSlider`](#classCrow_1_1GraduatedSlider_1a821d6fed79038e81dd2f32947d819d28)`()` | 
`public inline  `[`GraduatedSlider`](#classCrow_1_1GraduatedSlider_1adedff46edcd25c66bb1623d2b46bb9fd)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`protected inline override void `[`DrawGraduations`](#classCrow_1_1GraduatedSlider_1ab55bdb1964661d049d1a005306fbc7d3)`(Context gr,PointD pStart,PointD pEnd)` | 

## Members

#### `public inline  `[`GraduatedSlider`](#classCrow_1_1GraduatedSlider_1a821d6fed79038e81dd2f32947d819d28)`()` {#classCrow_1_1GraduatedSlider_1a821d6fed79038e81dd2f32947d819d28}

#### `public inline  `[`GraduatedSlider`](#classCrow_1_1GraduatedSlider_1adedff46edcd25c66bb1623d2b46bb9fd)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1GraduatedSlider_1adedff46edcd25c66bb1623d2b46bb9fd}

#### `protected inline override void `[`DrawGraduations`](#classCrow_1_1GraduatedSlider_1ab55bdb1964661d049d1a005306fbc7d3)`(Context gr,PointD pStart,PointD pEnd)` {#classCrow_1_1GraduatedSlider_1ab55bdb1964661d049d1a005306fbc7d3}

# class `Crow::GraphicObject` {#classCrow_1_1GraphicObject}

```
class Crow::GraphicObject
  : public Crow.ILayoutable
  : public Crow.IValueChange
  : public IDisposable
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Interface`](#classCrow_1_1Interface)` `[`CurrentInterface`](#classCrow_1_1GraphicObject_1afcf8966e42ca99ca7476377b3956da06) | 
`public Region `[`Clipping`](#classCrow_1_1GraphicObject_1a27f5b9250af47a2721c8f8374b15da43) | 
`public Rectangle `[`Slot`](#classCrow_1_1GraphicObject_1ab7ba1a7cb1a00fd646cf04e89c3acaed) | Current size and position computed during layouting pass
`public Rectangle `[`LastSlots`](#classCrow_1_1GraphicObject_1a936b720757de4846b576c5075a8519ab) | keep last slot components for each layouting pass to track changes and trigger update of other component accordingly
`public Rectangle `[`LastPaintedSlot`](#classCrow_1_1GraphicObject_1ac381a02518d89641d6e86368ab916923) | keep last slot painted on screen to clear traces if moved or resized TODO: we should ensure the whole parsed widget tree is the last painted version to clear effective oldslot if parents have been moved or resized. IDEA is to add a ScreenCoordinates function that use only lastPaintedSlots
`public bool `[`IsQueueForRedraw`](#classCrow_1_1GraphicObject_1af05dfe602d2a45df8beb12711d633105) | Prevent requeuing multiple times the same widget
`public Surface `[`bmp`](#classCrow_1_1GraphicObject_1af74ea328e18d3192602d5aa98edcdcdf) | drawing Cache, if null, a redraw is done, cached or not
`public bool `[`IsDirty`](#classCrow_1_1GraphicObject_1a18663e6389e766f9de793b2bfd499002) | 
`public inline void `[`Dispose`](#classCrow_1_1GraphicObject_1a5bd0ea0da510b2515842e0f45aeb1648)`()` | 
`public inline virtual void `[`NotifyValueChanged`](#classCrow_1_1GraphicObject_1af54ac04184cfadeda701a6c721595298)`(string MemberName,object _value)` | 
`public inline  `[`GraphicObject`](#classCrow_1_1GraphicObject_1a5dedc200a390431651c38b6ea010ec5e)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline virtual void `[`Initialize`](#classCrow_1_1GraphicObject_1a4cb3ba8ab6abbe33386ea48123ea5088)`()` | Initialize this Graphic object instance by setting style and default values and loading template if required
`public inline virtual Rectangle `[`ContextCoordinates`](#classCrow_1_1GraphicObject_1a11fedd6978280de19c91cf8b77978331)`(Rectangle r)` | 
`public inline virtual Rectangle `[`ScreenCoordinates`](#classCrow_1_1GraphicObject_1aedd4f283c30f0726b4079042c0f5c278)`(Rectangle r)` | 
`public inline virtual Rectangle `[`getSlot`](#classCrow_1_1GraphicObject_1a1d5b324655feb11a99743c010bbb28d1)`()` | 
`public inline virtual void `[`OnDataSourceChanged`](#classCrow_1_1GraphicObject_1acbb9bfb4531ab45beb8c8dfa36ebe7ec)`(object sender,DataSourceChangeEventArgs e)` | 
`public inline void `[`loadDefaultValues`](#classCrow_1_1GraphicObject_1afa71fb5813e3cbcfc13d7076eb66b02a)`()` | Loads the default values from XML attributes default
`public inline virtual GraphicObject `[`FindByName`](#classCrow_1_1GraphicObject_1a3a73b8df148803500044a8c61ed21760)`(string nameToFind)` | 
`public inline virtual bool `[`Contains`](#classCrow_1_1GraphicObject_1a485cf10bb3ff1c0ca8fd3c907f71b499)`(GraphicObject goToFind)` | 
`public inline bool `[`IsOrIsInside`](#classCrow_1_1GraphicObject_1a469cbce5fa77924b89fab9674a183854)`(GraphicObject go)` | return true if this is contained inside go
`public inline virtual void `[`ClippingRegistration`](#classCrow_1_1GraphicObject_1a16214c8a7a4faea869a45e6a7db7207a)`()` | Register old and new slot for clipping
`public inline virtual void `[`RegisterClip`](#classCrow_1_1GraphicObject_1abaa95b66e9eb223a7f13024c2ce4ae60)`(Rectangle clip)` | Add clip rectangle to this.clipping and propagate up to root
`public inline void `[`RegisterForGraphicUpdate`](#classCrow_1_1GraphicObject_1a5e07a6fed9d141cdf3773cd5abdd173e)`()` | Full update, taking care of sizing policy
`public inline void `[`RegisterForRedraw`](#classCrow_1_1GraphicObject_1a0247c7a82c325bd61ca46c81e8eef506)`()` | query an update of the content, a redraw
`public inline virtual void `[`ChildrenLayoutingConstraints`](#classCrow_1_1GraphicObject_1a8b4367826ce84303eb5fe005ee2350e2)`(ref LayoutingType layoutType)` | By default in groups, LayoutingType.ArrangeChildren is reset
`public inline virtual void `[`RegisterForLayouting`](#classCrow_1_1GraphicObject_1a96ee4b3e36cd14429c51a95ff54b3c35)`(LayoutingType layoutType)` | 
`public inline virtual void `[`OnLayoutChanges`](#classCrow_1_1GraphicObject_1a0515e1e249fdd1d061c222b0c62d14df)`(LayoutingType layoutType)` | trigger dependant sizing component update
`public inline virtual bool `[`UpdateLayout`](#classCrow_1_1GraphicObject_1ada0a5bb4e10d40ec41c7962512f08bcc)`(LayoutingType layoutType)` | Update layout component only one at a time, this is where the computation of alignement and size take place. The redrawing will only be triggered if final slot size has changed
`public inline virtual void `[`Paint`](#classCrow_1_1GraphicObject_1ade50d81c1e6f1f45b629479fd5c01f3b)`(ref Context ctx)` | Chained painting routine on the parent context of the actual cached version of the widget
`public inline virtual void `[`onKeyDown`](#classCrow_1_1GraphicObject_1a29c5cbabefb4a869a6c62edcbeed3909)`(object sender,`[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs)` e)` | 
`public inline virtual void `[`onKeyUp`](#classCrow_1_1GraphicObject_1ae1bcb728a7a0b5cefffe9b3aa4e728d8)`(object sender,`[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs)` e)` | 
`public inline virtual void `[`onKeyPress`](#classCrow_1_1GraphicObject_1a16fedc7d4b9da0bb7e9ec23d542879c2)`(object sender,`[`KeyPressEventArgs`](#classCrow_1_1KeyPressEventArgs)` e)` | 
`public inline virtual bool `[`MouseIsIn`](#classCrow_1_1GraphicObject_1a6fb537be0277fa2c1bd6d2153dc9893a)`(Point m)` | 
`public inline virtual void `[`checkHoverWidget`](#classCrow_1_1GraphicObject_1aa2661ee9b820484dee55bbfc3c3f2d1c)`(`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline virtual void `[`onMouseMove`](#classCrow_1_1GraphicObject_1a5d19891e7bd00cabcf9a9ee27a8ecc2d)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline virtual void `[`onMouseDown`](#classCrow_1_1GraphicObject_1a810e0922cbc3623cf73b0ec07e8da95e)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline virtual void `[`onMouseUp`](#classCrow_1_1GraphicObject_1a553bbdd87ec4123c261a4071f2e5d080)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline virtual void `[`onMouseClick`](#classCrow_1_1GraphicObject_1a686892fa72a53a6420fa420a66839728)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline virtual void `[`onMouseDoubleClick`](#classCrow_1_1GraphicObject_1ad68986b91c17ef18511f2ba895c2c010)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline virtual void `[`onMouseWheel`](#classCrow_1_1GraphicObject_1a5ae6ad5a640a270050473d3d2dff5fe9)`(object sender,`[`MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs)` e)` | 
`public inline virtual void `[`onMouseEnter`](#classCrow_1_1GraphicObject_1a74c543a27ca20350bddf53db8814f5a2)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline virtual void `[`onMouseLeave`](#classCrow_1_1GraphicObject_1a785f15bcc704645850c4653bd64370e8)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline virtual void `[`onEnable`](#classCrow_1_1GraphicObject_1a6856b2c307ebd416854134e00226a724)`(object sender,EventArgs e)` | 
`public inline virtual void `[`onDisable`](#classCrow_1_1GraphicObject_1a8cb48549f655597c849574500af1142c)`(object sender,EventArgs e)` | 
`public inline override string `[`ToString`](#classCrow_1_1GraphicObject_1a8774b3fa1f74a2d2eec8defe5c53551d)`()` | 
`protected bool `[`disposed`](#classCrow_1_1GraphicObject_1a5e89ba601b740a50318ff5e470499e9d) | 
`protected bool `[`isVisible`](#classCrow_1_1GraphicObject_1a7c57d759a140758bc9d78c74d7c5e219) | 
`protected object `[`dataSource`](#classCrow_1_1GraphicObject_1ac9d3efb65acbeca2754da7c8d67da727) | 
`protected inline virtual void `[`Dispose`](#classCrow_1_1GraphicObject_1a46edfe7c34f77822a3f9cac8ce3f7596)`(bool disposing)` | 
`protected inline  `[`GraphicObject`](#classCrow_1_1GraphicObject_1a246f1010f8e2043669b2e3a427115f36)`()` | default private parameter less constructor use in instantiators
`protected inline virtual void `[`onLogicalParentDataSourceChanged`](#classCrow_1_1GraphicObject_1a61842e48e12fdce877fb67e1294ada09)`(object sender,DataSourceChangeEventArgs e)` | 
`protected inline virtual int `[`measureRawSize`](#classCrow_1_1GraphicObject_1a15a544d1da62b01ed3b91d2d5faedbed)`(LayoutingType lt)` | return size of content + margins
`protected inline void `[`raiseLayoutChanged`](#classCrow_1_1GraphicObject_1a1335c0015b307d45789f79ff4379ceb7)`(LayoutingEventArgs e)` | 
`protected inline virtual void `[`onDraw`](#classCrow_1_1GraphicObject_1a057ad4040041b7ab24ade0147197a4d1)`(Context gr)` | This is the common overridable drawing routine to create new widget
`protected inline virtual void `[`RecreateCache`](#classCrow_1_1GraphicObject_1ac521ca2cdbbe8e44d340e78c6c46dde5)`()` | Internal drawing context creation on a cached surface limited to slot size this trigger the effective drawing routine
`protected inline virtual void `[`UpdateCache`](#classCrow_1_1GraphicObject_1acfc4d7adcb21b960cab7d9eedc7040b8)`(Context ctx)` | 
`protected inline virtual void `[`onFocused`](#classCrow_1_1GraphicObject_1a92aabdc4d0a47c1d8c7d5f439eb56187)`(object sender,EventArgs e)` | 
`protected inline virtual void `[`onUnfocused`](#classCrow_1_1GraphicObject_1a4cb796e228c0b775d8a41aac7a52ae9b)`(object sender,EventArgs e)` | 
`protected inline virtual void `[`onParentChanged`](#classCrow_1_1GraphicObject_1a48a9107a1199741c2e9584e558752545)`(object sender,DataSourceChangeEventArgs e)` | 
`protected inline virtual void `[`onLogicalParentChanged`](#classCrow_1_1GraphicObject_1a7168d6b45bd1be6a6014cbdcd308c7d0)`(object sender,DataSourceChangeEventArgs e)` | 

## Members

#### `public `[`Interface`](#classCrow_1_1Interface)` `[`CurrentInterface`](#classCrow_1_1GraphicObject_1afcf8966e42ca99ca7476377b3956da06) {#classCrow_1_1GraphicObject_1afcf8966e42ca99ca7476377b3956da06}

#### `public Region `[`Clipping`](#classCrow_1_1GraphicObject_1a27f5b9250af47a2721c8f8374b15da43) {#classCrow_1_1GraphicObject_1a27f5b9250af47a2721c8f8374b15da43}

#### `public Rectangle `[`Slot`](#classCrow_1_1GraphicObject_1ab7ba1a7cb1a00fd646cf04e89c3acaed) {#classCrow_1_1GraphicObject_1ab7ba1a7cb1a00fd646cf04e89c3acaed}

Current size and position computed during layouting pass

#### `public Rectangle `[`LastSlots`](#classCrow_1_1GraphicObject_1a936b720757de4846b576c5075a8519ab) {#classCrow_1_1GraphicObject_1a936b720757de4846b576c5075a8519ab}

keep last slot components for each layouting pass to track changes and trigger update of other component accordingly

#### `public Rectangle `[`LastPaintedSlot`](#classCrow_1_1GraphicObject_1ac381a02518d89641d6e86368ab916923) {#classCrow_1_1GraphicObject_1ac381a02518d89641d6e86368ab916923}

keep last slot painted on screen to clear traces if moved or resized TODO: we should ensure the whole parsed widget tree is the last painted version to clear effective oldslot if parents have been moved or resized. IDEA is to add a ScreenCoordinates function that use only lastPaintedSlots

#### `public bool `[`IsQueueForRedraw`](#classCrow_1_1GraphicObject_1af05dfe602d2a45df8beb12711d633105) {#classCrow_1_1GraphicObject_1af05dfe602d2a45df8beb12711d633105}

Prevent requeuing multiple times the same widget

#### `public Surface `[`bmp`](#classCrow_1_1GraphicObject_1af74ea328e18d3192602d5aa98edcdcdf) {#classCrow_1_1GraphicObject_1af74ea328e18d3192602d5aa98edcdcdf}

drawing Cache, if null, a redraw is done, cached or not

#### `public bool `[`IsDirty`](#classCrow_1_1GraphicObject_1a18663e6389e766f9de793b2bfd499002) {#classCrow_1_1GraphicObject_1a18663e6389e766f9de793b2bfd499002}

#### `public inline void `[`Dispose`](#classCrow_1_1GraphicObject_1a5bd0ea0da510b2515842e0f45aeb1648)`()` {#classCrow_1_1GraphicObject_1a5bd0ea0da510b2515842e0f45aeb1648}

#### `public inline virtual void `[`NotifyValueChanged`](#classCrow_1_1GraphicObject_1af54ac04184cfadeda701a6c721595298)`(string MemberName,object _value)` {#classCrow_1_1GraphicObject_1af54ac04184cfadeda701a6c721595298}

#### `public inline  `[`GraphicObject`](#classCrow_1_1GraphicObject_1a5dedc200a390431651c38b6ea010ec5e)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1GraphicObject_1a5dedc200a390431651c38b6ea010ec5e}

#### `public inline virtual void `[`Initialize`](#classCrow_1_1GraphicObject_1a4cb3ba8ab6abbe33386ea48123ea5088)`()` {#classCrow_1_1GraphicObject_1a4cb3ba8ab6abbe33386ea48123ea5088}

Initialize this Graphic object instance by setting style and default values and loading template if required

#### `public inline virtual Rectangle `[`ContextCoordinates`](#classCrow_1_1GraphicObject_1a11fedd6978280de19c91cf8b77978331)`(Rectangle r)` {#classCrow_1_1GraphicObject_1a11fedd6978280de19c91cf8b77978331}

#### `public inline virtual Rectangle `[`ScreenCoordinates`](#classCrow_1_1GraphicObject_1aedd4f283c30f0726b4079042c0f5c278)`(Rectangle r)` {#classCrow_1_1GraphicObject_1aedd4f283c30f0726b4079042c0f5c278}

#### `public inline virtual Rectangle `[`getSlot`](#classCrow_1_1GraphicObject_1a1d5b324655feb11a99743c010bbb28d1)`()` {#classCrow_1_1GraphicObject_1a1d5b324655feb11a99743c010bbb28d1}

#### `public inline virtual void `[`OnDataSourceChanged`](#classCrow_1_1GraphicObject_1acbb9bfb4531ab45beb8c8dfa36ebe7ec)`(object sender,DataSourceChangeEventArgs e)` {#classCrow_1_1GraphicObject_1acbb9bfb4531ab45beb8c8dfa36ebe7ec}

#### `public inline void `[`loadDefaultValues`](#classCrow_1_1GraphicObject_1afa71fb5813e3cbcfc13d7076eb66b02a)`()` {#classCrow_1_1GraphicObject_1afa71fb5813e3cbcfc13d7076eb66b02a}

Loads the default values from XML attributes default

#### `public inline virtual GraphicObject `[`FindByName`](#classCrow_1_1GraphicObject_1a3a73b8df148803500044a8c61ed21760)`(string nameToFind)` {#classCrow_1_1GraphicObject_1a3a73b8df148803500044a8c61ed21760}

#### `public inline virtual bool `[`Contains`](#classCrow_1_1GraphicObject_1a485cf10bb3ff1c0ca8fd3c907f71b499)`(GraphicObject goToFind)` {#classCrow_1_1GraphicObject_1a485cf10bb3ff1c0ca8fd3c907f71b499}

#### `public inline bool `[`IsOrIsInside`](#classCrow_1_1GraphicObject_1a469cbce5fa77924b89fab9674a183854)`(GraphicObject go)` {#classCrow_1_1GraphicObject_1a469cbce5fa77924b89fab9674a183854}

return true if this is contained inside go

#### `public inline virtual void `[`ClippingRegistration`](#classCrow_1_1GraphicObject_1a16214c8a7a4faea869a45e6a7db7207a)`()` {#classCrow_1_1GraphicObject_1a16214c8a7a4faea869a45e6a7db7207a}

Register old and new slot for clipping

#### `public inline virtual void `[`RegisterClip`](#classCrow_1_1GraphicObject_1abaa95b66e9eb223a7f13024c2ce4ae60)`(Rectangle clip)` {#classCrow_1_1GraphicObject_1abaa95b66e9eb223a7f13024c2ce4ae60}

Add clip rectangle to this.clipping and propagate up to root

#### Parameters
* `clip` Clip rectangle

#### `public inline void `[`RegisterForGraphicUpdate`](#classCrow_1_1GraphicObject_1a5e07a6fed9d141cdf3773cd5abdd173e)`()` {#classCrow_1_1GraphicObject_1a5e07a6fed9d141cdf3773cd5abdd173e}

Full update, taking care of sizing policy

#### `public inline void `[`RegisterForRedraw`](#classCrow_1_1GraphicObject_1a0247c7a82c325bd61ca46c81e8eef506)`()` {#classCrow_1_1GraphicObject_1a0247c7a82c325bd61ca46c81e8eef506}

query an update of the content, a redraw

#### `public inline virtual void `[`ChildrenLayoutingConstraints`](#classCrow_1_1GraphicObject_1a8b4367826ce84303eb5fe005ee2350e2)`(ref LayoutingType layoutType)` {#classCrow_1_1GraphicObject_1a8b4367826ce84303eb5fe005ee2350e2}

By default in groups, LayoutingType.ArrangeChildren is reset

#### `public inline virtual void `[`RegisterForLayouting`](#classCrow_1_1GraphicObject_1a96ee4b3e36cd14429c51a95ff54b3c35)`(LayoutingType layoutType)` {#classCrow_1_1GraphicObject_1a96ee4b3e36cd14429c51a95ff54b3c35}

#### `public inline virtual void `[`OnLayoutChanges`](#classCrow_1_1GraphicObject_1a0515e1e249fdd1d061c222b0c62d14df)`(LayoutingType layoutType)` {#classCrow_1_1GraphicObject_1a0515e1e249fdd1d061c222b0c62d14df}

trigger dependant sizing component update

#### `public inline virtual bool `[`UpdateLayout`](#classCrow_1_1GraphicObject_1ada0a5bb4e10d40ec41c7962512f08bcc)`(LayoutingType layoutType)` {#classCrow_1_1GraphicObject_1ada0a5bb4e10d40ec41c7962512f08bcc}

Update layout component only one at a time, this is where the computation of alignement and size take place. The redrawing will only be triggered if final slot size has changed

#### Returns
`true`, if layouting was possible, `false` if conditions were not met and LQI has to be re-queued

#### `public inline virtual void `[`Paint`](#classCrow_1_1GraphicObject_1ade50d81c1e6f1f45b629479fd5c01f3b)`(ref Context ctx)` {#classCrow_1_1GraphicObject_1ade50d81c1e6f1f45b629479fd5c01f3b}

Chained painting routine on the parent context of the actual cached version of the widget

#### `public inline virtual void `[`onKeyDown`](#classCrow_1_1GraphicObject_1a29c5cbabefb4a869a6c62edcbeed3909)`(object sender,`[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs)` e)` {#classCrow_1_1GraphicObject_1a29c5cbabefb4a869a6c62edcbeed3909}

#### `public inline virtual void `[`onKeyUp`](#classCrow_1_1GraphicObject_1ae1bcb728a7a0b5cefffe9b3aa4e728d8)`(object sender,`[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs)` e)` {#classCrow_1_1GraphicObject_1ae1bcb728a7a0b5cefffe9b3aa4e728d8}

#### `public inline virtual void `[`onKeyPress`](#classCrow_1_1GraphicObject_1a16fedc7d4b9da0bb7e9ec23d542879c2)`(object sender,`[`KeyPressEventArgs`](#classCrow_1_1KeyPressEventArgs)` e)` {#classCrow_1_1GraphicObject_1a16fedc7d4b9da0bb7e9ec23d542879c2}

#### `public inline virtual bool `[`MouseIsIn`](#classCrow_1_1GraphicObject_1a6fb537be0277fa2c1bd6d2153dc9893a)`(Point m)` {#classCrow_1_1GraphicObject_1a6fb537be0277fa2c1bd6d2153dc9893a}

#### `public inline virtual void `[`checkHoverWidget`](#classCrow_1_1GraphicObject_1aa2661ee9b820484dee55bbfc3c3f2d1c)`(`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1GraphicObject_1aa2661ee9b820484dee55bbfc3c3f2d1c}

#### `public inline virtual void `[`onMouseMove`](#classCrow_1_1GraphicObject_1a5d19891e7bd00cabcf9a9ee27a8ecc2d)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1GraphicObject_1a5d19891e7bd00cabcf9a9ee27a8ecc2d}

#### `public inline virtual void `[`onMouseDown`](#classCrow_1_1GraphicObject_1a810e0922cbc3623cf73b0ec07e8da95e)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1GraphicObject_1a810e0922cbc3623cf73b0ec07e8da95e}

#### `public inline virtual void `[`onMouseUp`](#classCrow_1_1GraphicObject_1a553bbdd87ec4123c261a4071f2e5d080)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1GraphicObject_1a553bbdd87ec4123c261a4071f2e5d080}

#### `public inline virtual void `[`onMouseClick`](#classCrow_1_1GraphicObject_1a686892fa72a53a6420fa420a66839728)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1GraphicObject_1a686892fa72a53a6420fa420a66839728}

#### `public inline virtual void `[`onMouseDoubleClick`](#classCrow_1_1GraphicObject_1ad68986b91c17ef18511f2ba895c2c010)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1GraphicObject_1ad68986b91c17ef18511f2ba895c2c010}

#### `public inline virtual void `[`onMouseWheel`](#classCrow_1_1GraphicObject_1a5ae6ad5a640a270050473d3d2dff5fe9)`(object sender,`[`MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs)` e)` {#classCrow_1_1GraphicObject_1a5ae6ad5a640a270050473d3d2dff5fe9}

#### `public inline virtual void `[`onMouseEnter`](#classCrow_1_1GraphicObject_1a74c543a27ca20350bddf53db8814f5a2)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1GraphicObject_1a74c543a27ca20350bddf53db8814f5a2}

#### `public inline virtual void `[`onMouseLeave`](#classCrow_1_1GraphicObject_1a785f15bcc704645850c4653bd64370e8)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1GraphicObject_1a785f15bcc704645850c4653bd64370e8}

#### `public inline virtual void `[`onEnable`](#classCrow_1_1GraphicObject_1a6856b2c307ebd416854134e00226a724)`(object sender,EventArgs e)` {#classCrow_1_1GraphicObject_1a6856b2c307ebd416854134e00226a724}

#### `public inline virtual void `[`onDisable`](#classCrow_1_1GraphicObject_1a8cb48549f655597c849574500af1142c)`(object sender,EventArgs e)` {#classCrow_1_1GraphicObject_1a8cb48549f655597c849574500af1142c}

#### `public inline override string `[`ToString`](#classCrow_1_1GraphicObject_1a8774b3fa1f74a2d2eec8defe5c53551d)`()` {#classCrow_1_1GraphicObject_1a8774b3fa1f74a2d2eec8defe5c53551d}

#### `protected bool `[`disposed`](#classCrow_1_1GraphicObject_1a5e89ba601b740a50318ff5e470499e9d) {#classCrow_1_1GraphicObject_1a5e89ba601b740a50318ff5e470499e9d}

#### `protected bool `[`isVisible`](#classCrow_1_1GraphicObject_1a7c57d759a140758bc9d78c74d7c5e219) {#classCrow_1_1GraphicObject_1a7c57d759a140758bc9d78c74d7c5e219}

#### `protected object `[`dataSource`](#classCrow_1_1GraphicObject_1ac9d3efb65acbeca2754da7c8d67da727) {#classCrow_1_1GraphicObject_1ac9d3efb65acbeca2754da7c8d67da727}

#### `protected inline virtual void `[`Dispose`](#classCrow_1_1GraphicObject_1a46edfe7c34f77822a3f9cac8ce3f7596)`(bool disposing)` {#classCrow_1_1GraphicObject_1a46edfe7c34f77822a3f9cac8ce3f7596}

#### `protected inline  `[`GraphicObject`](#classCrow_1_1GraphicObject_1a246f1010f8e2043669b2e3a427115f36)`()` {#classCrow_1_1GraphicObject_1a246f1010f8e2043669b2e3a427115f36}

default private parameter less constructor use in instantiators

#### `protected inline virtual void `[`onLogicalParentDataSourceChanged`](#classCrow_1_1GraphicObject_1a61842e48e12fdce877fb67e1294ada09)`(object sender,DataSourceChangeEventArgs e)` {#classCrow_1_1GraphicObject_1a61842e48e12fdce877fb67e1294ada09}

#### `protected inline virtual int `[`measureRawSize`](#classCrow_1_1GraphicObject_1a15a544d1da62b01ed3b91d2d5faedbed)`(LayoutingType lt)` {#classCrow_1_1GraphicObject_1a15a544d1da62b01ed3b91d2d5faedbed}

return size of content + margins

#### `protected inline void `[`raiseLayoutChanged`](#classCrow_1_1GraphicObject_1a1335c0015b307d45789f79ff4379ceb7)`(LayoutingEventArgs e)` {#classCrow_1_1GraphicObject_1a1335c0015b307d45789f79ff4379ceb7}

#### `protected inline virtual void `[`onDraw`](#classCrow_1_1GraphicObject_1a057ad4040041b7ab24ade0147197a4d1)`(Context gr)` {#classCrow_1_1GraphicObject_1a057ad4040041b7ab24ade0147197a4d1}

This is the common overridable drawing routine to create new widget

#### `protected inline virtual void `[`RecreateCache`](#classCrow_1_1GraphicObject_1ac521ca2cdbbe8e44d340e78c6c46dde5)`()` {#classCrow_1_1GraphicObject_1ac521ca2cdbbe8e44d340e78c6c46dde5}

Internal drawing context creation on a cached surface limited to slot size this trigger the effective drawing routine

#### `protected inline virtual void `[`UpdateCache`](#classCrow_1_1GraphicObject_1acfc4d7adcb21b960cab7d9eedc7040b8)`(Context ctx)` {#classCrow_1_1GraphicObject_1acfc4d7adcb21b960cab7d9eedc7040b8}

#### `protected inline virtual void `[`onFocused`](#classCrow_1_1GraphicObject_1a92aabdc4d0a47c1d8c7d5f439eb56187)`(object sender,EventArgs e)` {#classCrow_1_1GraphicObject_1a92aabdc4d0a47c1d8c7d5f439eb56187}

#### `protected inline virtual void `[`onUnfocused`](#classCrow_1_1GraphicObject_1a4cb796e228c0b775d8a41aac7a52ae9b)`(object sender,EventArgs e)` {#classCrow_1_1GraphicObject_1a4cb796e228c0b775d8a41aac7a52ae9b}

#### `protected inline virtual void `[`onParentChanged`](#classCrow_1_1GraphicObject_1a48a9107a1199741c2e9584e558752545)`(object sender,DataSourceChangeEventArgs e)` {#classCrow_1_1GraphicObject_1a48a9107a1199741c2e9584e558752545}

#### `protected inline virtual void `[`onLogicalParentChanged`](#classCrow_1_1GraphicObject_1a7168d6b45bd1be6a6014cbdcd308c7d0)`(object sender,DataSourceChangeEventArgs e)` {#classCrow_1_1GraphicObject_1a7168d6b45bd1be6a6014cbdcd308c7d0}

# class `Crow::Grid` {#classCrow_1_1Grid}

```
class Crow::Grid
  : public Crow.Group
```  

Simple grid container Allow symetric placement of children on a grid, excedental child (above grid sizing) are ignored and invisible child keep their place in the grid

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Grid`](#classCrow_1_1Grid_1aa1bb18ef5db14c43f6e55fbc8e31648a)`()` | 
`public inline  `[`Grid`](#classCrow_1_1Grid_1a0aaa501f10b9cc8ece44afa1028b6aff)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`AddChild`](#classCrow_1_1Grid_1af39b7ff36cd28477ba7f93f006806d88)`(GraphicObject child)` | 
`public inline override void `[`RemoveChild`](#classCrow_1_1Grid_1a4f78265bca32889ed15128a9bf33c96a)`(GraphicObject child)` | 
`public inline virtual void `[`ComputeChildrenPositions`](#classCrow_1_1Grid_1a42905572b3bd9f7a0a92ca6efb0be2bf)`()` | 
`public inline override bool `[`UpdateLayout`](#classCrow_1_1Grid_1ac1ce0565e137b60140bd736b83533b83)`(LayoutingType layoutType)` | 

## Members

#### `public inline  `[`Grid`](#classCrow_1_1Grid_1aa1bb18ef5db14c43f6e55fbc8e31648a)`()` {#classCrow_1_1Grid_1aa1bb18ef5db14c43f6e55fbc8e31648a}

#### `public inline  `[`Grid`](#classCrow_1_1Grid_1a0aaa501f10b9cc8ece44afa1028b6aff)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Grid_1a0aaa501f10b9cc8ece44afa1028b6aff}

#### `public inline override void `[`AddChild`](#classCrow_1_1Grid_1af39b7ff36cd28477ba7f93f006806d88)`(GraphicObject child)` {#classCrow_1_1Grid_1af39b7ff36cd28477ba7f93f006806d88}

#### `public inline override void `[`RemoveChild`](#classCrow_1_1Grid_1a4f78265bca32889ed15128a9bf33c96a)`(GraphicObject child)` {#classCrow_1_1Grid_1a4f78265bca32889ed15128a9bf33c96a}

#### `public inline virtual void `[`ComputeChildrenPositions`](#classCrow_1_1Grid_1a42905572b3bd9f7a0a92ca6efb0be2bf)`()` {#classCrow_1_1Grid_1a42905572b3bd9f7a0a92ca6efb0be2bf}

#### `public inline override bool `[`UpdateLayout`](#classCrow_1_1Grid_1ac1ce0565e137b60140bd736b83533b83)`(LayoutingType layoutType)` {#classCrow_1_1Grid_1ac1ce0565e137b60140bd736b83533b83}

# class `Crow::Group` {#classCrow_1_1Group}

```
class Crow::Group
  : public Crow.GraphicObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Group`](#classCrow_1_1Group_1a66ece3059519dde6bc55b65b3e6537ab)`()` | 
`public inline  `[`Group`](#classCrow_1_1Group_1abab00c074f6761ef6e433a9d17e920dc)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline virtual void `[`AddChild`](#classCrow_1_1Group_1aa6bc23a156d98aba3a5fa8f7dc2c291b)`(GraphicObject g)` | 
`public inline virtual void `[`RemoveChild`](#classCrow_1_1Group_1a0dd4397caf87e1aed7c018f7449a6d83)`(GraphicObject child)` | 
`public inline virtual void `[`ClearChildren`](#classCrow_1_1Group_1aa414f99ebe461fff31d9592e989e3a3c)`()` | 
`public inline override void `[`OnDataSourceChanged`](#classCrow_1_1Group_1a59433b6b3f4032336f03e20007461df5)`(object sender,DataSourceChangeEventArgs e)` | 
`public inline override GraphicObject `[`FindByName`](#classCrow_1_1Group_1af96d07642cbcd1c878e6773762320499)`(string nameToFind)` | 
`public inline override bool `[`Contains`](#classCrow_1_1Group_1abd4eec59f97f4fe952ba5e5d0dfcd1d6)`(GraphicObject goToFind)` | 
`public inline override void `[`OnLayoutChanges`](#classCrow_1_1Group_1afff4ff0aa613f0ea8e022eaeeb5a077b)`(LayoutingType layoutType)` | 
`public inline virtual void `[`OnChildLayoutChanges`](#classCrow_1_1Group_1a57b4610f3a586eb83e679f3015830eb2)`(object sender,LayoutingEventArgs arg)` | 
`public inline override void `[`checkHoverWidget`](#classCrow_1_1Group_1aa356fc2daa2b795a73419806aa30e712)`(`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`protected inline override int `[`measureRawSize`](#classCrow_1_1Group_1aac9b180c676bb641ffdf7c7c973ea373)`(LayoutingType lt)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1Group_1a8fec5ceb48f6028bdb767b13b91353fb)`(Context gr)` | 
`protected inline override void `[`UpdateCache`](#classCrow_1_1Group_1a1d6e2b8483605c2d7477951b8faf64d6)`(Context ctx)` | 
`protected inline override void `[`Dispose`](#classCrow_1_1Group_1a0e488f2d7be5a3d7333edaf055fbfbe6)`(bool disposing)` | 

## Members

#### `public inline  `[`Group`](#classCrow_1_1Group_1a66ece3059519dde6bc55b65b3e6537ab)`()` {#classCrow_1_1Group_1a66ece3059519dde6bc55b65b3e6537ab}

#### `public inline  `[`Group`](#classCrow_1_1Group_1abab00c074f6761ef6e433a9d17e920dc)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Group_1abab00c074f6761ef6e433a9d17e920dc}

#### `public inline virtual void `[`AddChild`](#classCrow_1_1Group_1aa6bc23a156d98aba3a5fa8f7dc2c291b)`(GraphicObject g)` {#classCrow_1_1Group_1aa6bc23a156d98aba3a5fa8f7dc2c291b}

#### `public inline virtual void `[`RemoveChild`](#classCrow_1_1Group_1a0dd4397caf87e1aed7c018f7449a6d83)`(GraphicObject child)` {#classCrow_1_1Group_1a0dd4397caf87e1aed7c018f7449a6d83}

#### `public inline virtual void `[`ClearChildren`](#classCrow_1_1Group_1aa414f99ebe461fff31d9592e989e3a3c)`()` {#classCrow_1_1Group_1aa414f99ebe461fff31d9592e989e3a3c}

#### `public inline override void `[`OnDataSourceChanged`](#classCrow_1_1Group_1a59433b6b3f4032336f03e20007461df5)`(object sender,DataSourceChangeEventArgs e)` {#classCrow_1_1Group_1a59433b6b3f4032336f03e20007461df5}

#### `public inline override GraphicObject `[`FindByName`](#classCrow_1_1Group_1af96d07642cbcd1c878e6773762320499)`(string nameToFind)` {#classCrow_1_1Group_1af96d07642cbcd1c878e6773762320499}

#### `public inline override bool `[`Contains`](#classCrow_1_1Group_1abd4eec59f97f4fe952ba5e5d0dfcd1d6)`(GraphicObject goToFind)` {#classCrow_1_1Group_1abd4eec59f97f4fe952ba5e5d0dfcd1d6}

#### `public inline override void `[`OnLayoutChanges`](#classCrow_1_1Group_1afff4ff0aa613f0ea8e022eaeeb5a077b)`(LayoutingType layoutType)` {#classCrow_1_1Group_1afff4ff0aa613f0ea8e022eaeeb5a077b}

#### `public inline virtual void `[`OnChildLayoutChanges`](#classCrow_1_1Group_1a57b4610f3a586eb83e679f3015830eb2)`(object sender,LayoutingEventArgs arg)` {#classCrow_1_1Group_1a57b4610f3a586eb83e679f3015830eb2}

#### `public inline override void `[`checkHoverWidget`](#classCrow_1_1Group_1aa356fc2daa2b795a73419806aa30e712)`(`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Group_1aa356fc2daa2b795a73419806aa30e712}

#### `protected inline override int `[`measureRawSize`](#classCrow_1_1Group_1aac9b180c676bb641ffdf7c7c973ea373)`(LayoutingType lt)` {#classCrow_1_1Group_1aac9b180c676bb641ffdf7c7c973ea373}

#### `protected inline override void `[`onDraw`](#classCrow_1_1Group_1a8fec5ceb48f6028bdb767b13b91353fb)`(Context gr)` {#classCrow_1_1Group_1a8fec5ceb48f6028bdb767b13b91353fb}

#### `protected inline override void `[`UpdateCache`](#classCrow_1_1Group_1a1d6e2b8483605c2d7477951b8faf64d6)`(Context ctx)` {#classCrow_1_1Group_1a1d6e2b8483605c2d7477951b8faf64d6}

#### `protected inline override void `[`Dispose`](#classCrow_1_1Group_1a0e488f2d7be5a3d7333edaf055fbfbe6)`(bool disposing)` {#classCrow_1_1Group_1a0e488f2d7be5a3d7333edaf055fbfbe6}

# class `Crow::GroupBox` {#classCrow_1_1GroupBox}

```
class Crow::GroupBox
  : public Crow.TemplatedContainer
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`GroupBox`](#classCrow_1_1GroupBox_1a899d279bf4a11e243bda1f72d0f8925a)`()` | 
`public inline  `[`GroupBox`](#classCrow_1_1GroupBox_1af5a9945d7a41d58de6419bee7d292a0f)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`protected inline override void `[`loadTemplate`](#classCrow_1_1GroupBox_1a4028556a94dad1456821f23fa10a9032)`(GraphicObject template)` | 

## Members

#### `public inline  `[`GroupBox`](#classCrow_1_1GroupBox_1a899d279bf4a11e243bda1f72d0f8925a)`()` {#classCrow_1_1GroupBox_1a899d279bf4a11e243bda1f72d0f8925a}

#### `public inline  `[`GroupBox`](#classCrow_1_1GroupBox_1af5a9945d7a41d58de6419bee7d292a0f)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1GroupBox_1af5a9945d7a41d58de6419bee7d292a0f}

#### `protected inline override void `[`loadTemplate`](#classCrow_1_1GroupBox_1a4028556a94dad1456821f23fa10a9032)`(GraphicObject template)` {#classCrow_1_1GroupBox_1a4028556a94dad1456821f23fa10a9032}

# class `Crow::HorizontalStack` {#classCrow_1_1HorizontalStack}

```
class Crow::HorizontalStack
  : public Crow.GenericStack
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`HorizontalStack`](#classCrow_1_1HorizontalStack_1af0eed0119b9bdf7cb1806cd80ea726e4)`()` | 
`public inline  `[`HorizontalStack`](#classCrow_1_1HorizontalStack_1a5241b2e415b941fb7ca978f08938769d)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 

## Members

#### `public inline  `[`HorizontalStack`](#classCrow_1_1HorizontalStack_1af0eed0119b9bdf7cb1806cd80ea726e4)`()` {#classCrow_1_1HorizontalStack_1af0eed0119b9bdf7cb1806cd80ea726e4}

#### `public inline  `[`HorizontalStack`](#classCrow_1_1HorizontalStack_1a5241b2e415b941fb7ca978f08938769d)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1HorizontalStack_1a5241b2e415b941fb7ca978f08938769d}

# class `Crow::HueSelector` {#classCrow_1_1HueSelector}

```
class Crow::HueSelector
  : public Crow.ColorSelector
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`HueSelector`](#classCrow_1_1HueSelector_1a865df11b02e00664da916c9401e6ffff)`()` | 
`public inline  `[`HueSelector`](#classCrow_1_1HueSelector_1a3aefc1c1ab07f5bb4987f00e07eb8195)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`Paint`](#classCrow_1_1HueSelector_1a4d2329af1c9756ee7fe831117a110bb6)`(ref Context ctx)` | 
`public inline override void `[`OnLayoutChanges`](#classCrow_1_1HueSelector_1aa0e19fc78c4d0c0da210e9be1ad0c5c2)`(LayoutingType layoutType)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1HueSelector_1a2719d37c24029b60a5178617d394cdfb)`(Cairo.Context gr)` | 
`protected inline override void `[`updateMouseLocalPos`](#classCrow_1_1HueSelector_1a68048e1d8ecaa20433320fdc901df1fe)`(Point mPos)` | 

## Members

#### `public inline  `[`HueSelector`](#classCrow_1_1HueSelector_1a865df11b02e00664da916c9401e6ffff)`()` {#classCrow_1_1HueSelector_1a865df11b02e00664da916c9401e6ffff}

#### `public inline  `[`HueSelector`](#classCrow_1_1HueSelector_1a3aefc1c1ab07f5bb4987f00e07eb8195)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1HueSelector_1a3aefc1c1ab07f5bb4987f00e07eb8195}

#### `public inline override void `[`Paint`](#classCrow_1_1HueSelector_1a4d2329af1c9756ee7fe831117a110bb6)`(ref Context ctx)` {#classCrow_1_1HueSelector_1a4d2329af1c9756ee7fe831117a110bb6}

#### `public inline override void `[`OnLayoutChanges`](#classCrow_1_1HueSelector_1aa0e19fc78c4d0c0da210e9be1ad0c5c2)`(LayoutingType layoutType)` {#classCrow_1_1HueSelector_1aa0e19fc78c4d0c0da210e9be1ad0c5c2}

#### `protected inline override void `[`onDraw`](#classCrow_1_1HueSelector_1a2719d37c24029b60a5178617d394cdfb)`(Cairo.Context gr)` {#classCrow_1_1HueSelector_1a2719d37c24029b60a5178617d394cdfb}

#### `protected inline override void `[`updateMouseLocalPos`](#classCrow_1_1HueSelector_1a68048e1d8ecaa20433320fdc901df1fe)`(Point mPos)` {#classCrow_1_1HueSelector_1a68048e1d8ecaa20433320fdc901df1fe}

# class `Crow::Image` {#classCrow_1_1Image}

```
class Crow::Image
  : public Crow.GraphicObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Image`](#classCrow_1_1Image_1a0eca66df74e6fde429b11eb25105844a)`()` | 
`public inline  `[`Image`](#classCrow_1_1Image_1a907702a26e72b5bb8f983c38da30066f)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline void `[`LoadImage`](#classCrow_1_1Image_1a4d0f726377f58a84b299659a59c145f5)`(string path)` | 
`protected inline override int `[`measureRawSize`](#classCrow_1_1Image_1adf79303df11811694ca71035145dd442)`(LayoutingType lt)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1Image_1af5ba80b286ef6e76b0a25fcc85a53bd3)`(Context gr)` | 

## Members

#### `public inline  `[`Image`](#classCrow_1_1Image_1a0eca66df74e6fde429b11eb25105844a)`()` {#classCrow_1_1Image_1a0eca66df74e6fde429b11eb25105844a}

#### `public inline  `[`Image`](#classCrow_1_1Image_1a907702a26e72b5bb8f983c38da30066f)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Image_1a907702a26e72b5bb8f983c38da30066f}

#### `public inline void `[`LoadImage`](#classCrow_1_1Image_1a4d0f726377f58a84b299659a59c145f5)`(string path)` {#classCrow_1_1Image_1a4d0f726377f58a84b299659a59c145f5}

#### `protected inline override int `[`measureRawSize`](#classCrow_1_1Image_1adf79303df11811694ca71035145dd442)`(LayoutingType lt)` {#classCrow_1_1Image_1adf79303df11811694ca71035145dd442}

#### `protected inline override void `[`onDraw`](#classCrow_1_1Image_1af5ba80b286ef6e76b0a25fcc85a53bd3)`(Context gr)` {#classCrow_1_1Image_1af5ba80b286ef6e76b0a25fcc85a53bd3}

# class `Crow::Instantiator` {#classCrow_1_1Instantiator}

Reflexion being very slow, the settings of the starting values for widgets are set by a dynamic method. This method is created on the first instacing and is recalled for further widget instancing. It include

* XML values setting

* Default values (appearing as attribute in C#) loading

* Stiling

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Type `[`RootType`](#classCrow_1_1Instantiator_1a43571ca20dd8c4b3e3ea5de5e6a8cb8e) | 
`public inline  `[`Instantiator`](#classCrow_1_1Instantiator_1a67966aa8efd270e9870a62d7b00f3898)`(string path)` | 
`public inline  `[`Instantiator`](#classCrow_1_1Instantiator_1a5b1eddf00624faa9f86b5c4736f3b38d)`(Stream stream)` | 
`public inline  `[`Instantiator`](#classCrow_1_1Instantiator_1aa0054e31635fcb81a928aeb1cfb56cc4)`(Type _root,InstanciatorInvoker _loader)` | 
`public inline GraphicObject `[`CreateInstance`](#classCrow_1_1Instantiator_1a25c59ed91a28ef521c8813cccbf6dc54)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 

## Members

#### `public Type `[`RootType`](#classCrow_1_1Instantiator_1a43571ca20dd8c4b3e3ea5de5e6a8cb8e) {#classCrow_1_1Instantiator_1a43571ca20dd8c4b3e3ea5de5e6a8cb8e}

#### `public inline  `[`Instantiator`](#classCrow_1_1Instantiator_1a67966aa8efd270e9870a62d7b00f3898)`(string path)` {#classCrow_1_1Instantiator_1a67966aa8efd270e9870a62d7b00f3898}

#### `public inline  `[`Instantiator`](#classCrow_1_1Instantiator_1a5b1eddf00624faa9f86b5c4736f3b38d)`(Stream stream)` {#classCrow_1_1Instantiator_1a5b1eddf00624faa9f86b5c4736f3b38d}

#### `public inline  `[`Instantiator`](#classCrow_1_1Instantiator_1aa0054e31635fcb81a928aeb1cfb56cc4)`(Type _root,InstanciatorInvoker _loader)` {#classCrow_1_1Instantiator_1aa0054e31635fcb81a928aeb1cfb56cc4}

#### `public inline GraphicObject `[`CreateInstance`](#classCrow_1_1Instantiator_1a25c59ed91a28ef521c8813cccbf6dc54)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Instantiator_1a25c59ed91a28ef521c8813cccbf6dc54}

# class `Crow::Interface` {#classCrow_1_1Interface}

```
class Crow::Interface
  : public Crow.ILayoutable
```  

The [Interface](#classCrow_1_1Interface) Class is the top container of the application. It provides the Dirty bitmap and zone of the interface to be drawn on screen

The [Interface](#classCrow_1_1Interface) contains :

* rendering and layouting queues and logic.

* helpers to load XML interfaces files

* global constants and variables of CROW

* Keyboard and Mouse logic

* the resulting bitmap of the interface

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public const int `[`MaxCacheSize`](#classCrow_1_1Interface_1a391a8b917fa3c1806e8a3f4f84f4002b) | Disable caching for a widget if this threshold is reached
`public const int `[`MaxLayoutingTries`](#classCrow_1_1Interface_1af4c3077973824a6f21461bcc386a2f7b) | Above this count, the layouting is discard from the current update cycle and requeued for the next
`public const int `[`MaxDiscardCount`](#classCrow_1_1Interface_1ad33d3acc2b47042af9fef11da00d15aa) | Above this count, the layouting is discard for the widget and it will not be rendered on screen
`public List< GraphicObject > `[`GraphicTree`](#classCrow_1_1Interface_1affb8ffd24f92cad2f9c32f8bba8d57b2) | Graphic Tree of this interface
`public byte [] `[`bmp`](#classCrow_1_1Interface_1ae446cdc6908a4998d8459029533ab37f) | [Interface](#classCrow_1_1Interface)'s resulting bitmap
`public byte [] `[`dirtyBmp`](#classCrow_1_1Interface_1a294f63601b9627cce3c26208be9d2892) | resulting bitmap limited to last redrawn part
`public bool `[`IsDirty`](#classCrow_1_1Interface_1aaba0ba7580c54a3a7ab744dc85258302) | True when host has to repaint [Interface](#classCrow_1_1Interface)
`public Rectangle `[`DirtyRect`](#classCrow_1_1Interface_1acc41ee2819c8065913376d382677a5f5) | Coordinate of the dirty bmp on the original bmp
`public object `[`LayoutMutex`](#classCrow_1_1Interface_1a48fdf440cf1873632d915e295c7ca747) | Locked for each layouting operation
`public object `[`RenderMutex`](#classCrow_1_1Interface_1a8a3d0efa9f74b7bdc63e1df2fc571fbb) | Sync mutex between host and [Crow](#namespaceCrow) for rendering operations (bmp, dirtyBmp,...)
`public object `[`UpdateMutex`](#classCrow_1_1Interface_1a8c63e5dff6b6aa27bd804b230a438aae) | Global lock of the update cycle
`public Dictionary< string, object > `[`Ressources`](#classCrow_1_1Interface_1aeeeff3fae4b26ab3519d33883f93c4e3) | Store loaded resources instances shared among controls to reduce memory footprint
`public Queue< `[`LayoutingQueueItem`](#structCrow_1_1LayoutingQueueItem)` > `[`LayoutingQueue`](#classCrow_1_1Interface_1a01c7e42f6b2afaea651ce597d23a1442) | The Main layouting queue.
`public Queue< `[`LayoutingQueueItem`](#structCrow_1_1LayoutingQueueItem)` > `[`DiscardQueue`](#classCrow_1_1Interface_1ad14ee1184c08f9effdd6f1b0a08b8263) | Store discarded lqi between two updates
`public Queue< GraphicObject > `[`DrawingQueue`](#classCrow_1_1Interface_1ac0027d5495be78cc2469ec73ec590318) | Main drawing queue, holding layouted controls
`public string `[`Clipboard`](#classCrow_1_1Interface_1a3409bed9449204c616dbf4487efca966) | 
`public List< `[`CrowThread`](#classCrow_1_1CrowThread)` > `[`CrowThreads`](#classCrow_1_1Interface_1adc52f102c15f9a44439c58a5c0434255) | 
`public `[`MouseState`](#structCrow_1_1MouseState)` `[`Mouse`](#classCrow_1_1Interface_1a22be265598dd246dabeb14217b1348e3) | 
`public `[`KeyboardState`](#structCrow_1_1KeyboardState)` `[`Keyboard`](#classCrow_1_1Interface_1a706e0476af8b0880cd94132ac9f18e6b) | 
`public List< LQIList > `[`LQIs`](#classCrow_1_1Interface_1a9f085616242991460f4a2e7c0a016b51) | 
`public inline  `[`Interface`](#classCrow_1_1Interface_1ae6c9109943df86d90ff1cc9a0ca2049a)`()` | 
`public delegate void `[`LoaderInvoker`](#classCrow_1_1Interface_1a98ce91728eb5a124ddae548511bb5113)`(object instance)` | Default values of properties from GraphicObjects are retrieve from XML Attributes. The reflexion process used to retrieve those values being very slow, it is compiled in MSIL and injected as a dynamic method referenced in the DefaultValuesLoader Dictionnary. The compilation is done on the first object instancing, and is also done for custom widgets
`public inline GraphicObject `[`LoadInterface`](#classCrow_1_1Interface_1a823115e7467a6b8118c4a1d3df578d2b)`(string path)` | Create an instance of a GraphicObject and add it to the GraphicTree of this [Interface](#classCrow_1_1Interface)
`public inline GraphicObject `[`Load`](#classCrow_1_1Interface_1aebe2b14c9fd83c11e9872c9965cde524)`(string path)` | Create an instance of a GraphicObject linked to this interface but not added to the GraphicTree
`public inline void `[`EnqueueForRepaint`](#classCrow_1_1Interface_1a7a3c2a948cc17bdbf6cc8a7b33f6e0d7)`(GraphicObject g)` | Enqueue Graphic object for Repaint, DrawingQueue is locked because GraphObj's property Set methods could trigger an update from another thread Once in that queue, the layouting of obj and childs is ok, the next step when dequeued is clipping registration
`public inline void `[`Update`](#classCrow_1_1Interface_1a0f4b6676501465cc776f2bebfb411044)`()` | Main Update loop, executed in this interface thread, lock the UpdateMutex Steps:
`public inline void `[`AddWidget`](#classCrow_1_1Interface_1a42c6e98aaa0a1f67e4380524e958e641)`(GraphicObject g,bool isOverlay)` | Add widget to the Graphic tree of this interface and register it for layouting
`public inline void `[`DeleteWidget`](#classCrow_1_1Interface_1abb33ea664c862819057bbdd210c8604e)`(GraphicObject g)` | Set visible state of widget to false and remove if from the graphic tree
`public inline void `[`ClearInterface`](#classCrow_1_1Interface_1a5673903a28325915112ece7badf161d9)`()` | Remove all Graphic objects from top container
`public inline void `[`PutOnTop`](#classCrow_1_1Interface_1a833e9120b96575577a7ec8ed5d01ef28)`(GraphicObject g,bool isOverlay)` | Put widget on top of other root widgets
`public inline GraphicObject `[`FindByName`](#classCrow_1_1Interface_1a24bc83b68f7afdbb736dc4f8f573291a)`(string nameToFind)` | Search a Graphic object in the tree named 'nameToFind'
`public inline void `[`ProcessResize`](#classCrow_1_1Interface_1ad004c4afac00ba623a3e283f0f0f4f76)`(Rectangle bounds)` | 
`public inline bool `[`ProcessMouseMove`](#classCrow_1_1Interface_1ad1482b01ca5ea19f29ebc862772d3a90)`(int x,int y)` | Processes mouse move events from the root container
`public inline bool `[`ProcessMouseButtonUp`](#classCrow_1_1Interface_1a2152177560dfe69e8a8ff10835064623)`(int button)` | 
`public inline bool `[`ProcessMouseButtonDown`](#classCrow_1_1Interface_1a3f0874b1f6b838c8505600907946e2c7)`(int button)` | 
`public inline bool `[`ProcessMouseWheelChanged`](#classCrow_1_1Interface_1a159efbd6b37a4747736a8a144dd03d0f)`(float delta)` | 
`public inline bool `[`ProcessKeyDown`](#classCrow_1_1Interface_1ad9263a6ee949ae9f54eadc6067a1d2f7)`(int Key)` | 
`public inline bool `[`ProcessKeyUp`](#classCrow_1_1Interface_1ae0ab783f7793dd77d68bba423e5d4d13)`(int Key)` | 
`public inline bool `[`ProcessKeyPress`](#classCrow_1_1Interface_1a027eee3b8b88d99b515fe6238e65c837)`(char Key)` | 
`public inline void `[`RegisterClip`](#classCrow_1_1Interface_1a734bbf69ae0f6de0e3f831d3bb0d07be)`(Rectangle r)` | 
`public inline void `[`RegisterForLayouting`](#classCrow_1_1Interface_1aeced78cdf349e9160a25824b55e41235)`(LayoutingType layoutType)` | 
`public inline bool `[`UpdateLayout`](#classCrow_1_1Interface_1a62e370a4793f996203cd8e71e1fc514b)`(LayoutingType layoutType)` | 
`public inline Rectangle `[`ContextCoordinates`](#classCrow_1_1Interface_1a8b80d17879383a845910dd745d64337c)`(Rectangle r)` | 
`public inline Rectangle `[`ScreenCoordinates`](#classCrow_1_1Interface_1a592474b3c039f1ae472a6a12e6d52def)`(Rectangle r)` | 
`public inline Rectangle `[`getSlot`](#classCrow_1_1Interface_1abce467496a9e35f551e9d278c93f7151)`()` | 

## Members

#### `public const int `[`MaxCacheSize`](#classCrow_1_1Interface_1a391a8b917fa3c1806e8a3f4f84f4002b) {#classCrow_1_1Interface_1a391a8b917fa3c1806e8a3f4f84f4002b}

Disable caching for a widget if this threshold is reached

#### `public const int `[`MaxLayoutingTries`](#classCrow_1_1Interface_1af4c3077973824a6f21461bcc386a2f7b) {#classCrow_1_1Interface_1af4c3077973824a6f21461bcc386a2f7b}

Above this count, the layouting is discard from the current update cycle and requeued for the next

#### `public const int `[`MaxDiscardCount`](#classCrow_1_1Interface_1ad33d3acc2b47042af9fef11da00d15aa) {#classCrow_1_1Interface_1ad33d3acc2b47042af9fef11da00d15aa}

Above this count, the layouting is discard for the widget and it will not be rendered on screen

#### `public List< GraphicObject > `[`GraphicTree`](#classCrow_1_1Interface_1affb8ffd24f92cad2f9c32f8bba8d57b2) {#classCrow_1_1Interface_1affb8ffd24f92cad2f9c32f8bba8d57b2}

Graphic Tree of this interface

#### `public byte [] `[`bmp`](#classCrow_1_1Interface_1ae446cdc6908a4998d8459029533ab37f) {#classCrow_1_1Interface_1ae446cdc6908a4998d8459029533ab37f}

[Interface](#classCrow_1_1Interface)'s resulting bitmap

#### `public byte [] `[`dirtyBmp`](#classCrow_1_1Interface_1a294f63601b9627cce3c26208be9d2892) {#classCrow_1_1Interface_1a294f63601b9627cce3c26208be9d2892}

resulting bitmap limited to last redrawn part

#### `public bool `[`IsDirty`](#classCrow_1_1Interface_1aaba0ba7580c54a3a7ab744dc85258302) {#classCrow_1_1Interface_1aaba0ba7580c54a3a7ab744dc85258302}

True when host has to repaint [Interface](#classCrow_1_1Interface)

#### `public Rectangle `[`DirtyRect`](#classCrow_1_1Interface_1acc41ee2819c8065913376d382677a5f5) {#classCrow_1_1Interface_1acc41ee2819c8065913376d382677a5f5}

Coordinate of the dirty bmp on the original bmp

#### `public object `[`LayoutMutex`](#classCrow_1_1Interface_1a48fdf440cf1873632d915e295c7ca747) {#classCrow_1_1Interface_1a48fdf440cf1873632d915e295c7ca747}

Locked for each layouting operation

#### `public object `[`RenderMutex`](#classCrow_1_1Interface_1a8a3d0efa9f74b7bdc63e1df2fc571fbb) {#classCrow_1_1Interface_1a8a3d0efa9f74b7bdc63e1df2fc571fbb}

Sync mutex between host and [Crow](#namespaceCrow) for rendering operations (bmp, dirtyBmp,...)

#### `public object `[`UpdateMutex`](#classCrow_1_1Interface_1a8c63e5dff6b6aa27bd804b230a438aae) {#classCrow_1_1Interface_1a8c63e5dff6b6aa27bd804b230a438aae}

Global lock of the update cycle

#### `public Dictionary< string, object > `[`Ressources`](#classCrow_1_1Interface_1aeeeff3fae4b26ab3519d33883f93c4e3) {#classCrow_1_1Interface_1aeeeff3fae4b26ab3519d33883f93c4e3}

Store loaded resources instances shared among controls to reduce memory footprint

#### `public Queue< `[`LayoutingQueueItem`](#structCrow_1_1LayoutingQueueItem)` > `[`LayoutingQueue`](#classCrow_1_1Interface_1a01c7e42f6b2afaea651ce597d23a1442) {#classCrow_1_1Interface_1a01c7e42f6b2afaea651ce597d23a1442}

The Main layouting queue.

#### `public Queue< `[`LayoutingQueueItem`](#structCrow_1_1LayoutingQueueItem)` > `[`DiscardQueue`](#classCrow_1_1Interface_1ad14ee1184c08f9effdd6f1b0a08b8263) {#classCrow_1_1Interface_1ad14ee1184c08f9effdd6f1b0a08b8263}

Store discarded lqi between two updates

#### `public Queue< GraphicObject > `[`DrawingQueue`](#classCrow_1_1Interface_1ac0027d5495be78cc2469ec73ec590318) {#classCrow_1_1Interface_1ac0027d5495be78cc2469ec73ec590318}

Main drawing queue, holding layouted controls

#### `public string `[`Clipboard`](#classCrow_1_1Interface_1a3409bed9449204c616dbf4487efca966) {#classCrow_1_1Interface_1a3409bed9449204c616dbf4487efca966}

#### `public List< `[`CrowThread`](#classCrow_1_1CrowThread)` > `[`CrowThreads`](#classCrow_1_1Interface_1adc52f102c15f9a44439c58a5c0434255) {#classCrow_1_1Interface_1adc52f102c15f9a44439c58a5c0434255}

#### `public `[`MouseState`](#structCrow_1_1MouseState)` `[`Mouse`](#classCrow_1_1Interface_1a22be265598dd246dabeb14217b1348e3) {#classCrow_1_1Interface_1a22be265598dd246dabeb14217b1348e3}

#### `public `[`KeyboardState`](#structCrow_1_1KeyboardState)` `[`Keyboard`](#classCrow_1_1Interface_1a706e0476af8b0880cd94132ac9f18e6b) {#classCrow_1_1Interface_1a706e0476af8b0880cd94132ac9f18e6b}

#### `public List< LQIList > `[`LQIs`](#classCrow_1_1Interface_1a9f085616242991460f4a2e7c0a016b51) {#classCrow_1_1Interface_1a9f085616242991460f4a2e7c0a016b51}

#### `public inline  `[`Interface`](#classCrow_1_1Interface_1ae6c9109943df86d90ff1cc9a0ca2049a)`()` {#classCrow_1_1Interface_1ae6c9109943df86d90ff1cc9a0ca2049a}

#### `public delegate void `[`LoaderInvoker`](#classCrow_1_1Interface_1a98ce91728eb5a124ddae548511bb5113)`(object instance)` {#classCrow_1_1Interface_1a98ce91728eb5a124ddae548511bb5113}

Default values of properties from GraphicObjects are retrieve from XML Attributes. The reflexion process used to retrieve those values being very slow, it is compiled in MSIL and injected as a dynamic method referenced in the DefaultValuesLoader Dictionnary. The compilation is done on the first object instancing, and is also done for custom widgets

#### `public inline GraphicObject `[`LoadInterface`](#classCrow_1_1Interface_1a823115e7467a6b8118c4a1d3df578d2b)`(string path)` {#classCrow_1_1Interface_1a823115e7467a6b8118c4a1d3df578d2b}

Create an instance of a GraphicObject and add it to the GraphicTree of this [Interface](#classCrow_1_1Interface)

#### `public inline GraphicObject `[`Load`](#classCrow_1_1Interface_1aebe2b14c9fd83c11e9872c9965cde524)`(string path)` {#classCrow_1_1Interface_1aebe2b14c9fd83c11e9872c9965cde524}

Create an instance of a GraphicObject linked to this interface but not added to the GraphicTree

#### `public inline void `[`EnqueueForRepaint`](#classCrow_1_1Interface_1a7a3c2a948cc17bdbf6cc8a7b33f6e0d7)`(GraphicObject g)` {#classCrow_1_1Interface_1a7a3c2a948cc17bdbf6cc8a7b33f6e0d7}

Enqueue Graphic object for Repaint, DrawingQueue is locked because GraphObj's property Set methods could trigger an update from another thread Once in that queue, the layouting of obj and childs is ok, the next step when dequeued is clipping registration

#### `public inline void `[`Update`](#classCrow_1_1Interface_1a0f4b6676501465cc776f2bebfb411044)`()` {#classCrow_1_1Interface_1a0f4b6676501465cc776f2bebfb411044}

Main Update loop, executed in this interface thread, lock the UpdateMutex Steps:

* execute device Repeat events

* Layouting

* Clipping

* Drawing Result: the [Interface](#classCrow_1_1Interface) bitmap is drawn in memory (byte[] bmp) and a dirtyRect and bitmap are available

#### `public inline void `[`AddWidget`](#classCrow_1_1Interface_1a42c6e98aaa0a1f67e4380524e958e641)`(GraphicObject g,bool isOverlay)` {#classCrow_1_1Interface_1a42c6e98aaa0a1f67e4380524e958e641}

Add widget to the Graphic tree of this interface and register it for layouting

#### `public inline void `[`DeleteWidget`](#classCrow_1_1Interface_1abb33ea664c862819057bbdd210c8604e)`(GraphicObject g)` {#classCrow_1_1Interface_1abb33ea664c862819057bbdd210c8604e}

Set visible state of widget to false and remove if from the graphic tree

#### `public inline void `[`ClearInterface`](#classCrow_1_1Interface_1a5673903a28325915112ece7badf161d9)`()` {#classCrow_1_1Interface_1a5673903a28325915112ece7badf161d9}

Remove all Graphic objects from top container

#### `public inline void `[`PutOnTop`](#classCrow_1_1Interface_1a833e9120b96575577a7ec8ed5d01ef28)`(GraphicObject g,bool isOverlay)` {#classCrow_1_1Interface_1a833e9120b96575577a7ec8ed5d01ef28}

Put widget on top of other root widgets

#### `public inline GraphicObject `[`FindByName`](#classCrow_1_1Interface_1a24bc83b68f7afdbb736dc4f8f573291a)`(string nameToFind)` {#classCrow_1_1Interface_1a24bc83b68f7afdbb736dc4f8f573291a}

Search a Graphic object in the tree named 'nameToFind'

#### `public inline void `[`ProcessResize`](#classCrow_1_1Interface_1ad004c4afac00ba623a3e283f0f0f4f76)`(Rectangle bounds)` {#classCrow_1_1Interface_1ad004c4afac00ba623a3e283f0f0f4f76}

#### `public inline bool `[`ProcessMouseMove`](#classCrow_1_1Interface_1ad1482b01ca5ea19f29ebc862772d3a90)`(int x,int y)` {#classCrow_1_1Interface_1ad1482b01ca5ea19f29ebc862772d3a90}

Processes mouse move events from the root container

#### Returns
`true`if mouse is in the interface

#### `public inline bool `[`ProcessMouseButtonUp`](#classCrow_1_1Interface_1a2152177560dfe69e8a8ff10835064623)`(int button)` {#classCrow_1_1Interface_1a2152177560dfe69e8a8ff10835064623}

#### `public inline bool `[`ProcessMouseButtonDown`](#classCrow_1_1Interface_1a3f0874b1f6b838c8505600907946e2c7)`(int button)` {#classCrow_1_1Interface_1a3f0874b1f6b838c8505600907946e2c7}

#### `public inline bool `[`ProcessMouseWheelChanged`](#classCrow_1_1Interface_1a159efbd6b37a4747736a8a144dd03d0f)`(float delta)` {#classCrow_1_1Interface_1a159efbd6b37a4747736a8a144dd03d0f}

#### `public inline bool `[`ProcessKeyDown`](#classCrow_1_1Interface_1ad9263a6ee949ae9f54eadc6067a1d2f7)`(int Key)` {#classCrow_1_1Interface_1ad9263a6ee949ae9f54eadc6067a1d2f7}

#### `public inline bool `[`ProcessKeyUp`](#classCrow_1_1Interface_1ae0ab783f7793dd77d68bba423e5d4d13)`(int Key)` {#classCrow_1_1Interface_1ae0ab783f7793dd77d68bba423e5d4d13}

#### `public inline bool `[`ProcessKeyPress`](#classCrow_1_1Interface_1a027eee3b8b88d99b515fe6238e65c837)`(char Key)` {#classCrow_1_1Interface_1a027eee3b8b88d99b515fe6238e65c837}

#### `public inline void `[`RegisterClip`](#classCrow_1_1Interface_1a734bbf69ae0f6de0e3f831d3bb0d07be)`(Rectangle r)` {#classCrow_1_1Interface_1a734bbf69ae0f6de0e3f831d3bb0d07be}

#### `public inline void `[`RegisterForLayouting`](#classCrow_1_1Interface_1aeced78cdf349e9160a25824b55e41235)`(LayoutingType layoutType)` {#classCrow_1_1Interface_1aeced78cdf349e9160a25824b55e41235}

#### `public inline bool `[`UpdateLayout`](#classCrow_1_1Interface_1a62e370a4793f996203cd8e71e1fc514b)`(LayoutingType layoutType)` {#classCrow_1_1Interface_1a62e370a4793f996203cd8e71e1fc514b}

#### `public inline Rectangle `[`ContextCoordinates`](#classCrow_1_1Interface_1a8b80d17879383a845910dd745d64337c)`(Rectangle r)` {#classCrow_1_1Interface_1a8b80d17879383a845910dd745d64337c}

#### `public inline Rectangle `[`ScreenCoordinates`](#classCrow_1_1Interface_1a592474b3c039f1ae472a6a12e6d52def)`(Rectangle r)` {#classCrow_1_1Interface_1a592474b3c039f1ae472a6a12e6d52def}

#### `public inline Rectangle `[`getSlot`](#classCrow_1_1Interface_1abce467496a9e35f551e9d278c93f7151)`()` {#classCrow_1_1Interface_1abce467496a9e35f551e9d278c93f7151}

# class `Crow::ItemTemplate` {#classCrow_1_1ItemTemplate}

```
class Crow::ItemTemplate
  : public Crow.Instantiator
```  

Derived from [Instantiator](#classCrow_1_1Instantiator) with sub data fetching facilities for hierarchical data access.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public EventHandler `[`Expand`](#classCrow_1_1ItemTemplate_1a08ce02ea55d5792c084307c00e9046fe) | 
`public `[`BooleanTestOnInstance`](#namespaceCrow_1a08839bb13804f21311f5645c46dcb286)` `[`HasSubItems`](#classCrow_1_1ItemTemplate_1a0b5e746ba4a0c5770341c87e020112df) | 
`public inline  `[`ItemTemplate`](#classCrow_1_1ItemTemplate_1a5deb0b4e7dbf4e564d6ae972015cb1ad)`(string path,string _dataType,string _fetchDataMethod)` | 
`public inline  `[`ItemTemplate`](#classCrow_1_1ItemTemplate_1ab51500d37960e05a330ef7718b0fd308)`(Stream ImlFragment,string _dataType,string _fetchDataMethod)` | 
`public inline void `[`CreateExpandDelegate`](#classCrow_1_1ItemTemplate_1a6533aee4ee8c30537371f12ba0540766)`(TemplatedGroup host)` | 

## Members

#### `public EventHandler `[`Expand`](#classCrow_1_1ItemTemplate_1a08ce02ea55d5792c084307c00e9046fe) {#classCrow_1_1ItemTemplate_1a08ce02ea55d5792c084307c00e9046fe}

#### `public `[`BooleanTestOnInstance`](#namespaceCrow_1a08839bb13804f21311f5645c46dcb286)` `[`HasSubItems`](#classCrow_1_1ItemTemplate_1a0b5e746ba4a0c5770341c87e020112df) {#classCrow_1_1ItemTemplate_1a0b5e746ba4a0c5770341c87e020112df}

#### `public inline  `[`ItemTemplate`](#classCrow_1_1ItemTemplate_1a5deb0b4e7dbf4e564d6ae972015cb1ad)`(string path,string _dataType,string _fetchDataMethod)` {#classCrow_1_1ItemTemplate_1a5deb0b4e7dbf4e564d6ae972015cb1ad}

#### `public inline  `[`ItemTemplate`](#classCrow_1_1ItemTemplate_1ab51500d37960e05a330ef7718b0fd308)`(Stream ImlFragment,string _dataType,string _fetchDataMethod)` {#classCrow_1_1ItemTemplate_1ab51500d37960e05a330ef7718b0fd308}

#### `public inline void `[`CreateExpandDelegate`](#classCrow_1_1ItemTemplate_1a6533aee4ee8c30537371f12ba0540766)`(TemplatedGroup host)` {#classCrow_1_1ItemTemplate_1a6533aee4ee8c30537371f12ba0540766}

# class `Crow::KeyboardKeyEventArgs` {#classCrow_1_1KeyboardKeyEventArgs}

```
class Crow::KeyboardKeyEventArgs
  : public EventArgs
```  

Defines the event data for KeyboardDevice events.

Do not cache instances of this type outside their event handler. If necessary, you can clone a KeyboardEventArgs instance using the [KeyboardKeyEventArgs(KeyboardKeyEventArgs)](#classCrow_1_1KeyboardKeyEventArgs_1a65229e9ba220819f6a68bbbbfffbc241) constructor.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs_1af44839d2522acad538d1fe832993d492)`(`[`Key`](#namespaceCrow_1a7845aa9377a91305ec2ae50b8a1ea3a3)` _key,bool _repeat,`[`KeyboardState`](#structCrow_1_1KeyboardState)` _state)` | Constructs a new KeyboardEventArgs instance.
`public inline  `[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs_1a65229e9ba220819f6a68bbbbfffbc241)`(`[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs)` args)` | Constructs a new KeyboardEventArgs instance.

## Members

#### `public inline  `[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs_1af44839d2522acad538d1fe832993d492)`(`[`Key`](#namespaceCrow_1a7845aa9377a91305ec2ae50b8a1ea3a3)` _key,bool _repeat,`[`KeyboardState`](#structCrow_1_1KeyboardState)` _state)` {#classCrow_1_1KeyboardKeyEventArgs_1af44839d2522acad538d1fe832993d492}

Constructs a new KeyboardEventArgs instance.

#### `public inline  `[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs_1a65229e9ba220819f6a68bbbbfffbc241)`(`[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs)` args)` {#classCrow_1_1KeyboardKeyEventArgs_1a65229e9ba220819f6a68bbbbfffbc241}

Constructs a new KeyboardEventArgs instance.

#### Parameters
* `args` An existing KeyboardEventArgs instance to clone.

# class `Crow::KeyPressEventArgs` {#classCrow_1_1KeyPressEventArgs}

```
class Crow::KeyPressEventArgs
  : public EventArgs
```  

Defines the event arguments for KeyPress events. Instances of this class are cached: [KeyPressEventArgs](#classCrow_1_1KeyPressEventArgs) should only be used inside the relevant event, unless manually cloned.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`KeyPressEventArgs`](#classCrow_1_1KeyPressEventArgs_1adadba70742933cf7190303a17a48852e)`(char keyChar)` | Constructs a new instance.

## Members

#### `public inline  `[`KeyPressEventArgs`](#classCrow_1_1KeyPressEventArgs_1adadba70742933cf7190303a17a48852e)`(char keyChar)` {#classCrow_1_1KeyPressEventArgs_1adadba70742933cf7190303a17a48852e}

Constructs a new instance.

#### Parameters
* `keyChar` The ASCII character that was typed.

# class `Crow::Label` {#classCrow_1_1Label}

```
class Crow::Label
  : public Crow.GraphicObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Label`](#classCrow_1_1Label_1abf7de09d0077deabde745f7634d86773)`()` | 
`public inline  `[`Label`](#classCrow_1_1Label_1a773c2f04d48530807f145e71262eb345)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline virtual void `[`OnTextChanged`](#classCrow_1_1Label_1ac8c8aabd075554f5e10432f58fc42e2d)`(Object sender,TextChangeEventArgs e)` | 
`public inline bool `[`MoveLeft`](#classCrow_1_1Label_1a2e2ba4477cd613b663f7529e56fbfa96)`()` | Moves cursor one char to the left.
`public inline bool `[`MoveRight`](#classCrow_1_1Label_1a7e241e6244a2f77793b381e200affc76)`()` | Moves cursor one char to the right.
`public inline void `[`GotoWordStart`](#classCrow_1_1Label_1adab7ed3956ec771222200715c01dcf45)`()` | 
`public inline void `[`GotoWordEnd`](#classCrow_1_1Label_1a1cbde668e29aeb39a41b2d45166aedb1)`()` | 
`public inline void `[`DeleteChar`](#classCrow_1_1Label_1ad968d7184057948cc047e7a5544078f4)`()` | 
`public inline override void `[`onMouseEnter`](#classCrow_1_1Label_1a19de38cf441c2df1c67496cc2fc2636a)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override void `[`onMouseLeave`](#classCrow_1_1Label_1adf8b8988fefa33d4cda7b789fc517eb1)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override void `[`onMouseMove`](#classCrow_1_1Label_1afb61369fbfbe8785d041de48df58e5d2)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override void `[`onMouseDown`](#classCrow_1_1Label_1a9fbe25d7b0d5f4c949bd27eaebe7fc22)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline override void `[`onMouseUp`](#classCrow_1_1Label_1a0dd03b2c8fbf10ffdfe351b5596d7fd1)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline override void `[`onMouseDoubleClick`](#classCrow_1_1Label_1a7ccbc18c7bd0447c7861f9d2fe792b7a)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`protected Rectangle `[`rText`](#classCrow_1_1Label_1afb469a382f4d88f68e181da4cb905d30) | 
`protected float `[`widthRatio`](#classCrow_1_1Label_1a8076b5aff7c4f095fef04345e10ca300) | 
`protected float `[`heightRatio`](#classCrow_1_1Label_1abe46ccab14e4b0d099d0b28c8b1790a7) | 
`protected FontExtents `[`fe`](#classCrow_1_1Label_1a72df72e1b6f14ac141d1df63d9b4e653) | 
`protected TextExtents `[`te`](#classCrow_1_1Label_1a8ea588a59e781084d7408fa57d6589cd) | 
`protected inline void `[`Insert`](#classCrow_1_1Label_1a0c6e58f62671b062871e95ce3632a951)`(string str)` | Insert new string at caret position, should be sure no line break is inside.
`protected inline void `[`InsertLineBreak`](#classCrow_1_1Label_1ab2bdd99bd14f025cc7ad11912d4e5af5)`()` | Insert a line break.
`protected inline override int `[`measureRawSize`](#classCrow_1_1Label_1a2a0491b84aa3f92ef72da4e468b80ca9)`(LayoutingType lt)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1Label_1acc4a5ad88433befb167a4e573e5f736a)`(Context gr)` | 
`protected inline override void `[`onFocused`](#classCrow_1_1Label_1acfa1fc4a92e42792c357bec323c16ed3)`(object sender,EventArgs e)` | 
`protected inline override void `[`onUnfocused`](#classCrow_1_1Label_1a0a05fcd47ef680e955fb7c2faf9a9e28)`(object sender,EventArgs e)` | 

## Members

#### `public inline  `[`Label`](#classCrow_1_1Label_1abf7de09d0077deabde745f7634d86773)`()` {#classCrow_1_1Label_1abf7de09d0077deabde745f7634d86773}

#### `public inline  `[`Label`](#classCrow_1_1Label_1a773c2f04d48530807f145e71262eb345)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Label_1a773c2f04d48530807f145e71262eb345}

#### `public inline virtual void `[`OnTextChanged`](#classCrow_1_1Label_1ac8c8aabd075554f5e10432f58fc42e2d)`(Object sender,TextChangeEventArgs e)` {#classCrow_1_1Label_1ac8c8aabd075554f5e10432f58fc42e2d}

#### `public inline bool `[`MoveLeft`](#classCrow_1_1Label_1a2e2ba4477cd613b663f7529e56fbfa96)`()` {#classCrow_1_1Label_1a2e2ba4477cd613b663f7529e56fbfa96}

Moves cursor one char to the left.

#### Returns
`true` if move succeed

#### `public inline bool `[`MoveRight`](#classCrow_1_1Label_1a7e241e6244a2f77793b381e200affc76)`()` {#classCrow_1_1Label_1a7e241e6244a2f77793b381e200affc76}

Moves cursor one char to the right.

#### Returns
`true` if move succeed

#### `public inline void `[`GotoWordStart`](#classCrow_1_1Label_1adab7ed3956ec771222200715c01dcf45)`()` {#classCrow_1_1Label_1adab7ed3956ec771222200715c01dcf45}

#### `public inline void `[`GotoWordEnd`](#classCrow_1_1Label_1a1cbde668e29aeb39a41b2d45166aedb1)`()` {#classCrow_1_1Label_1a1cbde668e29aeb39a41b2d45166aedb1}

#### `public inline void `[`DeleteChar`](#classCrow_1_1Label_1ad968d7184057948cc047e7a5544078f4)`()` {#classCrow_1_1Label_1ad968d7184057948cc047e7a5544078f4}

#### `public inline override void `[`onMouseEnter`](#classCrow_1_1Label_1a19de38cf441c2df1c67496cc2fc2636a)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Label_1a19de38cf441c2df1c67496cc2fc2636a}

#### `public inline override void `[`onMouseLeave`](#classCrow_1_1Label_1adf8b8988fefa33d4cda7b789fc517eb1)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Label_1adf8b8988fefa33d4cda7b789fc517eb1}

#### `public inline override void `[`onMouseMove`](#classCrow_1_1Label_1afb61369fbfbe8785d041de48df58e5d2)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Label_1afb61369fbfbe8785d041de48df58e5d2}

#### `public inline override void `[`onMouseDown`](#classCrow_1_1Label_1a9fbe25d7b0d5f4c949bd27eaebe7fc22)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1Label_1a9fbe25d7b0d5f4c949bd27eaebe7fc22}

#### `public inline override void `[`onMouseUp`](#classCrow_1_1Label_1a0dd03b2c8fbf10ffdfe351b5596d7fd1)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1Label_1a0dd03b2c8fbf10ffdfe351b5596d7fd1}

#### `public inline override void `[`onMouseDoubleClick`](#classCrow_1_1Label_1a7ccbc18c7bd0447c7861f9d2fe792b7a)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1Label_1a7ccbc18c7bd0447c7861f9d2fe792b7a}

#### `protected Rectangle `[`rText`](#classCrow_1_1Label_1afb469a382f4d88f68e181da4cb905d30) {#classCrow_1_1Label_1afb469a382f4d88f68e181da4cb905d30}

#### `protected float `[`widthRatio`](#classCrow_1_1Label_1a8076b5aff7c4f095fef04345e10ca300) {#classCrow_1_1Label_1a8076b5aff7c4f095fef04345e10ca300}

#### `protected float `[`heightRatio`](#classCrow_1_1Label_1abe46ccab14e4b0d099d0b28c8b1790a7) {#classCrow_1_1Label_1abe46ccab14e4b0d099d0b28c8b1790a7}

#### `protected FontExtents `[`fe`](#classCrow_1_1Label_1a72df72e1b6f14ac141d1df63d9b4e653) {#classCrow_1_1Label_1a72df72e1b6f14ac141d1df63d9b4e653}

#### `protected TextExtents `[`te`](#classCrow_1_1Label_1a8ea588a59e781084d7408fa57d6589cd) {#classCrow_1_1Label_1a8ea588a59e781084d7408fa57d6589cd}

#### `protected inline void `[`Insert`](#classCrow_1_1Label_1a0c6e58f62671b062871e95ce3632a951)`(string str)` {#classCrow_1_1Label_1a0c6e58f62671b062871e95ce3632a951}

Insert new string at caret position, should be sure no line break is inside.

#### Parameters
* `str` String.

#### `protected inline void `[`InsertLineBreak`](#classCrow_1_1Label_1ab2bdd99bd14f025cc7ad11912d4e5af5)`()` {#classCrow_1_1Label_1ab2bdd99bd14f025cc7ad11912d4e5af5}

Insert a line break.

#### `protected inline override int `[`measureRawSize`](#classCrow_1_1Label_1a2a0491b84aa3f92ef72da4e468b80ca9)`(LayoutingType lt)` {#classCrow_1_1Label_1a2a0491b84aa3f92ef72da4e468b80ca9}

#### `protected inline override void `[`onDraw`](#classCrow_1_1Label_1acc4a5ad88433befb167a4e573e5f736a)`(Context gr)` {#classCrow_1_1Label_1acc4a5ad88433befb167a4e573e5f736a}

#### `protected inline override void `[`onFocused`](#classCrow_1_1Label_1acfa1fc4a92e42792c357bec323c16ed3)`(object sender,EventArgs e)` {#classCrow_1_1Label_1acfa1fc4a92e42792c357bec323c16ed3}

#### `protected inline override void `[`onUnfocused`](#classCrow_1_1Label_1a0a05fcd47ef680e955fb7c2faf9a9e28)`(object sender,EventArgs e)` {#classCrow_1_1Label_1a0a05fcd47ef680e955fb7c2faf9a9e28}

# class `Crow::LayoutingEventArgs` {#classCrow_1_1LayoutingEventArgs}

```
class Crow::LayoutingEventArgs
  : public EventArgs
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public LayoutingType `[`LayoutType`](#classCrow_1_1LayoutingEventArgs_1aed4b5bd6edacbaa49dbe27a75eb8b1e1) | 
`public inline  `[`LayoutingEventArgs`](#classCrow_1_1LayoutingEventArgs_1a9e19312d4206a93e2d80cc626ce8c270)`(LayoutingType _layoutType)` | 

## Members

#### `public LayoutingType `[`LayoutType`](#classCrow_1_1LayoutingEventArgs_1aed4b5bd6edacbaa49dbe27a75eb8b1e1) {#classCrow_1_1LayoutingEventArgs_1aed4b5bd6edacbaa49dbe27a75eb8b1e1}

#### `public inline  `[`LayoutingEventArgs`](#classCrow_1_1LayoutingEventArgs_1a9e19312d4206a93e2d80cc626ce8c270)`(LayoutingType _layoutType)` {#classCrow_1_1LayoutingEventArgs_1a9e19312d4206a93e2d80cc626ce8c270}

# class `Crow::LayoutingQueue` {#classCrow_1_1LayoutingQueue}

```
class Crow::LayoutingQueue
  : public LinkedList< LayoutingQueueItem >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`LayoutingQueue`](#classCrow_1_1LayoutingQueue_1af94de5f58365ad9fad5d37d3e55cd983)`()` | 
`public inline void `[`Enqueue`](#classCrow_1_1LayoutingQueue_1a2e493bd1e562b166a6eb88467be2e176)`(LayoutingType _lt,ILayoutable _object)` | 
`public inline void `[`EnqueueAfterParentSizing`](#classCrow_1_1LayoutingQueue_1a025f816a5bc1117a043cc32bd7fccc6e)`(LayoutingType _lt,ILayoutable _object)` | 
`public inline void `[`EnqueueBeforeParentSizing`](#classCrow_1_1LayoutingQueue_1a8fecb2c205305076992dd76d89c995fb)`(LayoutingType _lt,ILayoutable _object)` | 
`public inline void `[`EnqueueAfterThisAndParentSizing`](#classCrow_1_1LayoutingQueue_1acc854f16bdd8a094ef932dda137da652)`(LayoutingType _lt,ILayoutable _object)` | 
`public inline `[`LayoutingQueueItem`](#structCrow_1_1LayoutingQueueItem)` `[`Dequeue`](#classCrow_1_1LayoutingQueue_1a29dfc8bfbfecff199abd426c60292fe9)`()` | 

## Members

#### `public inline  `[`LayoutingQueue`](#classCrow_1_1LayoutingQueue_1af94de5f58365ad9fad5d37d3e55cd983)`()` {#classCrow_1_1LayoutingQueue_1af94de5f58365ad9fad5d37d3e55cd983}

#### `public inline void `[`Enqueue`](#classCrow_1_1LayoutingQueue_1a2e493bd1e562b166a6eb88467be2e176)`(LayoutingType _lt,ILayoutable _object)` {#classCrow_1_1LayoutingQueue_1a2e493bd1e562b166a6eb88467be2e176}

#### `public inline void `[`EnqueueAfterParentSizing`](#classCrow_1_1LayoutingQueue_1a025f816a5bc1117a043cc32bd7fccc6e)`(LayoutingType _lt,ILayoutable _object)` {#classCrow_1_1LayoutingQueue_1a025f816a5bc1117a043cc32bd7fccc6e}

#### `public inline void `[`EnqueueBeforeParentSizing`](#classCrow_1_1LayoutingQueue_1a8fecb2c205305076992dd76d89c995fb)`(LayoutingType _lt,ILayoutable _object)` {#classCrow_1_1LayoutingQueue_1a8fecb2c205305076992dd76d89c995fb}

#### `public inline void `[`EnqueueAfterThisAndParentSizing`](#classCrow_1_1LayoutingQueue_1acc854f16bdd8a094ef932dda137da652)`(LayoutingType _lt,ILayoutable _object)` {#classCrow_1_1LayoutingQueue_1acc854f16bdd8a094ef932dda137da652}

#### `public inline `[`LayoutingQueueItem`](#structCrow_1_1LayoutingQueueItem)` `[`Dequeue`](#classCrow_1_1LayoutingQueue_1a29dfc8bfbfecff199abd426c60292fe9)`()` {#classCrow_1_1LayoutingQueue_1a29dfc8bfbfecff199abd426c60292fe9}

# class `Crow::ListBox` {#classCrow_1_1ListBox}

```
class Crow::ListBox
  : public Crow.TemplatedGroup
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`ListBox`](#classCrow_1_1ListBox_1a431276e4528e50d5a859d108c0689525)`()` | 
`public inline  `[`ListBox`](#classCrow_1_1ListBox_1a0f598d0e4f94f732b7674a4dba6483f7)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 

## Members

#### `public inline  `[`ListBox`](#classCrow_1_1ListBox_1a431276e4528e50d5a859d108c0689525)`()` {#classCrow_1_1ListBox_1a431276e4528e50d5a859d108c0689525}

#### `public inline  `[`ListBox`](#classCrow_1_1ListBox_1a0f598d0e4f94f732b7674a4dba6483f7)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1ListBox_1a0f598d0e4f94f732b7674a4dba6483f7}

# class `Crow::LQIList` {#classCrow_1_1LQIList}

```
class Crow::LQIList
  : public List< LayoutingQueueItem >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `Crow::Menu` {#classCrow_1_1Menu}

```
class Crow::Menu
  : public Crow.TemplatedGroup
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Menu`](#classCrow_1_1Menu_1aa5853043430f948ca008b3ec11788f97)`()` | 
`public inline  `[`Menu`](#classCrow_1_1Menu_1a90d680adf4d586636ae0dcf047f7cbf6)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`AddItem`](#classCrow_1_1Menu_1a4a014ab2edf56b3b03cf738e91208728)`(GraphicObject g)` | 
`public inline override void `[`onMouseLeave`](#classCrow_1_1Menu_1ace2d035d38673348cb48768f56272483)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 

## Members

#### `public inline  `[`Menu`](#classCrow_1_1Menu_1aa5853043430f948ca008b3ec11788f97)`()` {#classCrow_1_1Menu_1aa5853043430f948ca008b3ec11788f97}

#### `public inline  `[`Menu`](#classCrow_1_1Menu_1a90d680adf4d586636ae0dcf047f7cbf6)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Menu_1a90d680adf4d586636ae0dcf047f7cbf6}

#### `public inline override void `[`AddItem`](#classCrow_1_1Menu_1a4a014ab2edf56b3b03cf738e91208728)`(GraphicObject g)` {#classCrow_1_1Menu_1a4a014ab2edf56b3b03cf738e91208728}

#### `public inline override void `[`onMouseLeave`](#classCrow_1_1Menu_1ace2d035d38673348cb48768f56272483)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Menu_1ace2d035d38673348cb48768f56272483}

# class `Crow::MenuItem` {#classCrow_1_1MenuItem}

```
class Crow::MenuItem
  : public Crow.Menu
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`MenuItem`](#classCrow_1_1MenuItem_1a1d598756bc47196295b37889aafea814)`()` | 
`public inline  `[`MenuItem`](#classCrow_1_1MenuItem_1a30741ddfa7e20f4dbd4e4ca4d6771865)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`AddItem`](#classCrow_1_1MenuItem_1a28222ef01af80c58b798a2fc74e9b693)`(GraphicObject g)` | 
`public inline override bool `[`MouseIsIn`](#classCrow_1_1MenuItem_1a7a925f7b16d54c4a773482f410a01ea0)`(Point m)` | 
`public inline override void `[`onMouseEnter`](#classCrow_1_1MenuItem_1a760cda5efe10569aefe6ed241340eb7a)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override void `[`onMouseLeave`](#classCrow_1_1MenuItem_1ade8864f21918f2643ebbd46b1bd69508)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`protected inline virtual void `[`onOpen`](#classCrow_1_1MenuItem_1a04a1fafa7fcbc2543eedafa87ced8ef0)`(object sender,EventArgs e)` | 
`protected inline virtual void `[`onClose`](#classCrow_1_1MenuItem_1a4f26c2fbadad0c9a965ee67b5c7234c3)`(object sender,EventArgs e)` | 

## Members

#### `public inline  `[`MenuItem`](#classCrow_1_1MenuItem_1a1d598756bc47196295b37889aafea814)`()` {#classCrow_1_1MenuItem_1a1d598756bc47196295b37889aafea814}

#### `public inline  `[`MenuItem`](#classCrow_1_1MenuItem_1a30741ddfa7e20f4dbd4e4ca4d6771865)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1MenuItem_1a30741ddfa7e20f4dbd4e4ca4d6771865}

#### `public inline override void `[`AddItem`](#classCrow_1_1MenuItem_1a28222ef01af80c58b798a2fc74e9b693)`(GraphicObject g)` {#classCrow_1_1MenuItem_1a28222ef01af80c58b798a2fc74e9b693}

#### `public inline override bool `[`MouseIsIn`](#classCrow_1_1MenuItem_1a7a925f7b16d54c4a773482f410a01ea0)`(Point m)` {#classCrow_1_1MenuItem_1a7a925f7b16d54c4a773482f410a01ea0}

#### `public inline override void `[`onMouseEnter`](#classCrow_1_1MenuItem_1a760cda5efe10569aefe6ed241340eb7a)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1MenuItem_1a760cda5efe10569aefe6ed241340eb7a}

#### `public inline override void `[`onMouseLeave`](#classCrow_1_1MenuItem_1ade8864f21918f2643ebbd46b1bd69508)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1MenuItem_1ade8864f21918f2643ebbd46b1bd69508}

#### `protected inline virtual void `[`onOpen`](#classCrow_1_1MenuItem_1a04a1fafa7fcbc2543eedafa87ced8ef0)`(object sender,EventArgs e)` {#classCrow_1_1MenuItem_1a04a1fafa7fcbc2543eedafa87ced8ef0}

#### `protected inline virtual void `[`onClose`](#classCrow_1_1MenuItem_1a4f26c2fbadad0c9a965ee67b5c7234c3)`(object sender,EventArgs e)` {#classCrow_1_1MenuItem_1a4f26c2fbadad0c9a965ee67b5c7234c3}

# class `Crow::MessageBox` {#classCrow_1_1MessageBox}

```
class Crow::MessageBox
  : public Crow.Window
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`MessageBox`](#classCrow_1_1MessageBox_1a343ef8e93815890da6603e218506ae4f)`()` | 
`public inline  `[`MessageBox`](#classCrow_1_1MessageBox_1a11f297e2939c1c7f572eb0be18f56a54)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`protected inline override void `[`loadTemplate`](#classCrow_1_1MessageBox_1a08063d08a7917dfbb019c417e27179d9)`(GraphicObject template)` | 

## Members

#### `public inline  `[`MessageBox`](#classCrow_1_1MessageBox_1a343ef8e93815890da6603e218506ae4f)`()` {#classCrow_1_1MessageBox_1a343ef8e93815890da6603e218506ae4f}

#### `public inline  `[`MessageBox`](#classCrow_1_1MessageBox_1a11f297e2939c1c7f572eb0be18f56a54)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1MessageBox_1a11f297e2939c1c7f572eb0be18f56a54}

#### `protected inline override void `[`loadTemplate`](#classCrow_1_1MessageBox_1a08063d08a7917dfbb019c417e27179d9)`(GraphicObject template)` {#classCrow_1_1MessageBox_1a08063d08a7917dfbb019c417e27179d9}

# class `Crow::MouseButtonEventArgs` {#classCrow_1_1MouseButtonEventArgs}

```
class Crow::MouseButtonEventArgs
  : public Crow.MouseEventArgs
```  

Defines the event data for MouseDevice.ButtonDown and MouseDevice.ButtonUp events.

Do not cache instances of this type outside their event handler. If necessary, you can clone an instance using the [MouseButtonEventArgs(MouseButtonEventArgs)](#classCrow_1_1MouseButtonEventArgs_1aaf36daebde2d4343f8457bd086534005) constructor.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs_1a0607125e91bad7e84dffd1332bd74132)`()` | Constructs a new [MouseButtonEventArgs](#classCrow_1_1MouseButtonEventArgs) instance.
`public inline  `[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs_1a3cf406eeecf8432c943c492d0fd584cf)`(int x,int y,`[`MouseButton`](#namespaceCrow_1ab75a6ce3788c6add50600d6b392b0bb4)` button,bool pressed)` | Constructs a new [MouseButtonEventArgs](#classCrow_1_1MouseButtonEventArgs) instance.
`public inline  `[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs_1aaf36daebde2d4343f8457bd086534005)`(`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` args)` | Constructs a new [MouseButtonEventArgs](#classCrow_1_1MouseButtonEventArgs) instance.

## Members

#### `public inline  `[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs_1a0607125e91bad7e84dffd1332bd74132)`()` {#classCrow_1_1MouseButtonEventArgs_1a0607125e91bad7e84dffd1332bd74132}

Constructs a new [MouseButtonEventArgs](#classCrow_1_1MouseButtonEventArgs) instance.

#### `public inline  `[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs_1a3cf406eeecf8432c943c492d0fd584cf)`(int x,int y,`[`MouseButton`](#namespaceCrow_1ab75a6ce3788c6add50600d6b392b0bb4)` button,bool pressed)` {#classCrow_1_1MouseButtonEventArgs_1a3cf406eeecf8432c943c492d0fd584cf}

Constructs a new [MouseButtonEventArgs](#classCrow_1_1MouseButtonEventArgs) instance.

#### Parameters
* `x` The X position.

* `y` The Y position.

* `button` The mouse button for the event.

* `pressed` The current state of the button.

#### `public inline  `[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs_1aaf36daebde2d4343f8457bd086534005)`(`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` args)` {#classCrow_1_1MouseButtonEventArgs_1aaf36daebde2d4343f8457bd086534005}

Constructs a new [MouseButtonEventArgs](#classCrow_1_1MouseButtonEventArgs) instance.

#### Parameters
* `args` The [MouseButtonEventArgs](#classCrow_1_1MouseButtonEventArgs) instance to clone.

# class `Crow::MouseCursorChangedEventArgs` {#classCrow_1_1MouseCursorChangedEventArgs}

```
class Crow::MouseCursorChangedEventArgs
  : public EventArgs
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public XCursor `[`NewCursor`](#classCrow_1_1MouseCursorChangedEventArgs_1a33abe0b80f8ad83b8403dbae6ab772ec) | 
`public inline  `[`MouseCursorChangedEventArgs`](#classCrow_1_1MouseCursorChangedEventArgs_1ab138c05ffec9a7f86080801c3e5931dd)`(XCursor newCursor)` | 

## Members

#### `public XCursor `[`NewCursor`](#classCrow_1_1MouseCursorChangedEventArgs_1a33abe0b80f8ad83b8403dbae6ab772ec) {#classCrow_1_1MouseCursorChangedEventArgs_1a33abe0b80f8ad83b8403dbae6ab772ec}

#### `public inline  `[`MouseCursorChangedEventArgs`](#classCrow_1_1MouseCursorChangedEventArgs_1ab138c05ffec9a7f86080801c3e5931dd)`(XCursor newCursor)` {#classCrow_1_1MouseCursorChangedEventArgs_1ab138c05ffec9a7f86080801c3e5931dd}

# class `Crow::MouseEventArgs` {#classCrow_1_1MouseEventArgs}

```
class Crow::MouseEventArgs
  : public EventArgs
```  

Defines the event data for MouseDevice events.

Do not cache instances of this type outside their event handler. If necessary, you can clone an instance using the [MouseEventArgs(MouseEventArgs)](#classCrow_1_1MouseEventArgs_1a37e7b67b655faa99c03f07d56de7317e) constructor.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`MouseEventArgs`](#classCrow_1_1MouseEventArgs_1a9c70280632ece7411cab81bec13f71e7)`()` | Constructs a new instance.
`public inline  `[`MouseEventArgs`](#classCrow_1_1MouseEventArgs_1a118162ae4a5ca8922c413152133a27ea)`(int x,int y)` | Constructs a new instance.
`public inline  `[`MouseEventArgs`](#classCrow_1_1MouseEventArgs_1a37e7b67b655faa99c03f07d56de7317e)`(`[`MouseEventArgs`](#classCrow_1_1MouseEventArgs)` args)` | Constructs a new instance.

## Members

#### `public inline  `[`MouseEventArgs`](#classCrow_1_1MouseEventArgs_1a9c70280632ece7411cab81bec13f71e7)`()` {#classCrow_1_1MouseEventArgs_1a9c70280632ece7411cab81bec13f71e7}

Constructs a new instance.

#### `public inline  `[`MouseEventArgs`](#classCrow_1_1MouseEventArgs_1a118162ae4a5ca8922c413152133a27ea)`(int x,int y)` {#classCrow_1_1MouseEventArgs_1a118162ae4a5ca8922c413152133a27ea}

Constructs a new instance.

#### Parameters
* `x` The X position.

* `y` The Y position.

#### `public inline  `[`MouseEventArgs`](#classCrow_1_1MouseEventArgs_1a37e7b67b655faa99c03f07d56de7317e)`(`[`MouseEventArgs`](#classCrow_1_1MouseEventArgs)` args)` {#classCrow_1_1MouseEventArgs_1a37e7b67b655faa99c03f07d56de7317e}

Constructs a new instance.

#### Parameters
* `args` The [MouseEventArgs](#classCrow_1_1MouseEventArgs) instance to clone.

# class `Crow::MouseMoveEventArgs` {#classCrow_1_1MouseMoveEventArgs}

```
class Crow::MouseMoveEventArgs
  : public Crow.MouseEventArgs
```  

Defines the event data for MouseDevice.Move events.

Do not cache instances of this type outside their event handler. If necessary, you can clone an instance using the [MouseMoveEventArgs(MouseMoveEventArgs)](#classCrow_1_1MouseMoveEventArgs_1a870e6962c5eddc08f7e4ccb4e4028d03) constructor.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs_1a1279a7f339addd55e2e20503691dd15d)`()` | Constructs a new [MouseMoveEventArgs](#classCrow_1_1MouseMoveEventArgs) instance.
`public inline  `[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs_1ac9b5306798e6194bcb6dc0eb3eeac805)`(int x,int y,int xDelta,int yDelta)` | Constructs a new [MouseMoveEventArgs](#classCrow_1_1MouseMoveEventArgs) instance.
`public inline  `[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs_1a870e6962c5eddc08f7e4ccb4e4028d03)`(`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` args)` | Constructs a new [MouseMoveEventArgs](#classCrow_1_1MouseMoveEventArgs) instance.

## Members

#### `public inline  `[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs_1a1279a7f339addd55e2e20503691dd15d)`()` {#classCrow_1_1MouseMoveEventArgs_1a1279a7f339addd55e2e20503691dd15d}

Constructs a new [MouseMoveEventArgs](#classCrow_1_1MouseMoveEventArgs) instance.

#### `public inline  `[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs_1ac9b5306798e6194bcb6dc0eb3eeac805)`(int x,int y,int xDelta,int yDelta)` {#classCrow_1_1MouseMoveEventArgs_1ac9b5306798e6194bcb6dc0eb3eeac805}

Constructs a new [MouseMoveEventArgs](#classCrow_1_1MouseMoveEventArgs) instance.

#### Parameters
* `x` The X position.

* `y` The Y position.

* `xDelta` The change in X position produced by this event.

* `yDelta` The change in Y position produced by this event.

#### `public inline  `[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs_1a870e6962c5eddc08f7e4ccb4e4028d03)`(`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` args)` {#classCrow_1_1MouseMoveEventArgs_1a870e6962c5eddc08f7e4ccb4e4028d03}

Constructs a new [MouseMoveEventArgs](#classCrow_1_1MouseMoveEventArgs) instance.

#### Parameters
* `args` The [MouseMoveEventArgs](#classCrow_1_1MouseMoveEventArgs) instance to clone.

# class `Crow::MouseWheelEventArgs` {#classCrow_1_1MouseWheelEventArgs}

```
class Crow::MouseWheelEventArgs
  : public Crow.MouseEventArgs
```  

Defines the event data for MouseDevice.WheelChanged events.

Do not cache instances of this type outside their event handler. If necessary, you can clone an instance using the [MouseWheelEventArgs(MouseWheelEventArgs)](#classCrow_1_1MouseWheelEventArgs_1aee84e44c684aee1df97ca48681589114) constructor.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs_1a77dce530fe5533b32591c0a56f73d73d)`()` | Constructs a new [MouseWheelEventArgs](#classCrow_1_1MouseWheelEventArgs) instance.
`public inline  `[`MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs_1acb02ebbdd8ce8931418687db538b5c22)`(int x,int y,int value,int delta)` | Constructs a new [MouseWheelEventArgs](#classCrow_1_1MouseWheelEventArgs) instance.
`public inline  `[`MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs_1aee84e44c684aee1df97ca48681589114)`(`[`MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs)` args)` | Constructs a new [MouseWheelEventArgs](#classCrow_1_1MouseWheelEventArgs) instance.

## Members

#### `public inline  `[`MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs_1a77dce530fe5533b32591c0a56f73d73d)`()` {#classCrow_1_1MouseWheelEventArgs_1a77dce530fe5533b32591c0a56f73d73d}

Constructs a new [MouseWheelEventArgs](#classCrow_1_1MouseWheelEventArgs) instance.

#### `public inline  `[`MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs_1acb02ebbdd8ce8931418687db538b5c22)`(int x,int y,int value,int delta)` {#classCrow_1_1MouseWheelEventArgs_1acb02ebbdd8ce8931418687db538b5c22}

Constructs a new [MouseWheelEventArgs](#classCrow_1_1MouseWheelEventArgs) instance.

#### Parameters
* `x` The X position.

* `y` The Y position.

* `value` The value of the wheel.

* `delta` The change in value of the wheel for this event.

#### `public inline  `[`MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs_1aee84e44c684aee1df97ca48681589114)`(`[`MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs)` args)` {#classCrow_1_1MouseWheelEventArgs_1aee84e44c684aee1df97ca48681589114}

Constructs a new [MouseWheelEventArgs](#classCrow_1_1MouseWheelEventArgs) instance.

#### Parameters
* `args` The [MouseWheelEventArgs](#classCrow_1_1MouseWheelEventArgs) instance to clone.

# class `Crow::NumericControl` {#classCrow_1_1NumericControl}

```
class Crow::NumericControl
  : public Crow.TemplatedControl
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`NumericControl`](#classCrow_1_1NumericControl_1aeb3ba51d6e38164f278499d4e2450fc1)`()` | 
`public inline  `[`NumericControl`](#classCrow_1_1NumericControl_1a9eab8ef798406d31ae884cacaf32fc82)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 

## Members

#### `public inline  `[`NumericControl`](#classCrow_1_1NumericControl_1aeb3ba51d6e38164f278499d4e2450fc1)`()` {#classCrow_1_1NumericControl_1aeb3ba51d6e38164f278499d4e2450fc1}

#### `public inline  `[`NumericControl`](#classCrow_1_1NumericControl_1a9eab8ef798406d31ae884cacaf32fc82)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1NumericControl_1a9eab8ef798406d31ae884cacaf32fc82}

# class `Crow::PerformanceMeasure` {#classCrow_1_1PerformanceMeasure}

```
class Crow::PerformanceMeasure
  : public Crow.IValueChange
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Stopwatch `[`timer`](#classCrow_1_1PerformanceMeasure_1a7db68247b719ba45a7aa63eba646a14d) | 
`public string `[`Name`](#classCrow_1_1PerformanceMeasure_1a4fd3b98b903c12025e225539cef02095) | 
`public long `[`current`](#classCrow_1_1PerformanceMeasure_1a227021e74c4707b60a5f41e700112661) | 
`public long `[`cancelLimit`](#classCrow_1_1PerformanceMeasure_1ab56a77cf99a9a245334cfd0cddcb0f62) | 
`public inline virtual void `[`NotifyValueChanged`](#classCrow_1_1PerformanceMeasure_1a0ac510f021d553bfae83d52fec2c2703)`(string MemberName,object _value)` | 
`public inline  `[`PerformanceMeasure`](#classCrow_1_1PerformanceMeasure_1a6867706649008ca319d72d32c616b674)`(string name,long _cancelLimit)` | 
`public inline void `[`StartCycle`](#classCrow_1_1PerformanceMeasure_1a937c1915a799d65bd558172b682afc87)`()` | 
`public inline void `[`StopCycle`](#classCrow_1_1PerformanceMeasure_1afc4fd5c4de99ce5d8e0d16c863f5b6a7)`()` | 
`public inline void `[`NotifyChanges`](#classCrow_1_1PerformanceMeasure_1a17f9dc0f7b48e8e3ce1a9ba2aac5f628)`()` | 

## Members

#### `public Stopwatch `[`timer`](#classCrow_1_1PerformanceMeasure_1a7db68247b719ba45a7aa63eba646a14d) {#classCrow_1_1PerformanceMeasure_1a7db68247b719ba45a7aa63eba646a14d}

#### `public string `[`Name`](#classCrow_1_1PerformanceMeasure_1a4fd3b98b903c12025e225539cef02095) {#classCrow_1_1PerformanceMeasure_1a4fd3b98b903c12025e225539cef02095}

#### `public long `[`current`](#classCrow_1_1PerformanceMeasure_1a227021e74c4707b60a5f41e700112661) {#classCrow_1_1PerformanceMeasure_1a227021e74c4707b60a5f41e700112661}

#### `public long `[`cancelLimit`](#classCrow_1_1PerformanceMeasure_1ab56a77cf99a9a245334cfd0cddcb0f62) {#classCrow_1_1PerformanceMeasure_1ab56a77cf99a9a245334cfd0cddcb0f62}

#### `public inline virtual void `[`NotifyValueChanged`](#classCrow_1_1PerformanceMeasure_1a0ac510f021d553bfae83d52fec2c2703)`(string MemberName,object _value)` {#classCrow_1_1PerformanceMeasure_1a0ac510f021d553bfae83d52fec2c2703}

#### `public inline  `[`PerformanceMeasure`](#classCrow_1_1PerformanceMeasure_1a6867706649008ca319d72d32c616b674)`(string name,long _cancelLimit)` {#classCrow_1_1PerformanceMeasure_1a6867706649008ca319d72d32c616b674}

#### `public inline void `[`StartCycle`](#classCrow_1_1PerformanceMeasure_1a937c1915a799d65bd558172b682afc87)`()` {#classCrow_1_1PerformanceMeasure_1a937c1915a799d65bd558172b682afc87}

#### `public inline void `[`StopCycle`](#classCrow_1_1PerformanceMeasure_1afc4fd5c4de99ce5d8e0d16c863f5b6a7)`()` {#classCrow_1_1PerformanceMeasure_1afc4fd5c4de99ce5d8e0d16c863f5b6a7}

#### `public inline void `[`NotifyChanges`](#classCrow_1_1PerformanceMeasure_1a17f9dc0f7b48e8e3ce1a9ba2aac5f628)`()` {#classCrow_1_1PerformanceMeasure_1a17f9dc0f7b48e8e3ce1a9ba2aac5f628}

# class `Crow::Picture` {#classCrow_1_1Picture}

```
class Crow::Picture
  : public Crow.Fill
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public string `[`Path`](#classCrow_1_1Picture_1ad9ba8a84fc3f4ac05497298bf44fb1e9) | 
`public Size `[`Dimensions`](#classCrow_1_1Picture_1ab7bfd9bcba0f7d426abc2457dbddef4d) | 
`public bool `[`KeepProportions`](#classCrow_1_1Picture_1ad52e98b855c96cc4bac883caf7820f04) | 
`public bool `[`Scaled`](#classCrow_1_1Picture_1aa1f72f133736267cea5e68340756d36e) | 
`public inline  `[`Picture`](#classCrow_1_1Picture_1ab8d6220f078e1f8116bc509c88415a14)`()` | 
`public inline  `[`Picture`](#classCrow_1_1Picture_1ae84c38280d17a1bccc4a1f3a106d8286)`(string path)` | 
`public inline void `[`LoadImage`](#classCrow_1_1Picture_1a1e410675cc491043a882d026e73ddef6)`(string path)` | 
`public abstract void `[`Paint`](#classCrow_1_1Picture_1a4a2f1aacbf6937831049fd07231013f4)`(Context ctx,Rectangle rect,string subPart)` | 
`public inline override string `[`ToString`](#classCrow_1_1Picture_1ab5aa3c7084a5461febd192e56f2a64e0)`()` | 
`protected abstract void `[`loadFromStream`](#classCrow_1_1Picture_1a9f157a21d54381597d9d918e1dc0f9c9)`(Stream stream)` | 

## Members

#### `public string `[`Path`](#classCrow_1_1Picture_1ad9ba8a84fc3f4ac05497298bf44fb1e9) {#classCrow_1_1Picture_1ad9ba8a84fc3f4ac05497298bf44fb1e9}

#### `public Size `[`Dimensions`](#classCrow_1_1Picture_1ab7bfd9bcba0f7d426abc2457dbddef4d) {#classCrow_1_1Picture_1ab7bfd9bcba0f7d426abc2457dbddef4d}

#### `public bool `[`KeepProportions`](#classCrow_1_1Picture_1ad52e98b855c96cc4bac883caf7820f04) {#classCrow_1_1Picture_1ad52e98b855c96cc4bac883caf7820f04}

#### `public bool `[`Scaled`](#classCrow_1_1Picture_1aa1f72f133736267cea5e68340756d36e) {#classCrow_1_1Picture_1aa1f72f133736267cea5e68340756d36e}

#### `public inline  `[`Picture`](#classCrow_1_1Picture_1ab8d6220f078e1f8116bc509c88415a14)`()` {#classCrow_1_1Picture_1ab8d6220f078e1f8116bc509c88415a14}

#### `public inline  `[`Picture`](#classCrow_1_1Picture_1ae84c38280d17a1bccc4a1f3a106d8286)`(string path)` {#classCrow_1_1Picture_1ae84c38280d17a1bccc4a1f3a106d8286}

#### `public inline void `[`LoadImage`](#classCrow_1_1Picture_1a1e410675cc491043a882d026e73ddef6)`(string path)` {#classCrow_1_1Picture_1a1e410675cc491043a882d026e73ddef6}

#### `public abstract void `[`Paint`](#classCrow_1_1Picture_1a4a2f1aacbf6937831049fd07231013f4)`(Context ctx,Rectangle rect,string subPart)` {#classCrow_1_1Picture_1a4a2f1aacbf6937831049fd07231013f4}

#### `public inline override string `[`ToString`](#classCrow_1_1Picture_1ab5aa3c7084a5461febd192e56f2a64e0)`()` {#classCrow_1_1Picture_1ab5aa3c7084a5461febd192e56f2a64e0}

#### `protected abstract void `[`loadFromStream`](#classCrow_1_1Picture_1a9f157a21d54381597d9d918e1dc0f9c9)`(Stream stream)` {#classCrow_1_1Picture_1a9f157a21d54381597d9d918e1dc0f9c9}

# class `Crow::Popper` {#classCrow_1_1Popper}

```
class Crow::Popper
  : public Crow.TemplatedContainer
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Popper`](#classCrow_1_1Popper_1abe5089ea05588e89df8086e5851274a0)`()` | 
`public inline  `[`Popper`](#classCrow_1_1Popper_1ae07f59dd172c1e72ef7a36c8633bfa01)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`onMouseClick`](#classCrow_1_1Popper_1aff6f91d681c4e8b1890ede6db6acf4c5)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline override void `[`onMouseLeave`](#classCrow_1_1Popper_1a05defdb81e88b7d7f7d792fae0b3f6c6)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override bool `[`MouseIsIn`](#classCrow_1_1Popper_1abcc721757b30a8cb8d27bc4758c30983)`(Point m)` | 
`public inline override void `[`checkHoverWidget`](#classCrow_1_1Popper_1af760e080c623e2b08d8bbb8e1917fc05)`(`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline virtual void `[`onPop`](#classCrow_1_1Popper_1a6eceed2b6fda46270f39eb94981c4c92)`(object sender,EventArgs e)` | 
`public inline virtual void `[`onUnpop`](#classCrow_1_1Popper_1a69482b63a4153cb7ea53abdfaeeac768)`(object sender,EventArgs e)` | 
`protected inline void `[`_content_LayoutChanged`](#classCrow_1_1Popper_1ae552ed6bc9428dd10ab13c4b20480e3d)`(object sender,LayoutingEventArgs e)` | 
`protected inline override void `[`Dispose`](#classCrow_1_1Popper_1a269f8573fdb507fbaf6e1841920f122f)`(bool disposing)` | 

## Members

#### `public inline  `[`Popper`](#classCrow_1_1Popper_1abe5089ea05588e89df8086e5851274a0)`()` {#classCrow_1_1Popper_1abe5089ea05588e89df8086e5851274a0}

#### `public inline  `[`Popper`](#classCrow_1_1Popper_1ae07f59dd172c1e72ef7a36c8633bfa01)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Popper_1ae07f59dd172c1e72ef7a36c8633bfa01}

#### `public inline override void `[`onMouseClick`](#classCrow_1_1Popper_1aff6f91d681c4e8b1890ede6db6acf4c5)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1Popper_1aff6f91d681c4e8b1890ede6db6acf4c5}

#### `public inline override void `[`onMouseLeave`](#classCrow_1_1Popper_1a05defdb81e88b7d7f7d792fae0b3f6c6)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Popper_1a05defdb81e88b7d7f7d792fae0b3f6c6}

#### `public inline override bool `[`MouseIsIn`](#classCrow_1_1Popper_1abcc721757b30a8cb8d27bc4758c30983)`(Point m)` {#classCrow_1_1Popper_1abcc721757b30a8cb8d27bc4758c30983}

#### `public inline override void `[`checkHoverWidget`](#classCrow_1_1Popper_1af760e080c623e2b08d8bbb8e1917fc05)`(`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Popper_1af760e080c623e2b08d8bbb8e1917fc05}

#### `public inline virtual void `[`onPop`](#classCrow_1_1Popper_1a6eceed2b6fda46270f39eb94981c4c92)`(object sender,EventArgs e)` {#classCrow_1_1Popper_1a6eceed2b6fda46270f39eb94981c4c92}

#### `public inline virtual void `[`onUnpop`](#classCrow_1_1Popper_1a69482b63a4153cb7ea53abdfaeeac768)`(object sender,EventArgs e)` {#classCrow_1_1Popper_1a69482b63a4153cb7ea53abdfaeeac768}

#### `protected inline void `[`_content_LayoutChanged`](#classCrow_1_1Popper_1ae552ed6bc9428dd10ab13c4b20480e3d)`(object sender,LayoutingEventArgs e)` {#classCrow_1_1Popper_1ae552ed6bc9428dd10ab13c4b20480e3d}

#### `protected inline override void `[`Dispose`](#classCrow_1_1Popper_1a269f8573fdb507fbaf6e1841920f122f)`(bool disposing)` {#classCrow_1_1Popper_1a269f8573fdb507fbaf6e1841920f122f}

# class `Crow::PrivateContainer` {#classCrow_1_1PrivateContainer}

```
class Crow::PrivateContainer
  : public Crow.GraphicObject
```  

Implement drawing and layouting for a single child, but does not implement IXmlSerialisation to allow reuse of container behaviour for widgets that have other xml hierarchy: example TemplatedControl may have 3 children (template,templateItem,content) but behave exactely as a container for layouting and drawing

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`PrivateContainer`](#classCrow_1_1PrivateContainer_1ae5c9992b6586256022621c946a402ffc)`()` | 
`public inline  `[`PrivateContainer`](#classCrow_1_1PrivateContainer_1acdb23151c52cf9922010a5dc733ae571)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override GraphicObject `[`FindByName`](#classCrow_1_1PrivateContainer_1a79d89aef48a0a5a0c4fd494e069d964f)`(string nameToFind)` | 
`public inline override bool `[`Contains`](#classCrow_1_1PrivateContainer_1a22b2c14b4f1342726082909b78384168)`(GraphicObject goToFind)` | 
`public inline override void `[`OnDataSourceChanged`](#classCrow_1_1PrivateContainer_1a55e9d682dfc4e175c5e63ac0c7819809)`(object sender,DataSourceChangeEventArgs e)` | 
`public inline override bool `[`UpdateLayout`](#classCrow_1_1PrivateContainer_1a1a6d25c4bbba1f3f013ccf73ee11beff)`(LayoutingType layoutType)` | 
`public inline override void `[`OnLayoutChanges`](#classCrow_1_1PrivateContainer_1a6983ddec88ad3144efa96239aad45ced)`(LayoutingType layoutType)` | 
`public inline virtual void `[`OnChildLayoutChanges`](#classCrow_1_1PrivateContainer_1a2178da3ab75033bc4f21cfb2b3faf7ec)`(object sender,LayoutingEventArgs arg)` | 
`public inline override void `[`checkHoverWidget`](#classCrow_1_1PrivateContainer_1a5ac7d3ec7c44fd7cb6fdb0237cf521f9)`(`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`protected GraphicObject `[`child`](#classCrow_1_1PrivateContainer_1ad6951ed149aa1aa98ed07a60444c392e) | 
`protected inline override void `[`onDraw`](#classCrow_1_1PrivateContainer_1a6cac5ed45d3810d87e9c07c57f4cde75)`(Context gr)` | 
`protected inline override void `[`UpdateCache`](#classCrow_1_1PrivateContainer_1a1cec91713f70159508f0d34fd6d08130)`(Context ctx)` | 
`protected inline override void `[`Dispose`](#classCrow_1_1PrivateContainer_1a0603153373a73a70eb2dd91ba141ce12)`(bool disposing)` | 

## Members

#### `public inline  `[`PrivateContainer`](#classCrow_1_1PrivateContainer_1ae5c9992b6586256022621c946a402ffc)`()` {#classCrow_1_1PrivateContainer_1ae5c9992b6586256022621c946a402ffc}

#### `public inline  `[`PrivateContainer`](#classCrow_1_1PrivateContainer_1acdb23151c52cf9922010a5dc733ae571)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1PrivateContainer_1acdb23151c52cf9922010a5dc733ae571}

#### `public inline override GraphicObject `[`FindByName`](#classCrow_1_1PrivateContainer_1a79d89aef48a0a5a0c4fd494e069d964f)`(string nameToFind)` {#classCrow_1_1PrivateContainer_1a79d89aef48a0a5a0c4fd494e069d964f}

#### `public inline override bool `[`Contains`](#classCrow_1_1PrivateContainer_1a22b2c14b4f1342726082909b78384168)`(GraphicObject goToFind)` {#classCrow_1_1PrivateContainer_1a22b2c14b4f1342726082909b78384168}

#### `public inline override void `[`OnDataSourceChanged`](#classCrow_1_1PrivateContainer_1a55e9d682dfc4e175c5e63ac0c7819809)`(object sender,DataSourceChangeEventArgs e)` {#classCrow_1_1PrivateContainer_1a55e9d682dfc4e175c5e63ac0c7819809}

#### `public inline override bool `[`UpdateLayout`](#classCrow_1_1PrivateContainer_1a1a6d25c4bbba1f3f013ccf73ee11beff)`(LayoutingType layoutType)` {#classCrow_1_1PrivateContainer_1a1a6d25c4bbba1f3f013ccf73ee11beff}

#### `public inline override void `[`OnLayoutChanges`](#classCrow_1_1PrivateContainer_1a6983ddec88ad3144efa96239aad45ced)`(LayoutingType layoutType)` {#classCrow_1_1PrivateContainer_1a6983ddec88ad3144efa96239aad45ced}

#### `public inline virtual void `[`OnChildLayoutChanges`](#classCrow_1_1PrivateContainer_1a2178da3ab75033bc4f21cfb2b3faf7ec)`(object sender,LayoutingEventArgs arg)` {#classCrow_1_1PrivateContainer_1a2178da3ab75033bc4f21cfb2b3faf7ec}

#### `public inline override void `[`checkHoverWidget`](#classCrow_1_1PrivateContainer_1a5ac7d3ec7c44fd7cb6fdb0237cf521f9)`(`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1PrivateContainer_1a5ac7d3ec7c44fd7cb6fdb0237cf521f9}

#### `protected GraphicObject `[`child`](#classCrow_1_1PrivateContainer_1ad6951ed149aa1aa98ed07a60444c392e) {#classCrow_1_1PrivateContainer_1ad6951ed149aa1aa98ed07a60444c392e}

#### `protected inline override void `[`onDraw`](#classCrow_1_1PrivateContainer_1a6cac5ed45d3810d87e9c07c57f4cde75)`(Context gr)` {#classCrow_1_1PrivateContainer_1a6cac5ed45d3810d87e9c07c57f4cde75}

#### `protected inline override void `[`UpdateCache`](#classCrow_1_1PrivateContainer_1a1cec91713f70159508f0d34fd6d08130)`(Context ctx)` {#classCrow_1_1PrivateContainer_1a1cec91713f70159508f0d34fd6d08130}

#### `protected inline override void `[`Dispose`](#classCrow_1_1PrivateContainer_1a0603153373a73a70eb2dd91ba141ce12)`(bool disposing)` {#classCrow_1_1PrivateContainer_1a0603153373a73a70eb2dd91ba141ce12}

# class `Crow::ProgressBar` {#classCrow_1_1ProgressBar}

```
class Crow::ProgressBar
  : public Crow.NumericControl
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`ProgressBar`](#classCrow_1_1ProgressBar_1a53d25a55a622b19852bf6205db97f645)`()` | 
`public inline  `[`ProgressBar`](#classCrow_1_1ProgressBar_1acf7c1e8bfce17f118398ee903f6c5091)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`protected inline override void `[`loadTemplate`](#classCrow_1_1ProgressBar_1acc5cf9606fb354769d52a8655bf85983)`(GraphicObject template)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1ProgressBar_1a5de9065d981693c56e490fce30b79d7a)`(Context gr)` | 

## Members

#### `public inline  `[`ProgressBar`](#classCrow_1_1ProgressBar_1a53d25a55a622b19852bf6205db97f645)`()` {#classCrow_1_1ProgressBar_1a53d25a55a622b19852bf6205db97f645}

#### `public inline  `[`ProgressBar`](#classCrow_1_1ProgressBar_1acf7c1e8bfce17f118398ee903f6c5091)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1ProgressBar_1acf7c1e8bfce17f118398ee903f6c5091}

#### `protected inline override void `[`loadTemplate`](#classCrow_1_1ProgressBar_1acc5cf9606fb354769d52a8655bf85983)`(GraphicObject template)` {#classCrow_1_1ProgressBar_1acc5cf9606fb354769d52a8655bf85983}

#### `protected inline override void `[`onDraw`](#classCrow_1_1ProgressBar_1a5de9065d981693c56e490fce30b79d7a)`(Context gr)` {#classCrow_1_1ProgressBar_1a5de9065d981693c56e490fce30b79d7a}

# class `Crow::RadioButton` {#classCrow_1_1RadioButton}

```
class Crow::RadioButton
  : public Crow.TemplatedControl
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`RadioButton`](#classCrow_1_1RadioButton_1aaf95f40636873eaa2922027a891f8c27)`()` | 
`public inline  `[`RadioButton`](#classCrow_1_1RadioButton_1a7faae03db04458a3bb1a5a1a941cac9b)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`onMouseClick`](#classCrow_1_1RadioButton_1a3d93e0c39737729a67c1114c9b990ff3)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 

## Members

#### `public inline  `[`RadioButton`](#classCrow_1_1RadioButton_1aaf95f40636873eaa2922027a891f8c27)`()` {#classCrow_1_1RadioButton_1aaf95f40636873eaa2922027a891f8c27}

#### `public inline  `[`RadioButton`](#classCrow_1_1RadioButton_1a7faae03db04458a3bb1a5a1a941cac9b)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1RadioButton_1a7faae03db04458a3bb1a5a1a941cac9b}

#### `public inline override void `[`onMouseClick`](#classCrow_1_1RadioButton_1a3d93e0c39737729a67c1114c9b990ff3)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1RadioButton_1a3d93e0c39737729a67c1114c9b990ff3}

# class `Crow::ReflexionExtensions` {#classCrow_1_1ReflexionExtensions}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `Crow::SaturationValueSelector` {#classCrow_1_1SaturationValueSelector}

```
class Crow::SaturationValueSelector
  : public Crow.ColorSelector
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`SaturationValueSelector`](#classCrow_1_1SaturationValueSelector_1a37130fd41e3a4bbeb0f1398940111852)`()` | 
`public inline  `[`SaturationValueSelector`](#classCrow_1_1SaturationValueSelector_1a05555174d0f4c6041d9e075670244833)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`Paint`](#classCrow_1_1SaturationValueSelector_1a7da6e9e0cf40d8e5501f2459369e0713)`(ref Context ctx)` | 
`public inline override void `[`OnLayoutChanges`](#classCrow_1_1SaturationValueSelector_1a7c2dda885daa96ec94cea18e9f3faefa)`(LayoutingType layoutType)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1SaturationValueSelector_1a27c8665e0e60c44ffb934a69751115f3)`(Cairo.Context gr)` | 
`protected inline override void `[`updateMouseLocalPos`](#classCrow_1_1SaturationValueSelector_1a817e7c78adcf992c012fb557936b45d5)`(Point mPos)` | 

## Members

#### `public inline  `[`SaturationValueSelector`](#classCrow_1_1SaturationValueSelector_1a37130fd41e3a4bbeb0f1398940111852)`()` {#classCrow_1_1SaturationValueSelector_1a37130fd41e3a4bbeb0f1398940111852}

#### `public inline  `[`SaturationValueSelector`](#classCrow_1_1SaturationValueSelector_1a05555174d0f4c6041d9e075670244833)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1SaturationValueSelector_1a05555174d0f4c6041d9e075670244833}

#### `public inline override void `[`Paint`](#classCrow_1_1SaturationValueSelector_1a7da6e9e0cf40d8e5501f2459369e0713)`(ref Context ctx)` {#classCrow_1_1SaturationValueSelector_1a7da6e9e0cf40d8e5501f2459369e0713}

#### `public inline override void `[`OnLayoutChanges`](#classCrow_1_1SaturationValueSelector_1a7c2dda885daa96ec94cea18e9f3faefa)`(LayoutingType layoutType)` {#classCrow_1_1SaturationValueSelector_1a7c2dda885daa96ec94cea18e9f3faefa}

#### `protected inline override void `[`onDraw`](#classCrow_1_1SaturationValueSelector_1a27c8665e0e60c44ffb934a69751115f3)`(Cairo.Context gr)` {#classCrow_1_1SaturationValueSelector_1a27c8665e0e60c44ffb934a69751115f3}

#### `protected inline override void `[`updateMouseLocalPos`](#classCrow_1_1SaturationValueSelector_1a817e7c78adcf992c012fb557936b45d5)`(Point mPos)` {#classCrow_1_1SaturationValueSelector_1a817e7c78adcf992c012fb557936b45d5}

# class `Crow::ScrollBar` {#classCrow_1_1ScrollBar}

```
class Crow::ScrollBar
  : public Crow.NumericControl
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`ScrollBar`](#classCrow_1_1ScrollBar_1a55ab37a95ef6296bc05ec82f0c09c5bd)`()` | 
`public inline  `[`ScrollBar`](#classCrow_1_1ScrollBar_1aa9317489dbda506fa5f4ab367f3835e1)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline void `[`onScrollBack`](#classCrow_1_1ScrollBar_1a926bfede01cf53d4ed900210b7a5f568)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline void `[`onScrollForth`](#classCrow_1_1ScrollBar_1ad59d6fb554317fdf36058e22585e90cc)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline void `[`onSliderValueChange`](#classCrow_1_1ScrollBar_1a210c658162d63925c89f564c31edb98b)`(object sender,ValueChangeEventArgs e)` | 

## Members

#### `public inline  `[`ScrollBar`](#classCrow_1_1ScrollBar_1a55ab37a95ef6296bc05ec82f0c09c5bd)`()` {#classCrow_1_1ScrollBar_1a55ab37a95ef6296bc05ec82f0c09c5bd}

#### `public inline  `[`ScrollBar`](#classCrow_1_1ScrollBar_1aa9317489dbda506fa5f4ab367f3835e1)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1ScrollBar_1aa9317489dbda506fa5f4ab367f3835e1}

#### `public inline void `[`onScrollBack`](#classCrow_1_1ScrollBar_1a926bfede01cf53d4ed900210b7a5f568)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1ScrollBar_1a926bfede01cf53d4ed900210b7a5f568}

#### `public inline void `[`onScrollForth`](#classCrow_1_1ScrollBar_1ad59d6fb554317fdf36058e22585e90cc)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1ScrollBar_1ad59d6fb554317fdf36058e22585e90cc}

#### `public inline void `[`onSliderValueChange`](#classCrow_1_1ScrollBar_1a210c658162d63925c89f564c31edb98b)`(object sender,ValueChangeEventArgs e)` {#classCrow_1_1ScrollBar_1a210c658162d63925c89f564c31edb98b}

# class `Crow::Scroller` {#classCrow_1_1Scroller}

```
class Crow::Scroller
  : public Crow.Container
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Scroller`](#classCrow_1_1Scroller_1a9877abf60d59e9c19a2b23e4e5039a00)`()` | 
`public inline  `[`Scroller`](#classCrow_1_1Scroller_1a82accdf9c85b084c4f140467d6c1f963)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`OnLayoutChanges`](#classCrow_1_1Scroller_1a46b989c5b70ec56ad112d0d7c351f946)`(LayoutingType layoutType)` | 
`public inline override void `[`SetChild`](#classCrow_1_1Scroller_1a51d38fdb856056850cb1cad251dc8950)`(GraphicObject _child)` | 
`public inline override Rectangle `[`ScreenCoordinates`](#classCrow_1_1Scroller_1ad37d29db227e4a32437e6a40c4df3326)`(Rectangle r)` | 
`public inline override bool `[`MouseIsIn`](#classCrow_1_1Scroller_1aa85140519de48cf80b025decddc38812)`(Point m)` | 
`public inline override void `[`checkHoverWidget`](#classCrow_1_1Scroller_1a8c01c8c69f433b4bc172a1d50b929bd9)`(`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override void `[`onMouseWheel`](#classCrow_1_1Scroller_1a59afd2023ee5c97afebec5170b61e183)`(object sender,`[`MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs)` e)` | 
`public inline override void `[`onMouseMove`](#classCrow_1_1Scroller_1a23d1a03370bf8235b96f42544c1bd6b0)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override void `[`RegisterClip`](#classCrow_1_1Scroller_1a8ba06a527485c00d5d97039ec23dfdcb)`(Rectangle clip)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1Scroller_1a027c846adde6048aaef90b8fa55357ae)`(Context gr)` | 

## Members

#### `public inline  `[`Scroller`](#classCrow_1_1Scroller_1a9877abf60d59e9c19a2b23e4e5039a00)`()` {#classCrow_1_1Scroller_1a9877abf60d59e9c19a2b23e4e5039a00}

#### `public inline  `[`Scroller`](#classCrow_1_1Scroller_1a82accdf9c85b084c4f140467d6c1f963)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Scroller_1a82accdf9c85b084c4f140467d6c1f963}

#### `public inline override void `[`OnLayoutChanges`](#classCrow_1_1Scroller_1a46b989c5b70ec56ad112d0d7c351f946)`(LayoutingType layoutType)` {#classCrow_1_1Scroller_1a46b989c5b70ec56ad112d0d7c351f946}

#### `public inline override void `[`SetChild`](#classCrow_1_1Scroller_1a51d38fdb856056850cb1cad251dc8950)`(GraphicObject _child)` {#classCrow_1_1Scroller_1a51d38fdb856056850cb1cad251dc8950}

#### `public inline override Rectangle `[`ScreenCoordinates`](#classCrow_1_1Scroller_1ad37d29db227e4a32437e6a40c4df3326)`(Rectangle r)` {#classCrow_1_1Scroller_1ad37d29db227e4a32437e6a40c4df3326}

#### `public inline override bool `[`MouseIsIn`](#classCrow_1_1Scroller_1aa85140519de48cf80b025decddc38812)`(Point m)` {#classCrow_1_1Scroller_1aa85140519de48cf80b025decddc38812}

#### `public inline override void `[`checkHoverWidget`](#classCrow_1_1Scroller_1a8c01c8c69f433b4bc172a1d50b929bd9)`(`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Scroller_1a8c01c8c69f433b4bc172a1d50b929bd9}

#### `public inline override void `[`onMouseWheel`](#classCrow_1_1Scroller_1a59afd2023ee5c97afebec5170b61e183)`(object sender,`[`MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs)` e)` {#classCrow_1_1Scroller_1a59afd2023ee5c97afebec5170b61e183}

#### `public inline override void `[`onMouseMove`](#classCrow_1_1Scroller_1a23d1a03370bf8235b96f42544c1bd6b0)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Scroller_1a23d1a03370bf8235b96f42544c1bd6b0}

#### `public inline override void `[`RegisterClip`](#classCrow_1_1Scroller_1a8ba06a527485c00d5d97039ec23dfdcb)`(Rectangle clip)` {#classCrow_1_1Scroller_1a8ba06a527485c00d5d97039ec23dfdcb}

#### `protected inline override void `[`onDraw`](#classCrow_1_1Scroller_1a027c846adde6048aaef90b8fa55357ae)`(Context gr)` {#classCrow_1_1Scroller_1a027c846adde6048aaef90b8fa55357ae}

# class `Crow::ScrollingEventArgs` {#classCrow_1_1ScrollingEventArgs}

```
class Crow::ScrollingEventArgs
  : public EventArgs
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Orientation `[`Direction`](#classCrow_1_1ScrollingEventArgs_1a15bb6fa48f417df1199c44dc9b2d15f9) | 
`public inline  `[`ScrollingEventArgs`](#classCrow_1_1ScrollingEventArgs_1a6bb7b3b89ce495228549cec7f393c521)`(Orientation _direction)` | 

## Members

#### `public Orientation `[`Direction`](#classCrow_1_1ScrollingEventArgs_1a15bb6fa48f417df1199c44dc9b2d15f9) {#classCrow_1_1ScrollingEventArgs_1a15bb6fa48f417df1199c44dc9b2d15f9}

#### `public inline  `[`ScrollingEventArgs`](#classCrow_1_1ScrollingEventArgs_1a6bb7b3b89ce495228549cec7f393c521)`(Orientation _direction)` {#classCrow_1_1ScrollingEventArgs_1a6bb7b3b89ce495228549cec7f393c521}

# class `Crow::ScrollingObject` {#classCrow_1_1ScrollingObject}

```
class Crow::ScrollingObject
  : public Crow.GraphicObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`ScrollingObject`](#classCrow_1_1ScrollingObject_1a71beada603a1f144192387f043d075b7)`()` | 
`public inline  `[`ScrollingObject`](#classCrow_1_1ScrollingObject_1a369c9e88f92e80b78a59afd17cf8ecf9)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`onMouseWheel`](#classCrow_1_1ScrollingObject_1a34577b1d743b9e2ddde35d6b69c059c1)`(object sender,`[`MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs)` e)` | Process scrolling vertically, or if shift is down, vertically
`public inline override void `[`onKeyDown`](#classCrow_1_1ScrollingObject_1ae0bee7190ac4e5353c1b435a13bd3e8f)`(object sender,`[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs)` e)` | Process scrolling with arrow keys, home and end keys.
`protected bool `[`KeyEventsOverrides`](#classCrow_1_1ScrollingObject_1a1e908f1a2307071ddf986a3577ec266e) | if true, key stroke are handled in derrived class

## Members

#### `public inline  `[`ScrollingObject`](#classCrow_1_1ScrollingObject_1a71beada603a1f144192387f043d075b7)`()` {#classCrow_1_1ScrollingObject_1a71beada603a1f144192387f043d075b7}

#### `public inline  `[`ScrollingObject`](#classCrow_1_1ScrollingObject_1a369c9e88f92e80b78a59afd17cf8ecf9)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1ScrollingObject_1a369c9e88f92e80b78a59afd17cf8ecf9}

#### `public inline override void `[`onMouseWheel`](#classCrow_1_1ScrollingObject_1a34577b1d743b9e2ddde35d6b69c059c1)`(object sender,`[`MouseWheelEventArgs`](#classCrow_1_1MouseWheelEventArgs)` e)` {#classCrow_1_1ScrollingObject_1a34577b1d743b9e2ddde35d6b69c059c1}

Process scrolling vertically, or if shift is down, vertically

#### `public inline override void `[`onKeyDown`](#classCrow_1_1ScrollingObject_1ae0bee7190ac4e5353c1b435a13bd3e8f)`(object sender,`[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs)` e)` {#classCrow_1_1ScrollingObject_1ae0bee7190ac4e5353c1b435a13bd3e8f}

Process scrolling with arrow keys, home and end keys.

#### `protected bool `[`KeyEventsOverrides`](#classCrow_1_1ScrollingObject_1a1e908f1a2307071ddf986a3577ec266e) {#classCrow_1_1ScrollingObject_1a1e908f1a2307071ddf986a3577ec266e}

if true, key stroke are handled in derrived class

# class `Crow::ScrollingTextBox` {#classCrow_1_1ScrollingTextBox}

```
class Crow::ScrollingTextBox
  : public Crow.ScrollingObject
```  

Scrolling text box optimized for monospace fonts, for coding

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`ScrollingTextBox`](#classCrow_1_1ScrollingTextBox_1a4b401243ddf42a63a9621983eda732a0)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline  `[`ScrollingTextBox`](#classCrow_1_1ScrollingTextBox_1a83ca7e7b7c5430c201101f3a2fac0faa)`()` | 
`public inline virtual void `[`OnTextChanged`](#classCrow_1_1ScrollingTextBox_1ad02e2e3eb75d926247ae9bf1c6c746ae)`(Object sender,EventArgs e)` | 
`public inline bool `[`MoveLeft`](#classCrow_1_1ScrollingTextBox_1a90f9eb328c8bbe4a8aaa425e6987a5bb)`()` | Moves cursor one char to the left.
`public inline bool `[`MoveRight`](#classCrow_1_1ScrollingTextBox_1ad263a55055ad45880a2dc6edab3832a5)`()` | Moves cursor one char to the right.
`public inline void `[`GotoWordStart`](#classCrow_1_1ScrollingTextBox_1a642ebce0cc1f4b8d06cf4ccbcea81464)`()` | 
`public inline void `[`GotoWordEnd`](#classCrow_1_1ScrollingTextBox_1abb317088bbf9fa6730a20bbea63f00e4)`()` | 
`public inline void `[`DeleteChar`](#classCrow_1_1ScrollingTextBox_1a3715c976f397612b553314868d4f135c)`()` | 
`public inline override void `[`OnLayoutChanges`](#classCrow_1_1ScrollingTextBox_1ac2d83d2e504f4921c5863e2f0311b2e0)`(LayoutingType layoutType)` | 
`public inline override void `[`onMouseEnter`](#classCrow_1_1ScrollingTextBox_1acd5ea32d7ab361f53c894ea5b521bc30)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override void `[`onMouseLeave`](#classCrow_1_1ScrollingTextBox_1aa38188cfc62cd935281806a279ecc42f)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override void `[`onMouseMove`](#classCrow_1_1ScrollingTextBox_1ac27a74b8567800fd28e97a9d887d4955)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override void `[`onMouseDown`](#classCrow_1_1ScrollingTextBox_1a3fecb2866ad96bf14e894e35bc8b2ee8)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline override void `[`onMouseUp`](#classCrow_1_1ScrollingTextBox_1a163061b3d77f696328bcd2f61502d9bf)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline override void `[`onMouseDoubleClick`](#classCrow_1_1ScrollingTextBox_1a2bb55216f295fd2e469b0d2db5ff9691)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline override void `[`onKeyDown`](#classCrow_1_1ScrollingTextBox_1a9b778181070fefb34f0b99f457c9132b)`(object sender,`[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs)` e)` | 
`public inline override void `[`onKeyPress`](#classCrow_1_1ScrollingTextBox_1a49cebf338f600745c3ca7f676a399d4e)`(object sender,`[`KeyPressEventArgs`](#classCrow_1_1KeyPressEventArgs)` e)` | 
`protected Rectangle `[`rText`](#classCrow_1_1ScrollingTextBox_1a9409e0b098914bf16f754c258eede004) | 
`protected FontExtents `[`fe`](#classCrow_1_1ScrollingTextBox_1ac663274616074661343162847e2fb602) | 
`protected TextExtents `[`te`](#classCrow_1_1ScrollingTextBox_1abc9f3368aa07891f5780ca5b2d4760cc) | 
`protected inline override int `[`measureRawSize`](#classCrow_1_1ScrollingTextBox_1a667bfb560947fd43ede6deb908c61043)`(LayoutingType lt)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1ScrollingTextBox_1a1c425797ddf26bab9a92e8298fd11b31)`(Context gr)` | 
`protected inline override void `[`onFocused`](#classCrow_1_1ScrollingTextBox_1a5e5eb949639678e838d217c9b5faa126)`(object sender,EventArgs e)` | 
`protected inline override void `[`onUnfocused`](#classCrow_1_1ScrollingTextBox_1a289ab39e28d2826b08e818bead1abf2a)`(object sender,EventArgs e)` | 
`protected inline void `[`Insert`](#classCrow_1_1ScrollingTextBox_1a3f7b9742ae872279b5df9e8fadd72720)`(string str)` | Insert new string at caret position, should be sure no line break is inside.
`protected inline void `[`InsertLineBreak`](#classCrow_1_1ScrollingTextBox_1a3a537d75efe5a15e95aa4fb4fab9df7f)`()` | Insert a line break.

## Members

#### `public inline  `[`ScrollingTextBox`](#classCrow_1_1ScrollingTextBox_1a4b401243ddf42a63a9621983eda732a0)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1ScrollingTextBox_1a4b401243ddf42a63a9621983eda732a0}

#### `public inline  `[`ScrollingTextBox`](#classCrow_1_1ScrollingTextBox_1a83ca7e7b7c5430c201101f3a2fac0faa)`()` {#classCrow_1_1ScrollingTextBox_1a83ca7e7b7c5430c201101f3a2fac0faa}

#### `public inline virtual void `[`OnTextChanged`](#classCrow_1_1ScrollingTextBox_1ad02e2e3eb75d926247ae9bf1c6c746ae)`(Object sender,EventArgs e)` {#classCrow_1_1ScrollingTextBox_1ad02e2e3eb75d926247ae9bf1c6c746ae}

#### `public inline bool `[`MoveLeft`](#classCrow_1_1ScrollingTextBox_1a90f9eb328c8bbe4a8aaa425e6987a5bb)`()` {#classCrow_1_1ScrollingTextBox_1a90f9eb328c8bbe4a8aaa425e6987a5bb}

Moves cursor one char to the left.

#### Returns
`true` if move succeed

#### `public inline bool `[`MoveRight`](#classCrow_1_1ScrollingTextBox_1ad263a55055ad45880a2dc6edab3832a5)`()` {#classCrow_1_1ScrollingTextBox_1ad263a55055ad45880a2dc6edab3832a5}

Moves cursor one char to the right.

#### Returns
`true` if move succeed

#### `public inline void `[`GotoWordStart`](#classCrow_1_1ScrollingTextBox_1a642ebce0cc1f4b8d06cf4ccbcea81464)`()` {#classCrow_1_1ScrollingTextBox_1a642ebce0cc1f4b8d06cf4ccbcea81464}

#### `public inline void `[`GotoWordEnd`](#classCrow_1_1ScrollingTextBox_1abb317088bbf9fa6730a20bbea63f00e4)`()` {#classCrow_1_1ScrollingTextBox_1abb317088bbf9fa6730a20bbea63f00e4}

#### `public inline void `[`DeleteChar`](#classCrow_1_1ScrollingTextBox_1a3715c976f397612b553314868d4f135c)`()` {#classCrow_1_1ScrollingTextBox_1a3715c976f397612b553314868d4f135c}

#### `public inline override void `[`OnLayoutChanges`](#classCrow_1_1ScrollingTextBox_1ac2d83d2e504f4921c5863e2f0311b2e0)`(LayoutingType layoutType)` {#classCrow_1_1ScrollingTextBox_1ac2d83d2e504f4921c5863e2f0311b2e0}

#### `public inline override void `[`onMouseEnter`](#classCrow_1_1ScrollingTextBox_1acd5ea32d7ab361f53c894ea5b521bc30)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1ScrollingTextBox_1acd5ea32d7ab361f53c894ea5b521bc30}

#### `public inline override void `[`onMouseLeave`](#classCrow_1_1ScrollingTextBox_1aa38188cfc62cd935281806a279ecc42f)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1ScrollingTextBox_1aa38188cfc62cd935281806a279ecc42f}

#### `public inline override void `[`onMouseMove`](#classCrow_1_1ScrollingTextBox_1ac27a74b8567800fd28e97a9d887d4955)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1ScrollingTextBox_1ac27a74b8567800fd28e97a9d887d4955}

#### `public inline override void `[`onMouseDown`](#classCrow_1_1ScrollingTextBox_1a3fecb2866ad96bf14e894e35bc8b2ee8)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1ScrollingTextBox_1a3fecb2866ad96bf14e894e35bc8b2ee8}

#### `public inline override void `[`onMouseUp`](#classCrow_1_1ScrollingTextBox_1a163061b3d77f696328bcd2f61502d9bf)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1ScrollingTextBox_1a163061b3d77f696328bcd2f61502d9bf}

#### `public inline override void `[`onMouseDoubleClick`](#classCrow_1_1ScrollingTextBox_1a2bb55216f295fd2e469b0d2db5ff9691)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1ScrollingTextBox_1a2bb55216f295fd2e469b0d2db5ff9691}

#### `public inline override void `[`onKeyDown`](#classCrow_1_1ScrollingTextBox_1a9b778181070fefb34f0b99f457c9132b)`(object sender,`[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs)` e)` {#classCrow_1_1ScrollingTextBox_1a9b778181070fefb34f0b99f457c9132b}

#### `public inline override void `[`onKeyPress`](#classCrow_1_1ScrollingTextBox_1a49cebf338f600745c3ca7f676a399d4e)`(object sender,`[`KeyPressEventArgs`](#classCrow_1_1KeyPressEventArgs)` e)` {#classCrow_1_1ScrollingTextBox_1a49cebf338f600745c3ca7f676a399d4e}

#### `protected Rectangle `[`rText`](#classCrow_1_1ScrollingTextBox_1a9409e0b098914bf16f754c258eede004) {#classCrow_1_1ScrollingTextBox_1a9409e0b098914bf16f754c258eede004}

#### `protected FontExtents `[`fe`](#classCrow_1_1ScrollingTextBox_1ac663274616074661343162847e2fb602) {#classCrow_1_1ScrollingTextBox_1ac663274616074661343162847e2fb602}

#### `protected TextExtents `[`te`](#classCrow_1_1ScrollingTextBox_1abc9f3368aa07891f5780ca5b2d4760cc) {#classCrow_1_1ScrollingTextBox_1abc9f3368aa07891f5780ca5b2d4760cc}

#### `protected inline override int `[`measureRawSize`](#classCrow_1_1ScrollingTextBox_1a667bfb560947fd43ede6deb908c61043)`(LayoutingType lt)` {#classCrow_1_1ScrollingTextBox_1a667bfb560947fd43ede6deb908c61043}

#### `protected inline override void `[`onDraw`](#classCrow_1_1ScrollingTextBox_1a1c425797ddf26bab9a92e8298fd11b31)`(Context gr)` {#classCrow_1_1ScrollingTextBox_1a1c425797ddf26bab9a92e8298fd11b31}

#### `protected inline override void `[`onFocused`](#classCrow_1_1ScrollingTextBox_1a5e5eb949639678e838d217c9b5faa126)`(object sender,EventArgs e)` {#classCrow_1_1ScrollingTextBox_1a5e5eb949639678e838d217c9b5faa126}

#### `protected inline override void `[`onUnfocused`](#classCrow_1_1ScrollingTextBox_1a289ab39e28d2826b08e818bead1abf2a)`(object sender,EventArgs e)` {#classCrow_1_1ScrollingTextBox_1a289ab39e28d2826b08e818bead1abf2a}

#### `protected inline void `[`Insert`](#classCrow_1_1ScrollingTextBox_1a3f7b9742ae872279b5df9e8fadd72720)`(string str)` {#classCrow_1_1ScrollingTextBox_1a3f7b9742ae872279b5df9e8fadd72720}

Insert new string at caret position, should be sure no line break is inside.

#### Parameters
* `str` String.

#### `protected inline void `[`InsertLineBreak`](#classCrow_1_1ScrollingTextBox_1a3a537d75efe5a15e95aa4fb4fab9df7f)`()` {#classCrow_1_1ScrollingTextBox_1a3a537d75efe5a15e95aa4fb4fab9df7f}

Insert a line break.

# class `Crow::SelectionChangeEventArgs` {#classCrow_1_1SelectionChangeEventArgs}

```
class Crow::SelectionChangeEventArgs
  : public EventArgs
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public object `[`NewValue`](#classCrow_1_1SelectionChangeEventArgs_1a98a1603b62a58a46d9d9d3f8166922ca) | 
`public inline  `[`SelectionChangeEventArgs`](#classCrow_1_1SelectionChangeEventArgs_1ac1b53da5f9f64e44ec987dc90c585baa)`(object _newValue)` | 

## Members

#### `public object `[`NewValue`](#classCrow_1_1SelectionChangeEventArgs_1a98a1603b62a58a46d9d9d3f8166922ca) {#classCrow_1_1SelectionChangeEventArgs_1a98a1603b62a58a46d9d9d3f8166922ca}

#### `public inline  `[`SelectionChangeEventArgs`](#classCrow_1_1SelectionChangeEventArgs_1ac1b53da5f9f64e44ec987dc90c585baa)`(object _newValue)` {#classCrow_1_1SelectionChangeEventArgs_1ac1b53da5f9f64e44ec987dc90c585baa}

# class `Crow::Slider` {#classCrow_1_1Slider}

```
class Crow::Slider
  : public Crow.NumericControl
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Slider`](#classCrow_1_1Slider_1acc1a875f4a8c51539dac2b14310be88c)`()` | 
`public inline  `[`Slider`](#classCrow_1_1Slider_1ab619bf8c02d1c9fac8fe89684fbdeb6b)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`onMouseDown`](#classCrow_1_1Slider_1adcbd222df07be9da76ec6c174ef726ba)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline override void `[`onMouseUp`](#classCrow_1_1Slider_1adc2cc98119704f63847a4c74c51dc134)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline override void `[`onMouseMove`](#classCrow_1_1Slider_1a361131a6837a272d539a06014579ac76)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`protected double `[`unity`](#classCrow_1_1Slider_1a60d92515d0650bb3f77501ee758f26f9) | 
`protected inline override void `[`loadTemplate`](#classCrow_1_1Slider_1a07b1e12cffe11c83f304c203821c3d42)`(GraphicObject template)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1Slider_1a2fe977513c16b9d4a95e1080d1f89480)`(Context gr)` | 
`protected inline virtual void `[`DrawGraduations`](#classCrow_1_1Slider_1a1f972829c060bf6c533d0e2cce37307a)`(Context gr,PointD pStart,PointD pEnd)` | 
`protected inline virtual void `[`DrawCursor`](#classCrow_1_1Slider_1a57a4a795ab17489ccb14d1c9203d75a9)`(Context gr,Rectangle _cursor)` | 

## Members

#### `public inline  `[`Slider`](#classCrow_1_1Slider_1acc1a875f4a8c51539dac2b14310be88c)`()` {#classCrow_1_1Slider_1acc1a875f4a8c51539dac2b14310be88c}

#### `public inline  `[`Slider`](#classCrow_1_1Slider_1ab619bf8c02d1c9fac8fe89684fbdeb6b)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Slider_1ab619bf8c02d1c9fac8fe89684fbdeb6b}

#### `public inline override void `[`onMouseDown`](#classCrow_1_1Slider_1adcbd222df07be9da76ec6c174ef726ba)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1Slider_1adcbd222df07be9da76ec6c174ef726ba}

#### `public inline override void `[`onMouseUp`](#classCrow_1_1Slider_1adc2cc98119704f63847a4c74c51dc134)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1Slider_1adc2cc98119704f63847a4c74c51dc134}

#### `public inline override void `[`onMouseMove`](#classCrow_1_1Slider_1a361131a6837a272d539a06014579ac76)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Slider_1a361131a6837a272d539a06014579ac76}

#### `protected double `[`unity`](#classCrow_1_1Slider_1a60d92515d0650bb3f77501ee758f26f9) {#classCrow_1_1Slider_1a60d92515d0650bb3f77501ee758f26f9}

#### `protected inline override void `[`loadTemplate`](#classCrow_1_1Slider_1a07b1e12cffe11c83f304c203821c3d42)`(GraphicObject template)` {#classCrow_1_1Slider_1a07b1e12cffe11c83f304c203821c3d42}

#### `protected inline override void `[`onDraw`](#classCrow_1_1Slider_1a2fe977513c16b9d4a95e1080d1f89480)`(Context gr)` {#classCrow_1_1Slider_1a2fe977513c16b9d4a95e1080d1f89480}

#### `protected inline virtual void `[`DrawGraduations`](#classCrow_1_1Slider_1a1f972829c060bf6c533d0e2cce37307a)`(Context gr,PointD pStart,PointD pEnd)` {#classCrow_1_1Slider_1a1f972829c060bf6c533d0e2cce37307a}

#### `protected inline virtual void `[`DrawCursor`](#classCrow_1_1Slider_1a57a4a795ab17489ccb14d1c9203d75a9)`(Context gr,Rectangle _cursor)` {#classCrow_1_1Slider_1a57a4a795ab17489ccb14d1c9203d75a9}

# class `Crow::SolidColor` {#classCrow_1_1SolidColor}

```
class Crow::SolidColor
  : public Crow.Fill
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Color`](#structCrow_1_1Color)` `[`color`](#classCrow_1_1SolidColor_1af9ef75019b6044e84e0fc2140754235b) | 
`public inline  `[`SolidColor`](#classCrow_1_1SolidColor_1a1f6cbc2d710d02c13fc54356049eb2e9)`(`[`Color`](#structCrow_1_1Color)` c)` | 
`public inline override void `[`SetAsSource`](#classCrow_1_1SolidColor_1ae4ed28d0b9ff4cf67f8373621f8b7c2e)`(Cairo.Context ctx,Rectangle bounds) = default` | 
`public inline override int `[`GetHashCode`](#classCrow_1_1SolidColor_1a6fa397d1faa139c9ba6f7258d99bf226)`()` | 
`public inline override bool `[`Equals`](#classCrow_1_1SolidColor_1a6982fe481e64857a17f0186ec64c2bce)`(object obj)` | 
`public inline override string `[`ToString`](#classCrow_1_1SolidColor_1a982e9e1dbc013ac501e714332be80949)`()` | 

## Members

#### `public `[`Color`](#structCrow_1_1Color)` `[`color`](#classCrow_1_1SolidColor_1af9ef75019b6044e84e0fc2140754235b) {#classCrow_1_1SolidColor_1af9ef75019b6044e84e0fc2140754235b}

#### `public inline  `[`SolidColor`](#classCrow_1_1SolidColor_1a1f6cbc2d710d02c13fc54356049eb2e9)`(`[`Color`](#structCrow_1_1Color)` c)` {#classCrow_1_1SolidColor_1a1f6cbc2d710d02c13fc54356049eb2e9}

#### `public inline override void `[`SetAsSource`](#classCrow_1_1SolidColor_1ae4ed28d0b9ff4cf67f8373621f8b7c2e)`(Cairo.Context ctx,Rectangle bounds) = default` {#classCrow_1_1SolidColor_1ae4ed28d0b9ff4cf67f8373621f8b7c2e}

#### `public inline override int `[`GetHashCode`](#classCrow_1_1SolidColor_1a6fa397d1faa139c9ba6f7258d99bf226)`()` {#classCrow_1_1SolidColor_1a6fa397d1faa139c9ba6f7258d99bf226}

#### `public inline override bool `[`Equals`](#classCrow_1_1SolidColor_1a6982fe481e64857a17f0186ec64c2bce)`(object obj)` {#classCrow_1_1SolidColor_1a6982fe481e64857a17f0186ec64c2bce}

#### `public inline override string `[`ToString`](#classCrow_1_1SolidColor_1a982e9e1dbc013ac501e714332be80949)`()` {#classCrow_1_1SolidColor_1a982e9e1dbc013ac501e714332be80949}

# class `Crow::Spinner` {#classCrow_1_1Spinner}

```
class Crow::Spinner
  : public Crow.NumericControl
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Spinner`](#classCrow_1_1Spinner_1ae97574cc0b2cebbddcefc6f7d16027c1)`()` | 
`public inline  `[`Spinner`](#classCrow_1_1Spinner_1a44ca494ff4cbcb81fa0c383b332ede3f)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 

## Members

#### `public inline  `[`Spinner`](#classCrow_1_1Spinner_1ae97574cc0b2cebbddcefc6f7d16027c1)`()` {#classCrow_1_1Spinner_1ae97574cc0b2cebbddcefc6f7d16027c1}

#### `public inline  `[`Spinner`](#classCrow_1_1Spinner_1a44ca494ff4cbcb81fa0c383b332ede3f)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Spinner_1a44ca494ff4cbcb81fa0c383b332ede3f}

# class `Crow::Splitter` {#classCrow_1_1Splitter}

```
class Crow::Splitter
  : public Crow.GraphicObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Splitter`](#classCrow_1_1Splitter_1a43003f5dd893b6781b401a3ae819564e)`()` | 
`public inline  `[`Splitter`](#classCrow_1_1Splitter_1aa6578bae5624527479d51426f572e4cd)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`onMouseEnter`](#classCrow_1_1Splitter_1a655b938fcf31f175236aa40bbf2237ff)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override void `[`onMouseLeave`](#classCrow_1_1Splitter_1a7d5a70c764364f6beb3841e7245cc680)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override void `[`onMouseDown`](#classCrow_1_1Splitter_1a5906834d4e8491d8e67daf34be67ad98)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline override void `[`onMouseMove`](#classCrow_1_1Splitter_1acbb48c8c492d0dee02353664c8b41ea3)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override void `[`onMouseUp`](#classCrow_1_1Splitter_1afb40928bb61493aba1a05f8d6393745a)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline override bool `[`UpdateLayout`](#classCrow_1_1Splitter_1a10d816010febab3047dbce5427e159b4)`(LayoutingType layoutType)` | 

## Members

#### `public inline  `[`Splitter`](#classCrow_1_1Splitter_1a43003f5dd893b6781b401a3ae819564e)`()` {#classCrow_1_1Splitter_1a43003f5dd893b6781b401a3ae819564e}

#### `public inline  `[`Splitter`](#classCrow_1_1Splitter_1aa6578bae5624527479d51426f572e4cd)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Splitter_1aa6578bae5624527479d51426f572e4cd}

#### `public inline override void `[`onMouseEnter`](#classCrow_1_1Splitter_1a655b938fcf31f175236aa40bbf2237ff)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Splitter_1a655b938fcf31f175236aa40bbf2237ff}

#### `public inline override void `[`onMouseLeave`](#classCrow_1_1Splitter_1a7d5a70c764364f6beb3841e7245cc680)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Splitter_1a7d5a70c764364f6beb3841e7245cc680}

#### `public inline override void `[`onMouseDown`](#classCrow_1_1Splitter_1a5906834d4e8491d8e67daf34be67ad98)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1Splitter_1a5906834d4e8491d8e67daf34be67ad98}

#### `public inline override void `[`onMouseMove`](#classCrow_1_1Splitter_1acbb48c8c492d0dee02353664c8b41ea3)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Splitter_1acbb48c8c492d0dee02353664c8b41ea3}

#### `public inline override void `[`onMouseUp`](#classCrow_1_1Splitter_1afb40928bb61493aba1a05f8d6393745a)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1Splitter_1afb40928bb61493aba1a05f8d6393745a}

#### `public inline override bool `[`UpdateLayout`](#classCrow_1_1Splitter_1a10d816010febab3047dbce5427e159b4)`(LayoutingType layoutType)` {#classCrow_1_1Splitter_1a10d816010febab3047dbce5427e159b4}

# class `Crow::Style` {#classCrow_1_1Style}

```
class Crow::Style
  : public Dictionary< string, object >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Dictionary< string, Style > `[`SubStyles`](#classCrow_1_1Style_1a14143618d5720a9c132bd398abae4a45) | 
`public inline  `[`Style`](#classCrow_1_1Style_1ae3fd7f5c152dbe667efefbb153037832)`()` | 

## Members

#### `public Dictionary< string, Style > `[`SubStyles`](#classCrow_1_1Style_1a14143618d5720a9c132bd398abae4a45) {#classCrow_1_1Style_1a14143618d5720a9c132bd398abae4a45}

#### `public inline  `[`Style`](#classCrow_1_1Style_1ae3fd7f5c152dbe667efefbb153037832)`()` {#classCrow_1_1Style_1ae3fd7f5c152dbe667efefbb153037832}

# class `Crow::StyleReader` {#classCrow_1_1StyleReader}

```
class Crow::StyleReader
  : public StreamReader
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`StyleReader`](#classCrow_1_1StyleReader_1a2652cccbdbcc3a5ea9f96da446643a29)`(Assembly assembly,string resId)` | 
`public inline override int `[`Read`](#classCrow_1_1StyleReader_1aa528eaf9ea5c82c7fd2fa27dc22db7cc)`()` | 

## Members

#### `public inline  `[`StyleReader`](#classCrow_1_1StyleReader_1a2652cccbdbcc3a5ea9f96da446643a29)`(Assembly assembly,string resId)` {#classCrow_1_1StyleReader_1a2652cccbdbcc3a5ea9f96da446643a29}

#### `public inline override int `[`Read`](#classCrow_1_1StyleReader_1aa528eaf9ea5c82c7fd2fa27dc22db7cc)`()` {#classCrow_1_1StyleReader_1aa528eaf9ea5c82c7fd2fa27dc22db7cc}

# class `Crow::SvgPicture` {#classCrow_1_1SvgPicture}

```
class Crow::SvgPicture
  : public Crow.Picture
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`SvgPicture`](#classCrow_1_1SvgPicture_1a71126b2db3d7017d65b885ad47a84b0c)`()` | 
`public inline  `[`SvgPicture`](#classCrow_1_1SvgPicture_1a7729360c4d42c984ea90ab416cb6e2e4)`(string path)` | 
`public inline override void `[`SetAsSource`](#classCrow_1_1SvgPicture_1ad85972cf7f5d433e373ca3d56bcf9258)`(Context ctx,Rectangle bounds) = default` | 
`public inline override void `[`Paint`](#classCrow_1_1SvgPicture_1a235314dc34af5e2394b4edad2748c8ba)`(Cairo.Context gr,Rectangle rect,string subPart)` | 
`protected inline override void `[`loadFromStream`](#classCrow_1_1SvgPicture_1afb0029e9bd1d92a659ef6d9be135d14b)`(Stream stream)` | 

## Members

#### `public inline  `[`SvgPicture`](#classCrow_1_1SvgPicture_1a71126b2db3d7017d65b885ad47a84b0c)`()` {#classCrow_1_1SvgPicture_1a71126b2db3d7017d65b885ad47a84b0c}

#### `public inline  `[`SvgPicture`](#classCrow_1_1SvgPicture_1a7729360c4d42c984ea90ab416cb6e2e4)`(string path)` {#classCrow_1_1SvgPicture_1a7729360c4d42c984ea90ab416cb6e2e4}

#### `public inline override void `[`SetAsSource`](#classCrow_1_1SvgPicture_1ad85972cf7f5d433e373ca3d56bcf9258)`(Context ctx,Rectangle bounds) = default` {#classCrow_1_1SvgPicture_1ad85972cf7f5d433e373ca3d56bcf9258}

#### `public inline override void `[`Paint`](#classCrow_1_1SvgPicture_1a235314dc34af5e2394b4edad2748c8ba)`(Cairo.Context gr,Rectangle rect,string subPart)` {#classCrow_1_1SvgPicture_1a235314dc34af5e2394b4edad2748c8ba}

#### `protected inline override void `[`loadFromStream`](#classCrow_1_1SvgPicture_1afb0029e9bd1d92a659ef6d9be135d14b)`(Stream stream)` {#classCrow_1_1SvgPicture_1afb0029e9bd1d92a659ef6d9be135d14b}

# class `Crow::TabItem` {#classCrow_1_1TabItem}

```
class Crow::TabItem
  : public Crow.TemplatedContainer
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`TabItem`](#classCrow_1_1TabItem_1a0b9aa8311cc8d17ec7527cf0e972d0b4)`()` | 
`public inline  `[`TabItem`](#classCrow_1_1TabItem_1a4288035ec68895198a891043367279e1)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override bool `[`MouseIsIn`](#classCrow_1_1TabItem_1a4aad73c384246cdafa932a75457f4d93)`(Point m)` | 
`public inline override void `[`onMouseDown`](#classCrow_1_1TabItem_1a74457c60968a06012f9fc189fc2a6880)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline override void `[`onMouseUp`](#classCrow_1_1TabItem_1af321d6be233f94048b413ebfc545c7af)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`public inline override void `[`onMouseMove`](#classCrow_1_1TabItem_1ac0ee16ac4197058633ab0986cce6e1a5)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline void `[`butCloseTabClick`](#classCrow_1_1TabItem_1af65c65aaaec1bbe6c05078259b4240c4)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`protected inline override void `[`loadTemplate`](#classCrow_1_1TabItem_1aec1638d49900f4a022c47cb6ded9522d)`(GraphicObject template)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1TabItem_1ac4ce7a32101601a76e0ce1ef34cd2b38)`(Cairo.Context gr)` | 

## Members

#### `public inline  `[`TabItem`](#classCrow_1_1TabItem_1a0b9aa8311cc8d17ec7527cf0e972d0b4)`()` {#classCrow_1_1TabItem_1a0b9aa8311cc8d17ec7527cf0e972d0b4}

#### `public inline  `[`TabItem`](#classCrow_1_1TabItem_1a4288035ec68895198a891043367279e1)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1TabItem_1a4288035ec68895198a891043367279e1}

#### `public inline override bool `[`MouseIsIn`](#classCrow_1_1TabItem_1a4aad73c384246cdafa932a75457f4d93)`(Point m)` {#classCrow_1_1TabItem_1a4aad73c384246cdafa932a75457f4d93}

#### `public inline override void `[`onMouseDown`](#classCrow_1_1TabItem_1a74457c60968a06012f9fc189fc2a6880)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1TabItem_1a74457c60968a06012f9fc189fc2a6880}

#### `public inline override void `[`onMouseUp`](#classCrow_1_1TabItem_1af321d6be233f94048b413ebfc545c7af)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1TabItem_1af321d6be233f94048b413ebfc545c7af}

#### `public inline override void `[`onMouseMove`](#classCrow_1_1TabItem_1ac0ee16ac4197058633ab0986cce6e1a5)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1TabItem_1ac0ee16ac4197058633ab0986cce6e1a5}

#### `public inline void `[`butCloseTabClick`](#classCrow_1_1TabItem_1af65c65aaaec1bbe6c05078259b4240c4)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1TabItem_1af65c65aaaec1bbe6c05078259b4240c4}

#### `protected inline override void `[`loadTemplate`](#classCrow_1_1TabItem_1aec1638d49900f4a022c47cb6ded9522d)`(GraphicObject template)` {#classCrow_1_1TabItem_1aec1638d49900f4a022c47cb6ded9522d}

#### `protected inline override void `[`onDraw`](#classCrow_1_1TabItem_1ac4ce7a32101601a76e0ce1ef34cd2b38)`(Cairo.Context gr)` {#classCrow_1_1TabItem_1ac4ce7a32101601a76e0ce1ef34cd2b38}

# class `Crow::TabView` {#classCrow_1_1TabView}

```
class Crow::TabView
  : public Crow.Group
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`TabView`](#classCrow_1_1TabView_1a975e0b29070827f12fdb1411d1f4e0df)`()` | 
`public inline  `[`TabView`](#classCrow_1_1TabView_1a6fbdfe573d021cb73c9bc1373950004e)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`AddChild`](#classCrow_1_1TabView_1aa34b820441bc18a2a6c53043ab14eff2)`(GraphicObject child)` | 
`public inline override void `[`RemoveChild`](#classCrow_1_1TabView_1ae2c8a145e1d9585df0999ba13c06a1a7)`(GraphicObject child)` | 
`public inline override bool `[`UpdateLayout`](#classCrow_1_1TabView_1a2dad22c7fdb4a6ff5e477cf09432db1d)`(LayoutingType layoutType)` | 
`public inline override void `[`checkHoverWidget`](#classCrow_1_1TabView_1a8942447692b1c4f3030327fe58f6d0d6)`(`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1TabView_1a4bd6e1ccb5f6a01c766aa6603a0d4410)`(Context gr)` | 

## Members

#### `public inline  `[`TabView`](#classCrow_1_1TabView_1a975e0b29070827f12fdb1411d1f4e0df)`()` {#classCrow_1_1TabView_1a975e0b29070827f12fdb1411d1f4e0df}

#### `public inline  `[`TabView`](#classCrow_1_1TabView_1a6fbdfe573d021cb73c9bc1373950004e)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1TabView_1a6fbdfe573d021cb73c9bc1373950004e}

#### `public inline override void `[`AddChild`](#classCrow_1_1TabView_1aa34b820441bc18a2a6c53043ab14eff2)`(GraphicObject child)` {#classCrow_1_1TabView_1aa34b820441bc18a2a6c53043ab14eff2}

#### `public inline override void `[`RemoveChild`](#classCrow_1_1TabView_1ae2c8a145e1d9585df0999ba13c06a1a7)`(GraphicObject child)` {#classCrow_1_1TabView_1ae2c8a145e1d9585df0999ba13c06a1a7}

#### `public inline override bool `[`UpdateLayout`](#classCrow_1_1TabView_1a2dad22c7fdb4a6ff5e477cf09432db1d)`(LayoutingType layoutType)` {#classCrow_1_1TabView_1a2dad22c7fdb4a6ff5e477cf09432db1d}

#### `public inline override void `[`checkHoverWidget`](#classCrow_1_1TabView_1a8942447692b1c4f3030327fe58f6d0d6)`(`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1TabView_1a8942447692b1c4f3030327fe58f6d0d6}

#### `protected inline override void `[`onDraw`](#classCrow_1_1TabView_1a4bd6e1ccb5f6a01c766aa6603a0d4410)`(Context gr)` {#classCrow_1_1TabView_1a4bd6e1ccb5f6a01c766aa6603a0d4410}

# class `Crow::TemplatedContainer` {#classCrow_1_1TemplatedContainer}

```
class Crow::TemplatedContainer
  : public Crow.TemplatedControl
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`TemplatedContainer`](#classCrow_1_1TemplatedContainer_1a88706b98764183e2d624b9364a8d50ca)`()` | 
`public inline  `[`TemplatedContainer`](#classCrow_1_1TemplatedContainer_1a01e96bd7ad2d4956e205a0110c773935)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override GraphicObject `[`FindByName`](#classCrow_1_1TemplatedContainer_1a8c64b4db1307133c5306aa9c4b6832c1)`(string nameToFind)` | 
`public inline override bool `[`Contains`](#classCrow_1_1TemplatedContainer_1ae49965fa42b89df6ab446a5199fd82f7)`(GraphicObject goToFind)` | 

## Members

#### `public inline  `[`TemplatedContainer`](#classCrow_1_1TemplatedContainer_1a88706b98764183e2d624b9364a8d50ca)`()` {#classCrow_1_1TemplatedContainer_1a88706b98764183e2d624b9364a8d50ca}

#### `public inline  `[`TemplatedContainer`](#classCrow_1_1TemplatedContainer_1a01e96bd7ad2d4956e205a0110c773935)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1TemplatedContainer_1a01e96bd7ad2d4956e205a0110c773935}

#### `public inline override GraphicObject `[`FindByName`](#classCrow_1_1TemplatedContainer_1a8c64b4db1307133c5306aa9c4b6832c1)`(string nameToFind)` {#classCrow_1_1TemplatedContainer_1a8c64b4db1307133c5306aa9c4b6832c1}

#### `public inline override bool `[`Contains`](#classCrow_1_1TemplatedContainer_1ae49965fa42b89df6ab446a5199fd82f7)`(GraphicObject goToFind)` {#classCrow_1_1TemplatedContainer_1ae49965fa42b89df6ab446a5199fd82f7}

# class `Crow::TemplatedControl` {#classCrow_1_1TemplatedControl}

```
class Crow::TemplatedControl
  : public Crow.PrivateContainer
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`TemplatedControl`](#classCrow_1_1TemplatedControl_1a06860d8f209c858fc0aa89f99c84c817)`()` | 
`public inline  `[`TemplatedControl`](#classCrow_1_1TemplatedControl_1a7ea0340e859ca9559abf4f86c51f8d7a)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`Initialize`](#classCrow_1_1TemplatedControl_1a745a041923337b3d8a97c087827c2770)`()` | 
`public inline override GraphicObject `[`FindByName`](#classCrow_1_1TemplatedControl_1ae82306b1ac9db5d8ef0a222b01e49f76)`(string nameToFind)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1TemplatedControl_1a410e1267325df41f05af5ce62a99950a)`(Cairo.Context gr)` | 
`protected inline virtual void `[`loadTemplate`](#classCrow_1_1TemplatedControl_1ac29b0b5e8399e242786acdb5a0a8031b)`(GraphicObject template)` | 

## Members

#### `public inline  `[`TemplatedControl`](#classCrow_1_1TemplatedControl_1a06860d8f209c858fc0aa89f99c84c817)`()` {#classCrow_1_1TemplatedControl_1a06860d8f209c858fc0aa89f99c84c817}

#### `public inline  `[`TemplatedControl`](#classCrow_1_1TemplatedControl_1a7ea0340e859ca9559abf4f86c51f8d7a)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1TemplatedControl_1a7ea0340e859ca9559abf4f86c51f8d7a}

#### `public inline override void `[`Initialize`](#classCrow_1_1TemplatedControl_1a745a041923337b3d8a97c087827c2770)`()` {#classCrow_1_1TemplatedControl_1a745a041923337b3d8a97c087827c2770}

#### `public inline override GraphicObject `[`FindByName`](#classCrow_1_1TemplatedControl_1ae82306b1ac9db5d8ef0a222b01e49f76)`(string nameToFind)` {#classCrow_1_1TemplatedControl_1ae82306b1ac9db5d8ef0a222b01e49f76}

#### `protected inline override void `[`onDraw`](#classCrow_1_1TemplatedControl_1a410e1267325df41f05af5ce62a99950a)`(Cairo.Context gr)` {#classCrow_1_1TemplatedControl_1a410e1267325df41f05af5ce62a99950a}

#### `protected inline virtual void `[`loadTemplate`](#classCrow_1_1TemplatedControl_1ac29b0b5e8399e242786acdb5a0a8031b)`(GraphicObject template)` {#classCrow_1_1TemplatedControl_1ac29b0b5e8399e242786acdb5a0a8031b}

# class `Crow::TemplatedGroup` {#classCrow_1_1TemplatedGroup}

```
class Crow::TemplatedGroup
  : public Crow.TemplatedControl
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Dictionary< string, `[`ItemTemplate`](#classCrow_1_1ItemTemplate)` > `[`ItemTemplates`](#classCrow_1_1TemplatedGroup_1a85dd100ab061d928c56907bcb04dd12f) | 
`public inline  `[`TemplatedGroup`](#classCrow_1_1TemplatedGroup_1ab0ba2132d8b5240802a45ea553083c5a)`()` | 
`public inline  `[`TemplatedGroup`](#classCrow_1_1TemplatedGroup_1a41b7d2c356e8907da69d2b0ab8bb45e3)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline virtual void `[`AddItem`](#classCrow_1_1TemplatedGroup_1a942d94fe41a8cf901cf004afc853e487)`(GraphicObject g)` | 
`public inline virtual void `[`RemoveItem`](#classCrow_1_1TemplatedGroup_1ab279c17d26a4af4bb70ac3de00bd714f)`(GraphicObject g)` | 
`public inline virtual void `[`ClearItems`](#classCrow_1_1TemplatedGroup_1ab02a100efba0e403fd85793eb653de97)`()` | 
`public inline override GraphicObject `[`FindByName`](#classCrow_1_1TemplatedGroup_1aadf863d59b551c66c94c2eb2d06863a7)`(string nameToFind)` | 
`public inline override bool `[`Contains`](#classCrow_1_1TemplatedGroup_1a6dd03442c93d76c8c1aed7b6f9f4d022)`(GraphicObject goToFind)` | 
`protected Group `[`items`](#classCrow_1_1TemplatedGroup_1a0feb106280bbf9f106e65424f5c6c56b) | 
`protected inline override void `[`loadTemplate`](#classCrow_1_1TemplatedGroup_1a1dfd24fbc91d946764f4da6ec441a41b)`(GraphicObject template)` | 
`protected inline void `[`raiseSelectedItemChanged`](#classCrow_1_1TemplatedGroup_1a7d4d2af63a2c33e523f84da67b85d9fa)`()` | 
`protected inline void `[`loadItem`](#classCrow_1_1TemplatedGroup_1ae4c97b33cd868e22f229586246a01956)`(int i,Group page)` | 
`protected inline virtual void `[`registerItemClick`](#classCrow_1_1TemplatedGroup_1a47a6c049d45e2c45f7d0e2fc2e3587a1)`(GraphicObject g)` | 
`protected inline override void `[`Dispose`](#classCrow_1_1TemplatedGroup_1ae3f24a4ab4cbd8579fe10c0d9f11c1a3)`(bool disposing)` | 

## Members

#### `public Dictionary< string, `[`ItemTemplate`](#classCrow_1_1ItemTemplate)` > `[`ItemTemplates`](#classCrow_1_1TemplatedGroup_1a85dd100ab061d928c56907bcb04dd12f) {#classCrow_1_1TemplatedGroup_1a85dd100ab061d928c56907bcb04dd12f}

#### `public inline  `[`TemplatedGroup`](#classCrow_1_1TemplatedGroup_1ab0ba2132d8b5240802a45ea553083c5a)`()` {#classCrow_1_1TemplatedGroup_1ab0ba2132d8b5240802a45ea553083c5a}

#### `public inline  `[`TemplatedGroup`](#classCrow_1_1TemplatedGroup_1a41b7d2c356e8907da69d2b0ab8bb45e3)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1TemplatedGroup_1a41b7d2c356e8907da69d2b0ab8bb45e3}

#### `public inline virtual void `[`AddItem`](#classCrow_1_1TemplatedGroup_1a942d94fe41a8cf901cf004afc853e487)`(GraphicObject g)` {#classCrow_1_1TemplatedGroup_1a942d94fe41a8cf901cf004afc853e487}

#### `public inline virtual void `[`RemoveItem`](#classCrow_1_1TemplatedGroup_1ab279c17d26a4af4bb70ac3de00bd714f)`(GraphicObject g)` {#classCrow_1_1TemplatedGroup_1ab279c17d26a4af4bb70ac3de00bd714f}

#### `public inline virtual void `[`ClearItems`](#classCrow_1_1TemplatedGroup_1ab02a100efba0e403fd85793eb653de97)`()` {#classCrow_1_1TemplatedGroup_1ab02a100efba0e403fd85793eb653de97}

#### `public inline override GraphicObject `[`FindByName`](#classCrow_1_1TemplatedGroup_1aadf863d59b551c66c94c2eb2d06863a7)`(string nameToFind)` {#classCrow_1_1TemplatedGroup_1aadf863d59b551c66c94c2eb2d06863a7}

#### `public inline override bool `[`Contains`](#classCrow_1_1TemplatedGroup_1a6dd03442c93d76c8c1aed7b6f9f4d022)`(GraphicObject goToFind)` {#classCrow_1_1TemplatedGroup_1a6dd03442c93d76c8c1aed7b6f9f4d022}

#### `protected Group `[`items`](#classCrow_1_1TemplatedGroup_1a0feb106280bbf9f106e65424f5c6c56b) {#classCrow_1_1TemplatedGroup_1a0feb106280bbf9f106e65424f5c6c56b}

#### `protected inline override void `[`loadTemplate`](#classCrow_1_1TemplatedGroup_1a1dfd24fbc91d946764f4da6ec441a41b)`(GraphicObject template)` {#classCrow_1_1TemplatedGroup_1a1dfd24fbc91d946764f4da6ec441a41b}

#### `protected inline void `[`raiseSelectedItemChanged`](#classCrow_1_1TemplatedGroup_1a7d4d2af63a2c33e523f84da67b85d9fa)`()` {#classCrow_1_1TemplatedGroup_1a7d4d2af63a2c33e523f84da67b85d9fa}

#### `protected inline void `[`loadItem`](#classCrow_1_1TemplatedGroup_1ae4c97b33cd868e22f229586246a01956)`(int i,Group page)` {#classCrow_1_1TemplatedGroup_1ae4c97b33cd868e22f229586246a01956}

#### `protected inline virtual void `[`registerItemClick`](#classCrow_1_1TemplatedGroup_1a47a6c049d45e2c45f7d0e2fc2e3587a1)`(GraphicObject g)` {#classCrow_1_1TemplatedGroup_1a47a6c049d45e2c45f7d0e2fc2e3587a1}

#### `protected inline override void `[`Dispose`](#classCrow_1_1TemplatedGroup_1ae3f24a4ab4cbd8579fe10c0d9f11c1a3)`(bool disposing)` {#classCrow_1_1TemplatedGroup_1ae3f24a4ab4cbd8579fe10c0d9f11c1a3}

# class `Crow::TextBox` {#classCrow_1_1TextBox}

```
class Crow::TextBox
  : public Crow.Label
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`TextBox`](#classCrow_1_1TextBox_1aa11ecd30f0e2b632cbaf0faf945f86c6)`()` | 
`public inline  `[`TextBox`](#classCrow_1_1TextBox_1af098178d0554753f881accffab7ba109)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`onKeyDown`](#classCrow_1_1TextBox_1aaa05fa22828c2b26ecce7a16c0200f8f)`(object sender,`[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs)` e)` | 
`public inline override void `[`onKeyPress`](#classCrow_1_1TextBox_1a9f48848622e361e2748f9abe33deca99)`(object sender,`[`KeyPressEventArgs`](#classCrow_1_1KeyPressEventArgs)` e)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1TextBox_1ab5075f36b9bb92f8bd4c15cda83e8606)`(Context gr)` | 

## Members

#### `public inline  `[`TextBox`](#classCrow_1_1TextBox_1aa11ecd30f0e2b632cbaf0faf945f86c6)`()` {#classCrow_1_1TextBox_1aa11ecd30f0e2b632cbaf0faf945f86c6}

#### `public inline  `[`TextBox`](#classCrow_1_1TextBox_1af098178d0554753f881accffab7ba109)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1TextBox_1af098178d0554753f881accffab7ba109}

#### `public inline override void `[`onKeyDown`](#classCrow_1_1TextBox_1aaa05fa22828c2b26ecce7a16c0200f8f)`(object sender,`[`KeyboardKeyEventArgs`](#classCrow_1_1KeyboardKeyEventArgs)` e)` {#classCrow_1_1TextBox_1aaa05fa22828c2b26ecce7a16c0200f8f}

#### `public inline override void `[`onKeyPress`](#classCrow_1_1TextBox_1a9f48848622e361e2748f9abe33deca99)`(object sender,`[`KeyPressEventArgs`](#classCrow_1_1KeyPressEventArgs)` e)` {#classCrow_1_1TextBox_1a9f48848622e361e2748f9abe33deca99}

#### `protected inline override void `[`onDraw`](#classCrow_1_1TextBox_1ab5075f36b9bb92f8bd4c15cda83e8606)`(Context gr)` {#classCrow_1_1TextBox_1ab5075f36b9bb92f8bd4c15cda83e8606}

# class `Crow::TextChangeEventArgs` {#classCrow_1_1TextChangeEventArgs}

```
class Crow::TextChangeEventArgs
  : public EventArgs
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public String `[`Text`](#classCrow_1_1TextChangeEventArgs_1ab4e9dd778fe02cf00e6c48ba19499d81) | 
`public inline  `[`TextChangeEventArgs`](#classCrow_1_1TextChangeEventArgs_1add648aafa36fa8865a9dce98688ecb32)`(string _newValue)` | 

## Members

#### `public String `[`Text`](#classCrow_1_1TextChangeEventArgs_1ab4e9dd778fe02cf00e6c48ba19499d81) {#classCrow_1_1TextChangeEventArgs_1ab4e9dd778fe02cf00e6c48ba19499d81}

#### `public inline  `[`TextChangeEventArgs`](#classCrow_1_1TextChangeEventArgs_1add648aafa36fa8865a9dce98688ecb32)`(string _newValue)` {#classCrow_1_1TextChangeEventArgs_1add648aafa36fa8865a9dce98688ecb32}

# class `Crow::TextRun` {#classCrow_1_1TextRun}

```
class Crow::TextRun
  : public Crow.GraphicObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`TextRun`](#classCrow_1_1TextRun_1acba38e30c9ca0e43f64c3f046b0cd989)`()` | 
`public inline  `[`TextRun`](#classCrow_1_1TextRun_1a2a192eca50bfe2f5ff1e5ad75f1df7ca)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`protected string `[`_text`](#classCrow_1_1TextRun_1a53164324e7093c7c7845f0d9539fa7e5) | 
`protected Rectangle `[`rText`](#classCrow_1_1TextRun_1a4cf829bfbb3112553a8d9875733bf105) | 
`protected float `[`widthRatio`](#classCrow_1_1TextRun_1a164381ed3dfe0cb2f4bfb3a0c29fe818) | 
`protected float `[`heightRatio`](#classCrow_1_1TextRun_1a2947aa80ef15a36c38f1c1c5cc97c3dc) | 
`protected FontExtents `[`fe`](#classCrow_1_1TextRun_1a4117316aecdd704642ba3b414eef192c) | 
`protected TextExtents `[`te`](#classCrow_1_1TextRun_1ab3aa04f6a31252c50fc66e4f3afa35c4) | 
`protected inline override int `[`measureRawSize`](#classCrow_1_1TextRun_1a5ee3b2738c4c65dbaad6de7406e55b37)`(LayoutingType lt)` | 
`protected inline override void `[`onDraw`](#classCrow_1_1TextRun_1ab4d2a03e4b8f230d707e5fb3b54a5614)`(Context gr)` | 

## Members

#### `public inline  `[`TextRun`](#classCrow_1_1TextRun_1acba38e30c9ca0e43f64c3f046b0cd989)`()` {#classCrow_1_1TextRun_1acba38e30c9ca0e43f64c3f046b0cd989}

#### `public inline  `[`TextRun`](#classCrow_1_1TextRun_1a2a192eca50bfe2f5ff1e5ad75f1df7ca)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1TextRun_1a2a192eca50bfe2f5ff1e5ad75f1df7ca}

#### `protected string `[`_text`](#classCrow_1_1TextRun_1a53164324e7093c7c7845f0d9539fa7e5) {#classCrow_1_1TextRun_1a53164324e7093c7c7845f0d9539fa7e5}

#### `protected Rectangle `[`rText`](#classCrow_1_1TextRun_1a4cf829bfbb3112553a8d9875733bf105) {#classCrow_1_1TextRun_1a4cf829bfbb3112553a8d9875733bf105}

#### `protected float `[`widthRatio`](#classCrow_1_1TextRun_1a164381ed3dfe0cb2f4bfb3a0c29fe818) {#classCrow_1_1TextRun_1a164381ed3dfe0cb2f4bfb3a0c29fe818}

#### `protected float `[`heightRatio`](#classCrow_1_1TextRun_1a2947aa80ef15a36c38f1c1c5cc97c3dc) {#classCrow_1_1TextRun_1a2947aa80ef15a36c38f1c1c5cc97c3dc}

#### `protected FontExtents `[`fe`](#classCrow_1_1TextRun_1a4117316aecdd704642ba3b414eef192c) {#classCrow_1_1TextRun_1a4117316aecdd704642ba3b414eef192c}

#### `protected TextExtents `[`te`](#classCrow_1_1TextRun_1ab3aa04f6a31252c50fc66e4f3afa35c4) {#classCrow_1_1TextRun_1ab3aa04f6a31252c50fc66e4f3afa35c4}

#### `protected inline override int `[`measureRawSize`](#classCrow_1_1TextRun_1a5ee3b2738c4c65dbaad6de7406e55b37)`(LayoutingType lt)` {#classCrow_1_1TextRun_1a5ee3b2738c4c65dbaad6de7406e55b37}

#### `protected inline override void `[`onDraw`](#classCrow_1_1TextRun_1ab4d2a03e4b8f230d707e5fb3b54a5614)`(Context gr)` {#classCrow_1_1TextRun_1ab4d2a03e4b8f230d707e5fb3b54a5614}

# class `Crow::TreeView` {#classCrow_1_1TreeView}

```
class Crow::TreeView
  : public Crow.TemplatedGroup
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`TreeView`](#classCrow_1_1TreeView_1a764338d8ef85aa090239660aab241568)`()` | 
`public inline  `[`TreeView`](#classCrow_1_1TreeView_1a5f4379e687a927365474e48f92208182)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline void `[`ExpandAll`](#classCrow_1_1TreeView_1a05d63b895721e3b2610a3694a1a7aa1c)`()` | 
`protected inline override void `[`registerItemClick`](#classCrow_1_1TreeView_1aa572910b026c174596f5c161333beacb)`(GraphicObject g)` | 

## Members

#### `public inline  `[`TreeView`](#classCrow_1_1TreeView_1a764338d8ef85aa090239660aab241568)`()` {#classCrow_1_1TreeView_1a764338d8ef85aa090239660aab241568}

#### `public inline  `[`TreeView`](#classCrow_1_1TreeView_1a5f4379e687a927365474e48f92208182)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1TreeView_1a5f4379e687a927365474e48f92208182}

#### `public inline void `[`ExpandAll`](#classCrow_1_1TreeView_1a05d63b895721e3b2610a3694a1a7aa1c)`()` {#classCrow_1_1TreeView_1a05d63b895721e3b2610a3694a1a7aa1c}

#### `protected inline override void `[`registerItemClick`](#classCrow_1_1TreeView_1aa572910b026c174596f5c161333beacb)`(GraphicObject g)` {#classCrow_1_1TreeView_1aa572910b026c174596f5c161333beacb}

# class `Crow::Trend` {#classCrow_1_1Trend}

```
class Crow::Trend
  : public Crow.GraphicObject
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline virtual void `[`AddValue`](#classCrow_1_1Trend_1a362cda2e5a1cf99ee66cff7e0c417a14)`(double _value)` | 
`public inline  `[`Trend`](#classCrow_1_1Trend_1a3d0a228e02de5b6cc54f59aa21d0d955)`()` | 
`protected inline override void `[`onDraw`](#classCrow_1_1Trend_1aba9c6162d13201d652fcdd3e9ff127dd)`(Cairo.Context gr)` | 

## Members

#### `public inline virtual void `[`AddValue`](#classCrow_1_1Trend_1a362cda2e5a1cf99ee66cff7e0c417a14)`(double _value)` {#classCrow_1_1Trend_1a362cda2e5a1cf99ee66cff7e0c417a14}

#### `public inline  `[`Trend`](#classCrow_1_1Trend_1a3d0a228e02de5b6cc54f59aa21d0d955)`()` {#classCrow_1_1Trend_1a3d0a228e02de5b6cc54f59aa21d0d955}

#### `protected inline override void `[`onDraw`](#classCrow_1_1Trend_1aba9c6162d13201d652fcdd3e9ff127dd)`(Cairo.Context gr)` {#classCrow_1_1Trend_1aba9c6162d13201d652fcdd3e9ff127dd}

# class `Crow::ValueChangeEventArgs` {#classCrow_1_1ValueChangeEventArgs}

```
class Crow::ValueChangeEventArgs
  : public EventArgs
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public string `[`MemberName`](#classCrow_1_1ValueChangeEventArgs_1af9a02a07a77b68db51e3a4c4054e7098) | 
`public object `[`NewValue`](#classCrow_1_1ValueChangeEventArgs_1a2ad0e3bca5a89d3c787b458145596b85) | 
`public inline  `[`ValueChangeEventArgs`](#classCrow_1_1ValueChangeEventArgs_1a939b28044f3af3cde6f7a144fc719ebe)`(string _memberName,object _newValue)` | 

## Members

#### `public string `[`MemberName`](#classCrow_1_1ValueChangeEventArgs_1af9a02a07a77b68db51e3a4c4054e7098) {#classCrow_1_1ValueChangeEventArgs_1af9a02a07a77b68db51e3a4c4054e7098}

#### `public object `[`NewValue`](#classCrow_1_1ValueChangeEventArgs_1a2ad0e3bca5a89d3c787b458145596b85) {#classCrow_1_1ValueChangeEventArgs_1a2ad0e3bca5a89d3c787b458145596b85}

#### `public inline  `[`ValueChangeEventArgs`](#classCrow_1_1ValueChangeEventArgs_1a939b28044f3af3cde6f7a144fc719ebe)`(string _memberName,object _newValue)` {#classCrow_1_1ValueChangeEventArgs_1a939b28044f3af3cde6f7a144fc719ebe}

# class `Crow::VerticalStack` {#classCrow_1_1VerticalStack}

```
class Crow::VerticalStack
  : public Crow.GenericStack
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`VerticalStack`](#classCrow_1_1VerticalStack_1af95ec366a67f97bf3b98b4afd016aa07)`()` | 
`public inline  `[`VerticalStack`](#classCrow_1_1VerticalStack_1ac613f709a823f49cdfb04cd24f5ace8f)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 

## Members

#### `public inline  `[`VerticalStack`](#classCrow_1_1VerticalStack_1af95ec366a67f97bf3b98b4afd016aa07)`()` {#classCrow_1_1VerticalStack_1af95ec366a67f97bf3b98b4afd016aa07}

#### `public inline  `[`VerticalStack`](#classCrow_1_1VerticalStack_1ac613f709a823f49cdfb04cd24f5ace8f)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1VerticalStack_1ac613f709a823f49cdfb04cd24f5ace8f}

# class `Crow::Window` {#classCrow_1_1Window}

```
class Crow::Window
  : public Crow.TemplatedContainer
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Window`](#classCrow_1_1Window_1aab12a6daf851f44291befcdf31ac2348)`()` | 
`public inline  `[`Window`](#classCrow_1_1Window_1a8b6e712418d70d3a58dedddf0b591960)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`onMouseMove`](#classCrow_1_1Window_1a88150a130d1349b3bc6351767cedeff9)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`public inline override void `[`onMouseDown`](#classCrow_1_1Window_1a7dabeb32cbcfc1de1ca5c515b7d2dbba)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`protected inline override void `[`loadTemplate`](#classCrow_1_1Window_1abde9040ee8f834cbcef87c619b032847)`(GraphicObject template)` | 
`protected inline void `[`onMaximized`](#classCrow_1_1Window_1abee7593ea4936ddff03eb070baf4487b)`(object sender,EventArgs e)` | 
`protected inline void `[`onUnmaximized`](#classCrow_1_1Window_1a914fff05060c7d3a32c30d917befae6e)`(object sender,EventArgs e)` | 
`protected inline void `[`onMinimized`](#classCrow_1_1Window_1abcc0ff0e42bc41f15048eacc8681687f)`(object sender,EventArgs e)` | 
`protected inline void `[`onBorderMouseLeave`](#classCrow_1_1Window_1a8a3a2692c8e930490a6ee857a0284b0b)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`protected inline void `[`onBorderMouseEnter`](#classCrow_1_1Window_1a8973bac2654f4b476146182ae90c3d38)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` | 
`protected inline void `[`butQuitPress`](#classCrow_1_1Window_1a4e3899c31a5372e048563c025a6c5596)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` | 
`protected inline void `[`close`](#classCrow_1_1Window_1a463a717c63c9df01b831bcedb6016f50)`()` | 

## Members

#### `public inline  `[`Window`](#classCrow_1_1Window_1aab12a6daf851f44291befcdf31ac2348)`()` {#classCrow_1_1Window_1aab12a6daf851f44291befcdf31ac2348}

#### `public inline  `[`Window`](#classCrow_1_1Window_1a8b6e712418d70d3a58dedddf0b591960)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Window_1a8b6e712418d70d3a58dedddf0b591960}

#### `public inline override void `[`onMouseMove`](#classCrow_1_1Window_1a88150a130d1349b3bc6351767cedeff9)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Window_1a88150a130d1349b3bc6351767cedeff9}

#### `public inline override void `[`onMouseDown`](#classCrow_1_1Window_1a7dabeb32cbcfc1de1ca5c515b7d2dbba)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1Window_1a7dabeb32cbcfc1de1ca5c515b7d2dbba}

#### `protected inline override void `[`loadTemplate`](#classCrow_1_1Window_1abde9040ee8f834cbcef87c619b032847)`(GraphicObject template)` {#classCrow_1_1Window_1abde9040ee8f834cbcef87c619b032847}

#### `protected inline void `[`onMaximized`](#classCrow_1_1Window_1abee7593ea4936ddff03eb070baf4487b)`(object sender,EventArgs e)` {#classCrow_1_1Window_1abee7593ea4936ddff03eb070baf4487b}

#### `protected inline void `[`onUnmaximized`](#classCrow_1_1Window_1a914fff05060c7d3a32c30d917befae6e)`(object sender,EventArgs e)` {#classCrow_1_1Window_1a914fff05060c7d3a32c30d917befae6e}

#### `protected inline void `[`onMinimized`](#classCrow_1_1Window_1abcc0ff0e42bc41f15048eacc8681687f)`(object sender,EventArgs e)` {#classCrow_1_1Window_1abcc0ff0e42bc41f15048eacc8681687f}

#### `protected inline void `[`onBorderMouseLeave`](#classCrow_1_1Window_1a8a3a2692c8e930490a6ee857a0284b0b)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Window_1a8a3a2692c8e930490a6ee857a0284b0b}

#### `protected inline void `[`onBorderMouseEnter`](#classCrow_1_1Window_1a8973bac2654f4b476146182ae90c3d38)`(object sender,`[`MouseMoveEventArgs`](#classCrow_1_1MouseMoveEventArgs)` e)` {#classCrow_1_1Window_1a8973bac2654f4b476146182ae90c3d38}

#### `protected inline void `[`butQuitPress`](#classCrow_1_1Window_1a4e3899c31a5372e048563c025a6c5596)`(object sender,`[`MouseButtonEventArgs`](#classCrow_1_1MouseButtonEventArgs)` e)` {#classCrow_1_1Window_1a4e3899c31a5372e048563c025a6c5596}

#### `protected inline void `[`close`](#classCrow_1_1Window_1a463a717c63c9df01b831bcedb6016f50)`()` {#classCrow_1_1Window_1a463a717c63c9df01b831bcedb6016f50}

# class `Crow::Wrapper` {#classCrow_1_1Wrapper}

```
class Crow::Wrapper
  : public Crow.GenericStack
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`Wrapper`](#classCrow_1_1Wrapper_1a5189756aa96389ef3a00984a66d7d3f4)`()` | 
`public inline  `[`Wrapper`](#classCrow_1_1Wrapper_1afe25264de05dc954b8fee2e5bb107ad9)`(`[`Interface`](#classCrow_1_1Interface)` iface)` | 
`public inline override void `[`ChildrenLayoutingConstraints`](#classCrow_1_1Wrapper_1ab20231f6794470c039439188c48bc336)`(ref LayoutingType layoutType)` | 
`public inline override void `[`ComputeChildrenPositions`](#classCrow_1_1Wrapper_1ae84649c8362ab922a3de91699a2069ba)`()` | 
`public inline override void `[`OnChildLayoutChanges`](#classCrow_1_1Wrapper_1ae19ec8702c4e9acacb58b8cf68e0fc37)`(object sender,LayoutingEventArgs arg)` | 
`public inline override bool `[`UpdateLayout`](#classCrow_1_1Wrapper_1ad5a84763205332c8bcc222592a2b27ed)`(LayoutingType layoutType)` | 
`public inline override void `[`OnLayoutChanges`](#classCrow_1_1Wrapper_1a3beedbcd9d35b7c4b4b076a9a9db2bc9)`(LayoutingType layoutType)` | 
`protected inline override int `[`measureRawSize`](#classCrow_1_1Wrapper_1a32c93e84eda3ae7d010bb97bf6c3908c)`(LayoutingType lt)` | 

## Members

#### `public inline  `[`Wrapper`](#classCrow_1_1Wrapper_1a5189756aa96389ef3a00984a66d7d3f4)`()` {#classCrow_1_1Wrapper_1a5189756aa96389ef3a00984a66d7d3f4}

#### `public inline  `[`Wrapper`](#classCrow_1_1Wrapper_1afe25264de05dc954b8fee2e5bb107ad9)`(`[`Interface`](#classCrow_1_1Interface)` iface)` {#classCrow_1_1Wrapper_1afe25264de05dc954b8fee2e5bb107ad9}

#### `public inline override void `[`ChildrenLayoutingConstraints`](#classCrow_1_1Wrapper_1ab20231f6794470c039439188c48bc336)`(ref LayoutingType layoutType)` {#classCrow_1_1Wrapper_1ab20231f6794470c039439188c48bc336}

#### `public inline override void `[`ComputeChildrenPositions`](#classCrow_1_1Wrapper_1ae84649c8362ab922a3de91699a2069ba)`()` {#classCrow_1_1Wrapper_1ae84649c8362ab922a3de91699a2069ba}

#### `public inline override void `[`OnChildLayoutChanges`](#classCrow_1_1Wrapper_1ae19ec8702c4e9acacb58b8cf68e0fc37)`(object sender,LayoutingEventArgs arg)` {#classCrow_1_1Wrapper_1ae19ec8702c4e9acacb58b8cf68e0fc37}

#### `public inline override bool `[`UpdateLayout`](#classCrow_1_1Wrapper_1ad5a84763205332c8bcc222592a2b27ed)`(LayoutingType layoutType)` {#classCrow_1_1Wrapper_1ad5a84763205332c8bcc222592a2b27ed}

#### `public inline override void `[`OnLayoutChanges`](#classCrow_1_1Wrapper_1a3beedbcd9d35b7c4b4b076a9a9db2bc9)`(LayoutingType layoutType)` {#classCrow_1_1Wrapper_1a3beedbcd9d35b7c4b4b076a9a9db2bc9}

#### `protected inline override int `[`measureRawSize`](#classCrow_1_1Wrapper_1a32c93e84eda3ae7d010bb97bf6c3908c)`(LayoutingType lt)` {#classCrow_1_1Wrapper_1a32c93e84eda3ae7d010bb97bf6c3908c}

# class `Crow::XCursor` {#classCrow_1_1XCursor}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uint `[`Width`](#classCrow_1_1XCursor_1a9e8fb338f4b0257f4cac4fe8d9b0051d) | 
`public uint `[`Height`](#classCrow_1_1XCursor_1addf38a9894189f1be1ec4056671b68de) | 
`public uint `[`Xhot`](#classCrow_1_1XCursor_1a1e013ed8cd7f53614eb608852190b6b3) | 
`public uint `[`Yhot`](#classCrow_1_1XCursor_1a548283d17e3c27f687624a198ce62bf9) | 
`public uint `[`Delay`](#classCrow_1_1XCursor_1a3c27b71db3559c52b16d44ce03bd1acf) | 
`public byte [] `[`data`](#classCrow_1_1XCursor_1a22852ef13917832fce92177b8666bd38) | 
`public inline  `[`XCursor`](#classCrow_1_1XCursor_1a56b91bb3c565655a3fa864c99aefd8de)`()` | 

## Members

#### `public uint `[`Width`](#classCrow_1_1XCursor_1a9e8fb338f4b0257f4cac4fe8d9b0051d) {#classCrow_1_1XCursor_1a9e8fb338f4b0257f4cac4fe8d9b0051d}

#### `public uint `[`Height`](#classCrow_1_1XCursor_1addf38a9894189f1be1ec4056671b68de) {#classCrow_1_1XCursor_1addf38a9894189f1be1ec4056671b68de}

#### `public uint `[`Xhot`](#classCrow_1_1XCursor_1a1e013ed8cd7f53614eb608852190b6b3) {#classCrow_1_1XCursor_1a1e013ed8cd7f53614eb608852190b6b3}

#### `public uint `[`Yhot`](#classCrow_1_1XCursor_1a548283d17e3c27f687624a198ce62bf9) {#classCrow_1_1XCursor_1a548283d17e3c27f687624a198ce62bf9}

#### `public uint `[`Delay`](#classCrow_1_1XCursor_1a3c27b71db3559c52b16d44ce03bd1acf) {#classCrow_1_1XCursor_1a3c27b71db3559c52b16d44ce03bd1acf}

#### `public byte [] `[`data`](#classCrow_1_1XCursor_1a22852ef13917832fce92177b8666bd38) {#classCrow_1_1XCursor_1a22852ef13917832fce92177b8666bd38}

#### `public inline  `[`XCursor`](#classCrow_1_1XCursor_1a56b91bb3c565655a3fa864c99aefd8de)`()` {#classCrow_1_1XCursor_1a56b91bb3c565655a3fa864c99aefd8de}

# class `Crow::XCursorFile` {#classCrow_1_1XCursorFile}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public List< XCursor > `[`Cursors`](#classCrow_1_1XCursorFile_1a45cc1eaf854a44a223d78d9a7e29f2a4) | 

## Members

#### `public List< XCursor > `[`Cursors`](#classCrow_1_1XCursorFile_1a45cc1eaf854a44a223d78d9a7e29f2a4) {#classCrow_1_1XCursorFile_1a45cc1eaf854a44a223d78d9a7e29f2a4}

# struct `Crow::Color` {#structCrow_1_1Color}

Universal [Color](#structCrow_1_1Color) structure

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public double `[`A`](#structCrow_1_1Color_1a0e35dd70b436f3445dc38c21f4461dc5) | 
`public double `[`R`](#structCrow_1_1Color_1af0eb3cb6349faa86a34d8f1c403565ed) | 
`public double `[`G`](#structCrow_1_1Color_1ad4812d56172c7be3a6caa154345f7a26) | 
`public double `[`B`](#structCrow_1_1Color_1aaf9b198e563071ddc14af9fccbdf2987) | 
`public inline  `[`Color`](#structCrow_1_1Color_1a24927eb6ec4288b8aa7bd4f74823428f)`(double _R,double _G,double _B,double _A)` | 
`public inline `[`Color`](#structCrow_1_1Color)` `[`AdjustAlpha`](#structCrow_1_1Color_1a75da176ae4b53684bbfe97fbe55db9ee)`(double _A)` | 
`public inline void `[`ResetName`](#structCrow_1_1Color_1ae0f39f487d9dbfe7ef4bb8ded542924a)`()` | 
`public inline void `[`ReadXml`](#structCrow_1_1Color_1aad30af2f52f5e8a90d572fb268d27105)`(System.Xml.XmlReader reader)` | 
`public inline void `[`WriteXml`](#structCrow_1_1Color_1a933d33806b81581371e82039a3ae116d)`(System.Xml.XmlWriter writer)` | 
`public inline System.Xml.Schema.XmlSchema `[`GetSchema`](#structCrow_1_1Color_1a1171e478aa2c1e08027b5fc6c7d6b1fe)`()` | 
`public inline override int `[`GetHashCode`](#structCrow_1_1Color_1a55b6bc93335c07aa21301ca83638933f)`()` | 
`public inline override bool `[`Equals`](#structCrow_1_1Color_1a42c1cd63340ef9c894871767234a562f)`(object obj)` | 
`public inline override string `[`ToString`](#structCrow_1_1Color_1aeb41eff036238f91b2bc5e28e11b1a4f)`()` | 

## Members

#### `public double `[`A`](#structCrow_1_1Color_1a0e35dd70b436f3445dc38c21f4461dc5) {#structCrow_1_1Color_1a0e35dd70b436f3445dc38c21f4461dc5}

#### `public double `[`R`](#structCrow_1_1Color_1af0eb3cb6349faa86a34d8f1c403565ed) {#structCrow_1_1Color_1af0eb3cb6349faa86a34d8f1c403565ed}

#### `public double `[`G`](#structCrow_1_1Color_1ad4812d56172c7be3a6caa154345f7a26) {#structCrow_1_1Color_1ad4812d56172c7be3a6caa154345f7a26}

#### `public double `[`B`](#structCrow_1_1Color_1aaf9b198e563071ddc14af9fccbdf2987) {#structCrow_1_1Color_1aaf9b198e563071ddc14af9fccbdf2987}

#### `public inline  `[`Color`](#structCrow_1_1Color_1a24927eb6ec4288b8aa7bd4f74823428f)`(double _R,double _G,double _B,double _A)` {#structCrow_1_1Color_1a24927eb6ec4288b8aa7bd4f74823428f}

#### `public inline `[`Color`](#structCrow_1_1Color)` `[`AdjustAlpha`](#structCrow_1_1Color_1a75da176ae4b53684bbfe97fbe55db9ee)`(double _A)` {#structCrow_1_1Color_1a75da176ae4b53684bbfe97fbe55db9ee}

#### `public inline void `[`ResetName`](#structCrow_1_1Color_1ae0f39f487d9dbfe7ef4bb8ded542924a)`()` {#structCrow_1_1Color_1ae0f39f487d9dbfe7ef4bb8ded542924a}

#### `public inline void `[`ReadXml`](#structCrow_1_1Color_1aad30af2f52f5e8a90d572fb268d27105)`(System.Xml.XmlReader reader)` {#structCrow_1_1Color_1aad30af2f52f5e8a90d572fb268d27105}

#### `public inline void `[`WriteXml`](#structCrow_1_1Color_1a933d33806b81581371e82039a3ae116d)`(System.Xml.XmlWriter writer)` {#structCrow_1_1Color_1a933d33806b81581371e82039a3ae116d}

#### `public inline System.Xml.Schema.XmlSchema `[`GetSchema`](#structCrow_1_1Color_1a1171e478aa2c1e08027b5fc6c7d6b1fe)`()` {#structCrow_1_1Color_1a1171e478aa2c1e08027b5fc6c7d6b1fe}

#### `public inline override int `[`GetHashCode`](#structCrow_1_1Color_1a55b6bc93335c07aa21301ca83638933f)`()` {#structCrow_1_1Color_1a55b6bc93335c07aa21301ca83638933f}

#### `public inline override bool `[`Equals`](#structCrow_1_1Color_1a42c1cd63340ef9c894871767234a562f)`(object obj)` {#structCrow_1_1Color_1a42c1cd63340ef9c894871767234a562f}

#### `public inline override string `[`ToString`](#structCrow_1_1Color_1aeb41eff036238f91b2bc5e28e11b1a4f)`()` {#structCrow_1_1Color_1aeb41eff036238f91b2bc5e28e11b1a4f}

# struct `Crow::KeyboardState` {#structCrow_1_1KeyboardState}

```
struct Crow::KeyboardState
  : public IEquatable< KeyboardState >
```  

Encapsulates the state of a Keyboard device.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public const int `[`IntSize`](#structCrow_1_1KeyboardState_1a33eb76b9e02fbe98bd3a11821111a0ad) | 
`public const int `[`NumInts`](#structCrow_1_1KeyboardState_1a202461fee78b3f5edad4eddaf06958cd) | 
`public unsafe fixed int `[`Keys`](#structCrow_1_1KeyboardState_1a3a6b39bf7bb6e593611a736b78ea97c3) | 
`public bool `[`is_connected`](#structCrow_1_1KeyboardState_1a0f627c9f927447de655547caab666666) | 
`public inline bool `[`IsKeyDown`](#structCrow_1_1KeyboardState_1a04b235c37d81a3c384e5c7875115b71d)`(`[`Key`](#namespaceCrow_1a7845aa9377a91305ec2ae50b8a1ea3a3)` key)` | Gets a System.Boolean indicating whether this key is down.
`public inline bool `[`IsKeyDown`](#structCrow_1_1KeyboardState_1ac7daaf21537ed99b34ce3c52ce3f0c8f)`(short code)` | Gets a System.Boolean indicating whether this scan code is down.
`public inline bool `[`IsKeyUp`](#structCrow_1_1KeyboardState_1a78a0a2e6d83e47b80f753246609ea245)`(`[`Key`](#namespaceCrow_1a7845aa9377a91305ec2ae50b8a1ea3a3)` key)` | Gets a System.Boolean indicating whether this key is up.
`public inline bool `[`IsKeyUp`](#structCrow_1_1KeyboardState_1ad082e6af485173fe9f726e50a7ae5361)`(short code)` | Gets a System.Boolean indicating whether this scan code is down.
`public inline override bool `[`Equals`](#structCrow_1_1KeyboardState_1a0f113bc4689a61b5f513171b735f1a7c)`(object obj)` | Compares to an object instance for equality.
`public inline override int `[`GetHashCode`](#structCrow_1_1KeyboardState_1afcd7462d35e05cfe20e30f67d7cb3585)`()` | Generates a hashcode for the current instance.
`public inline void `[`SetKeyState`](#structCrow_1_1KeyboardState_1a8a4699e76514762ea09f94af4362190f)`(`[`Key`](#namespaceCrow_1a7845aa9377a91305ec2ae50b8a1ea3a3)` key,bool down)` | 
`public inline bool `[`Equals`](#structCrow_1_1KeyboardState_1a6863c8f39053dc48a773a79152e0f53d)`(`[`KeyboardState`](#structCrow_1_1KeyboardState)` other)` | Compares two [KeyboardState](#structCrow_1_1KeyboardState) instances.

## Members

#### `public const int `[`IntSize`](#structCrow_1_1KeyboardState_1a33eb76b9e02fbe98bd3a11821111a0ad) {#structCrow_1_1KeyboardState_1a33eb76b9e02fbe98bd3a11821111a0ad}

#### `public const int `[`NumInts`](#structCrow_1_1KeyboardState_1a202461fee78b3f5edad4eddaf06958cd) {#structCrow_1_1KeyboardState_1a202461fee78b3f5edad4eddaf06958cd}

#### `public unsafe fixed int `[`Keys`](#structCrow_1_1KeyboardState_1a3a6b39bf7bb6e593611a736b78ea97c3) {#structCrow_1_1KeyboardState_1a3a6b39bf7bb6e593611a736b78ea97c3}

#### `public bool `[`is_connected`](#structCrow_1_1KeyboardState_1a0f627c9f927447de655547caab666666) {#structCrow_1_1KeyboardState_1a0f627c9f927447de655547caab666666}

#### `public inline bool `[`IsKeyDown`](#structCrow_1_1KeyboardState_1a04b235c37d81a3c384e5c7875115b71d)`(`[`Key`](#namespaceCrow_1a7845aa9377a91305ec2ae50b8a1ea3a3)` key)` {#structCrow_1_1KeyboardState_1a04b235c37d81a3c384e5c7875115b71d}

Gets a System.Boolean indicating whether this key is down.

#### Parameters
* `key` The OpenTK.Input.Key to check.

#### `public inline bool `[`IsKeyDown`](#structCrow_1_1KeyboardState_1ac7daaf21537ed99b34ce3c52ce3f0c8f)`(short code)` {#structCrow_1_1KeyboardState_1ac7daaf21537ed99b34ce3c52ce3f0c8f}

Gets a System.Boolean indicating whether this scan code is down.

#### Parameters
* `code` The scan code to check.

#### `public inline bool `[`IsKeyUp`](#structCrow_1_1KeyboardState_1a78a0a2e6d83e47b80f753246609ea245)`(`[`Key`](#namespaceCrow_1a7845aa9377a91305ec2ae50b8a1ea3a3)` key)` {#structCrow_1_1KeyboardState_1a78a0a2e6d83e47b80f753246609ea245}

Gets a System.Boolean indicating whether this key is up.

#### Parameters
* `key` The OpenTK.Input.Key to check.

#### `public inline bool `[`IsKeyUp`](#structCrow_1_1KeyboardState_1ad082e6af485173fe9f726e50a7ae5361)`(short code)` {#structCrow_1_1KeyboardState_1ad082e6af485173fe9f726e50a7ae5361}

Gets a System.Boolean indicating whether this scan code is down.

#### Parameters
* `code` The scan code to check.

#### `public inline override bool `[`Equals`](#structCrow_1_1KeyboardState_1a0f113bc4689a61b5f513171b735f1a7c)`(object obj)` {#structCrow_1_1KeyboardState_1a0f113bc4689a61b5f513171b735f1a7c}

Compares to an object instance for equality.

#### Parameters
* `obj` The System.Object to compare to. 

#### Returns
True if this instance is equal to obj; false otherwise.

#### `public inline override int `[`GetHashCode`](#structCrow_1_1KeyboardState_1afcd7462d35e05cfe20e30f67d7cb3585)`()` {#structCrow_1_1KeyboardState_1afcd7462d35e05cfe20e30f67d7cb3585}

Generates a hashcode for the current instance.

#### Returns
A System.Int32 represting the hashcode for this instance.

#### `public inline void `[`SetKeyState`](#structCrow_1_1KeyboardState_1a8a4699e76514762ea09f94af4362190f)`(`[`Key`](#namespaceCrow_1a7845aa9377a91305ec2ae50b8a1ea3a3)` key,bool down)` {#structCrow_1_1KeyboardState_1a8a4699e76514762ea09f94af4362190f}

#### `public inline bool `[`Equals`](#structCrow_1_1KeyboardState_1a6863c8f39053dc48a773a79152e0f53d)`(`[`KeyboardState`](#structCrow_1_1KeyboardState)` other)` {#structCrow_1_1KeyboardState_1a6863c8f39053dc48a773a79152e0f53d}

Compares two [KeyboardState](#structCrow_1_1KeyboardState) instances.

#### Parameters
* `other` The instance to compare two.

#### Returns
True, if both instances are equal; false otherwise.

# struct `Crow::LayoutingQueueItem` {#structCrow_1_1LayoutingQueueItem}

Element class of the LayoutingQueue

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public ILayoutable `[`Layoutable`](#structCrow_1_1LayoutingQueueItem_1a487aa1aaef024ace0379a08ece91bc16) | Instance of widget to be layouted
`public LayoutingType `[`LayoutType`](#structCrow_1_1LayoutingQueueItem_1a8c5ade35f17ee10044af2ac23a8c6bf9) | Bitfield containing the element of the layout to performs (x\|y\|width\|height)
`public int `[`LayoutingTries`](#structCrow_1_1LayoutingQueueItem_1a724241122a343f5a5e941df5a52badef) | Unsuccessfull UpdateLayout and requeueing count
`public int `[`DiscardCount`](#structCrow_1_1LayoutingQueueItem_1ab1d75e1685699c43782484aa2d62a02d) | 
`public inline  `[`LayoutingQueueItem`](#structCrow_1_1LayoutingQueueItem_1adc9c8fef9421acc6415dedf6220b825a)`(LayoutingType _layoutType,ILayoutable _graphicObject)` | 
`public inline void `[`ProcessLayouting`](#structCrow_1_1LayoutingQueueItem_1a7cf22585f2f56acb82542de7ddd75c94)`()` | 
`public inline override string `[`ToString`](#structCrow_1_1LayoutingQueueItem_1a4d48dac418aa82497dd4ad5a38ac0b1a)`()` | 

## Members

#### `public ILayoutable `[`Layoutable`](#structCrow_1_1LayoutingQueueItem_1a487aa1aaef024ace0379a08ece91bc16) {#structCrow_1_1LayoutingQueueItem_1a487aa1aaef024ace0379a08ece91bc16}

Instance of widget to be layouted

#### `public LayoutingType `[`LayoutType`](#structCrow_1_1LayoutingQueueItem_1a8c5ade35f17ee10044af2ac23a8c6bf9) {#structCrow_1_1LayoutingQueueItem_1a8c5ade35f17ee10044af2ac23a8c6bf9}

Bitfield containing the element of the layout to performs (x|y|width|height)

#### `public int `[`LayoutingTries`](#structCrow_1_1LayoutingQueueItem_1a724241122a343f5a5e941df5a52badef) {#structCrow_1_1LayoutingQueueItem_1a724241122a343f5a5e941df5a52badef}

Unsuccessfull UpdateLayout and requeueing count

#### `public int `[`DiscardCount`](#structCrow_1_1LayoutingQueueItem_1ab1d75e1685699c43782484aa2d62a02d) {#structCrow_1_1LayoutingQueueItem_1ab1d75e1685699c43782484aa2d62a02d}

#### `public inline  `[`LayoutingQueueItem`](#structCrow_1_1LayoutingQueueItem_1adc9c8fef9421acc6415dedf6220b825a)`(LayoutingType _layoutType,ILayoutable _graphicObject)` {#structCrow_1_1LayoutingQueueItem_1adc9c8fef9421acc6415dedf6220b825a}

#### `public inline void `[`ProcessLayouting`](#structCrow_1_1LayoutingQueueItem_1a7cf22585f2f56acb82542de7ddd75c94)`()` {#structCrow_1_1LayoutingQueueItem_1a7cf22585f2f56acb82542de7ddd75c94}

#### `public inline override string `[`ToString`](#structCrow_1_1LayoutingQueueItem_1a4d48dac418aa82497dd4ad5a38ac0b1a)`()` {#structCrow_1_1LayoutingQueueItem_1a4d48dac418aa82497dd4ad5a38ac0b1a}

# struct `Crow::Measure` {#structCrow_1_1Measure}

[Measure](#structCrow_1_1Measure) class allow proportional sizes as well as stretched and fit on content.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`Value`](#structCrow_1_1Measure_1aa789f80eb516c8ba0e1a07e64b1b536e) | Integer value of the measure
`public `[`Unit`](#namespaceCrow_1ae726619236e6699864a1846573135c15)` `[`Units`](#structCrow_1_1Measure_1aef1012c396f25ccad0bd56b8090ba47e) | Measurement unit
`public inline  `[`Measure`](#structCrow_1_1Measure_1a89a81b032d432792e69c6fcd7f273587)`(int _value,`[`Unit`](#namespaceCrow_1ae726619236e6699864a1846573135c15)` _units)` | 
`public inline override int `[`GetHashCode`](#structCrow_1_1Measure_1a701eddf8f82a913f8eb1ad6a9eaac8f1)`()` | 
`public inline override bool `[`Equals`](#structCrow_1_1Measure_1a185c54ba215da401856ab9630e507c93)`(object obj)` | 
`public inline override string `[`ToString`](#structCrow_1_1Measure_1a095b205fcd471f8dc74e17ef0ad25eaf)`()` | 

## Members

#### `public int `[`Value`](#structCrow_1_1Measure_1aa789f80eb516c8ba0e1a07e64b1b536e) {#structCrow_1_1Measure_1aa789f80eb516c8ba0e1a07e64b1b536e}

Integer value of the measure

#### `public `[`Unit`](#namespaceCrow_1ae726619236e6699864a1846573135c15)` `[`Units`](#structCrow_1_1Measure_1aef1012c396f25ccad0bd56b8090ba47e) {#structCrow_1_1Measure_1aef1012c396f25ccad0bd56b8090ba47e}

Measurement unit

#### `public inline  `[`Measure`](#structCrow_1_1Measure_1a89a81b032d432792e69c6fcd7f273587)`(int _value,`[`Unit`](#namespaceCrow_1ae726619236e6699864a1846573135c15)` _units)` {#structCrow_1_1Measure_1a89a81b032d432792e69c6fcd7f273587}

#### `public inline override int `[`GetHashCode`](#structCrow_1_1Measure_1a701eddf8f82a913f8eb1ad6a9eaac8f1)`()` {#structCrow_1_1Measure_1a701eddf8f82a913f8eb1ad6a9eaac8f1}

#### `public inline override bool `[`Equals`](#structCrow_1_1Measure_1a185c54ba215da401856ab9630e507c93)`(object obj)` {#structCrow_1_1Measure_1a185c54ba215da401856ab9630e507c93}

#### `public inline override string `[`ToString`](#structCrow_1_1Measure_1a095b205fcd471f8dc74e17ef0ad25eaf)`()` {#structCrow_1_1Measure_1a095b205fcd471f8dc74e17ef0ad25eaf}

# struct `Crow::MouseScroll` {#structCrow_1_1MouseScroll}

```
struct Crow::MouseScroll
  : public IEquatable< MouseScroll >
```  

Represents the state of a mouse wheel.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline override string `[`ToString`](#structCrow_1_1MouseScroll_1a48b635ea6e216df77e82560876436698)`()` | Returns a System.String that represents the current OpenTK.Input.MouseScroll.
`public inline override int `[`GetHashCode`](#structCrow_1_1MouseScroll_1aa0a6de196b22fd5d447f53df93c1404d)`()` | Serves as a hash function for a OpenTK.Input.MouseScroll object.
`public inline override bool `[`Equals`](#structCrow_1_1MouseScroll_1ae08f0c436ae0bb9db116ef316e8311e4)`(object obj)` | Determines whether the specified System.Object is equal to the current OpenTK.Input.MouseScroll.
`public inline bool `[`Equals`](#structCrow_1_1MouseScroll_1a955f20e7a01450f3dd96817e70c84651)`(`[`MouseScroll`](#structCrow_1_1MouseScroll)` other)` | Determines whether the specified OpenTK.Input.MouseScroll is equal to the current OpenTK.Input.MouseScroll.

## Members

#### `public inline override string `[`ToString`](#structCrow_1_1MouseScroll_1a48b635ea6e216df77e82560876436698)`()` {#structCrow_1_1MouseScroll_1a48b635ea6e216df77e82560876436698}

Returns a System.String that represents the current OpenTK.Input.MouseScroll.

#### Returns
A System.String that represents the current OpenTK.Input.MouseScroll.

#### `public inline override int `[`GetHashCode`](#structCrow_1_1MouseScroll_1aa0a6de196b22fd5d447f53df93c1404d)`()` {#structCrow_1_1MouseScroll_1aa0a6de196b22fd5d447f53df93c1404d}

Serves as a hash function for a OpenTK.Input.MouseScroll object.

#### Returns
A hash code for this instance that is suitable for use in hashing algorithms and data structures such as a hash table.

#### `public inline override bool `[`Equals`](#structCrow_1_1MouseScroll_1ae08f0c436ae0bb9db116ef316e8311e4)`(object obj)` {#structCrow_1_1MouseScroll_1ae08f0c436ae0bb9db116ef316e8311e4}

Determines whether the specified System.Object is equal to the current OpenTK.Input.MouseScroll.

#### Parameters
* `obj` The System.Object to compare with the current OpenTK.Input.MouseScroll.

#### Returns
`true` if the specified System.Object is equal to the current OpenTK.Input.MouseScroll; otherwise, `false`.

#### `public inline bool `[`Equals`](#structCrow_1_1MouseScroll_1a955f20e7a01450f3dd96817e70c84651)`(`[`MouseScroll`](#structCrow_1_1MouseScroll)` other)` {#structCrow_1_1MouseScroll_1a955f20e7a01450f3dd96817e70c84651}

Determines whether the specified OpenTK.Input.MouseScroll is equal to the current OpenTK.Input.MouseScroll.

#### Parameters
* `other` The OpenTK.Input.MouseScroll to compare with the current OpenTK.Input.MouseScroll.

#### Returns
`true` if the specified OpenTK.Input.MouseScroll is equal to the current OpenTK.Input.MouseScroll; otherwise, `false`.

# struct `Crow::MouseState` {#structCrow_1_1MouseState}

```
struct Crow::MouseState
  : public IEquatable< MouseState >
```  

Encapsulates the state of a mouse device.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public const int `[`MaxButtons`](#structCrow_1_1MouseState_1abd9807eeb995704450d2aeb0fb098c1e) | 
`public Point `[`position`](#structCrow_1_1MouseState_1ab52a1ae1fd88959da35a1cf10d61dd18) | 
`public `[`MouseScroll`](#structCrow_1_1MouseScroll)` `[`scroll`](#structCrow_1_1MouseState_1ac2ba51a1fed19b75dfb9c2a08de7717f) | 
`public ushort `[`buttons`](#structCrow_1_1MouseState_1ab54a32d8401c9820bb74d08fa0d2f5ed) | 
`public bool `[`is_connected`](#structCrow_1_1MouseState_1aed307a8e500ab71203bcacf2fec6d432) | 
`public inline bool `[`IsButtonDown`](#structCrow_1_1MouseState_1ae7d664cd72500e84f2abb849f79b94f2)`(`[`MouseButton`](#namespaceCrow_1ab75a6ce3788c6add50600d6b392b0bb4)` button)` | Gets a System.Boolean indicating whether this button is down.
`public inline bool `[`IsButtonUp`](#structCrow_1_1MouseState_1af8feca9071b73da2f3a50f18686cb18c)`(`[`MouseButton`](#namespaceCrow_1ab75a6ce3788c6add50600d6b392b0bb4)` button)` | Gets a System.Boolean indicating whether this button is up.
`public inline override bool `[`Equals`](#structCrow_1_1MouseState_1aef86d28e8fccca69751c2d59abe37b1e)`(object obj)` | Compares to an object instance for equality.
`public inline override int `[`GetHashCode`](#structCrow_1_1MouseState_1a4bfd37830c02fe8fa0a164d1a17f2b3a)`()` | Generates a hashcode for the current instance.
`public inline override string `[`ToString`](#structCrow_1_1MouseState_1a48e8a03d49e64143f9205a3a54e00a79)`()` | Returns a System.String that represents the current OpenTK.Input.MouseState.
`public inline void `[`EnableBit`](#structCrow_1_1MouseState_1a0e2d3f08223d8c5639781fa34ed1d6ca)`(int offset)` | 
`public inline void `[`DisableBit`](#structCrow_1_1MouseState_1af76de98b10428c183cde3ff72fa5db93)`(int offset)` | 
`public inline bool `[`Equals`](#structCrow_1_1MouseState_1a9c7bf0b74b1f1185c81e350e42b7f031)`(`[`MouseState`](#structCrow_1_1MouseState)` other)` | Compares two [MouseState](#structCrow_1_1MouseState) instances.

## Members

#### `public const int `[`MaxButtons`](#structCrow_1_1MouseState_1abd9807eeb995704450d2aeb0fb098c1e) {#structCrow_1_1MouseState_1abd9807eeb995704450d2aeb0fb098c1e}

#### `public Point `[`position`](#structCrow_1_1MouseState_1ab52a1ae1fd88959da35a1cf10d61dd18) {#structCrow_1_1MouseState_1ab52a1ae1fd88959da35a1cf10d61dd18}

#### `public `[`MouseScroll`](#structCrow_1_1MouseScroll)` `[`scroll`](#structCrow_1_1MouseState_1ac2ba51a1fed19b75dfb9c2a08de7717f) {#structCrow_1_1MouseState_1ac2ba51a1fed19b75dfb9c2a08de7717f}

#### `public ushort `[`buttons`](#structCrow_1_1MouseState_1ab54a32d8401c9820bb74d08fa0d2f5ed) {#structCrow_1_1MouseState_1ab54a32d8401c9820bb74d08fa0d2f5ed}

#### `public bool `[`is_connected`](#structCrow_1_1MouseState_1aed307a8e500ab71203bcacf2fec6d432) {#structCrow_1_1MouseState_1aed307a8e500ab71203bcacf2fec6d432}

#### `public inline bool `[`IsButtonDown`](#structCrow_1_1MouseState_1ae7d664cd72500e84f2abb849f79b94f2)`(`[`MouseButton`](#namespaceCrow_1ab75a6ce3788c6add50600d6b392b0bb4)` button)` {#structCrow_1_1MouseState_1ae7d664cd72500e84f2abb849f79b94f2}

Gets a System.Boolean indicating whether this button is down.

#### Parameters
* `button` The OpenTK.Input.MouseButton to check.

#### `public inline bool `[`IsButtonUp`](#structCrow_1_1MouseState_1af8feca9071b73da2f3a50f18686cb18c)`(`[`MouseButton`](#namespaceCrow_1ab75a6ce3788c6add50600d6b392b0bb4)` button)` {#structCrow_1_1MouseState_1af8feca9071b73da2f3a50f18686cb18c}

Gets a System.Boolean indicating whether this button is up.

#### Parameters
* `button` The OpenTK.Input.MouseButton to check.

#### `public inline override bool `[`Equals`](#structCrow_1_1MouseState_1aef86d28e8fccca69751c2d59abe37b1e)`(object obj)` {#structCrow_1_1MouseState_1aef86d28e8fccca69751c2d59abe37b1e}

Compares to an object instance for equality.

#### Parameters
* `obj` The System.Object to compare to. 

#### Returns
True if this instance is equal to obj; false otherwise.

#### `public inline override int `[`GetHashCode`](#structCrow_1_1MouseState_1a4bfd37830c02fe8fa0a164d1a17f2b3a)`()` {#structCrow_1_1MouseState_1a4bfd37830c02fe8fa0a164d1a17f2b3a}

Generates a hashcode for the current instance.

#### Returns
A System.Int32 represting the hashcode for this instance.

#### `public inline override string `[`ToString`](#structCrow_1_1MouseState_1a48e8a03d49e64143f9205a3a54e00a79)`()` {#structCrow_1_1MouseState_1a48e8a03d49e64143f9205a3a54e00a79}

Returns a System.String that represents the current OpenTK.Input.MouseState.

#### Returns
A System.String that represents the current OpenTK.Input.MouseState.

#### `public inline void `[`EnableBit`](#structCrow_1_1MouseState_1a0e2d3f08223d8c5639781fa34ed1d6ca)`(int offset)` {#structCrow_1_1MouseState_1a0e2d3f08223d8c5639781fa34ed1d6ca}

#### `public inline void `[`DisableBit`](#structCrow_1_1MouseState_1af76de98b10428c183cde3ff72fa5db93)`(int offset)` {#structCrow_1_1MouseState_1af76de98b10428c183cde3ff72fa5db93}

#### `public inline bool `[`Equals`](#structCrow_1_1MouseState_1a9c7bf0b74b1f1185c81e350e42b7f031)`(`[`MouseState`](#structCrow_1_1MouseState)` other)` {#structCrow_1_1MouseState_1a9c7bf0b74b1f1185c81e350e42b7f031}

Compares two [MouseState](#structCrow_1_1MouseState) instances.

#### Parameters
* `other` The instance to compare two.

#### Returns
True, if both instances are equal; false otherwise.

# struct `Crow::Point` {#structCrow_1_1Point}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`_x`](#structCrow_1_1Point_1a238d0ea19ef4e8c48d88eab8d8c9ac33) | 
`public int `[`_y`](#structCrow_1_1Point_1a277e8046583f407503b3bdd5ba9744d2) | 
`public inline  `[`Point`](#structCrow_1_1Point_1a1ae325e7f7a1452061a06c386c33b2c4)`(int x,int y)` | 
`public inline override string `[`ToString`](#structCrow_1_1Point_1a5f067806799d9d4c2d16b98070b8d27d)`()` | 
`public inline override bool `[`Equals`](#structCrow_1_1Point_1a4349c8a1fe9c1fb15f5ad59e93b27d24)`(object obj)` | 
`public inline override int `[`GetHashCode`](#structCrow_1_1Point_1a590b4f616d5d4f56fa9e2a7f03418d33)`()` | 

## Members

#### `public int `[`_x`](#structCrow_1_1Point_1a238d0ea19ef4e8c48d88eab8d8c9ac33) {#structCrow_1_1Point_1a238d0ea19ef4e8c48d88eab8d8c9ac33}

#### `public int `[`_y`](#structCrow_1_1Point_1a277e8046583f407503b3bdd5ba9744d2) {#structCrow_1_1Point_1a277e8046583f407503b3bdd5ba9744d2}

#### `public inline  `[`Point`](#structCrow_1_1Point_1a1ae325e7f7a1452061a06c386c33b2c4)`(int x,int y)` {#structCrow_1_1Point_1a1ae325e7f7a1452061a06c386c33b2c4}

#### `public inline override string `[`ToString`](#structCrow_1_1Point_1a5f067806799d9d4c2d16b98070b8d27d)`()` {#structCrow_1_1Point_1a5f067806799d9d4c2d16b98070b8d27d}

#### `public inline override bool `[`Equals`](#structCrow_1_1Point_1a4349c8a1fe9c1fb15f5ad59e93b27d24)`(object obj)` {#structCrow_1_1Point_1a4349c8a1fe9c1fb15f5ad59e93b27d24}

#### `public inline override int `[`GetHashCode`](#structCrow_1_1Point_1a590b4f616d5d4f56fa9e2a7f03418d33)`()` {#structCrow_1_1Point_1a590b4f616d5d4f56fa9e2a7f03418d33}

# struct `Crow::Rectangle` {#structCrow_1_1Rectangle}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`X`](#structCrow_1_1Rectangle_1aeb2a1b40facf101594a4ff3b9dd8dd33) | 
`public int `[`Y`](#structCrow_1_1Rectangle_1adbc3608ff51e912a6976e04629654831) | 
`public int `[`Width`](#structCrow_1_1Rectangle_1a1165b698ab3ec576c7a978af89ce0f03) | 
`public int `[`Height`](#structCrow_1_1Rectangle_1a2b4de500596c26b1134eaadbe9dbb1d6) | 
`public inline  `[`Rectangle`](#structCrow_1_1Rectangle_1a0d5ace50c1ce91ddf2d324f4c031e42c)`(Point p,Size s)` | 
`public inline  `[`Rectangle`](#structCrow_1_1Rectangle_1a5888c15a0dd9d97bf201cd737537cbf1)`(Size s)` | 
`public inline  `[`Rectangle`](#structCrow_1_1Rectangle_1ad371b260d24fd45f363568b4641258c2)`(int x,int y,int width,int height)` | 
`public inline void `[`Inflate`](#structCrow_1_1Rectangle_1ad1044b76dda68ce0fe373436a982934b)`(int xDelta,int yDelta)` | 
`public inline void `[`Inflate`](#structCrow_1_1Rectangle_1a842087bd618ede61acc708e277880d3b)`(int delta)` | 
`public inline bool `[`ContainsOrIsEqual`](#structCrow_1_1Rectangle_1a9ec1d9a8fbf9efcaedbf3ef40a01131c)`(Point p)` | 
`public inline bool `[`ContainsOrIsEqual`](#structCrow_1_1Rectangle_1af070d8614c5aa98520b67c096d77b7fe)`(Rectangle r)` | 
`public inline bool `[`Intersect`](#structCrow_1_1Rectangle_1a1fbab82b8b90558360954572e75a07cd)`(Rectangle r)` | 
`public inline Rectangle `[`Intersection`](#structCrow_1_1Rectangle_1a9ce003f6edfbc986e3bb896bc19ecbe2)`(Rectangle r)` | 
`public inline override string `[`ToString`](#structCrow_1_1Rectangle_1ad3cd2c09f57f6ec6ade76d80baee2106)`()` | 
`public inline override int `[`GetHashCode`](#structCrow_1_1Rectangle_1a5780ca626dc6e0a4f92d5860a6795ceb)`()` | 
`public inline override bool `[`Equals`](#structCrow_1_1Rectangle_1a326a4e93efebb99e1cbe95bc94debb52)`(object obj)` | 

## Members

#### `public int `[`X`](#structCrow_1_1Rectangle_1aeb2a1b40facf101594a4ff3b9dd8dd33) {#structCrow_1_1Rectangle_1aeb2a1b40facf101594a4ff3b9dd8dd33}

#### `public int `[`Y`](#structCrow_1_1Rectangle_1adbc3608ff51e912a6976e04629654831) {#structCrow_1_1Rectangle_1adbc3608ff51e912a6976e04629654831}

#### `public int `[`Width`](#structCrow_1_1Rectangle_1a1165b698ab3ec576c7a978af89ce0f03) {#structCrow_1_1Rectangle_1a1165b698ab3ec576c7a978af89ce0f03}

#### `public int `[`Height`](#structCrow_1_1Rectangle_1a2b4de500596c26b1134eaadbe9dbb1d6) {#structCrow_1_1Rectangle_1a2b4de500596c26b1134eaadbe9dbb1d6}

#### `public inline  `[`Rectangle`](#structCrow_1_1Rectangle_1a0d5ace50c1ce91ddf2d324f4c031e42c)`(Point p,Size s)` {#structCrow_1_1Rectangle_1a0d5ace50c1ce91ddf2d324f4c031e42c}

#### `public inline  `[`Rectangle`](#structCrow_1_1Rectangle_1a5888c15a0dd9d97bf201cd737537cbf1)`(Size s)` {#structCrow_1_1Rectangle_1a5888c15a0dd9d97bf201cd737537cbf1}

#### `public inline  `[`Rectangle`](#structCrow_1_1Rectangle_1ad371b260d24fd45f363568b4641258c2)`(int x,int y,int width,int height)` {#structCrow_1_1Rectangle_1ad371b260d24fd45f363568b4641258c2}

#### `public inline void `[`Inflate`](#structCrow_1_1Rectangle_1ad1044b76dda68ce0fe373436a982934b)`(int xDelta,int yDelta)` {#structCrow_1_1Rectangle_1ad1044b76dda68ce0fe373436a982934b}

#### `public inline void `[`Inflate`](#structCrow_1_1Rectangle_1a842087bd618ede61acc708e277880d3b)`(int delta)` {#structCrow_1_1Rectangle_1a842087bd618ede61acc708e277880d3b}

#### `public inline bool `[`ContainsOrIsEqual`](#structCrow_1_1Rectangle_1a9ec1d9a8fbf9efcaedbf3ef40a01131c)`(Point p)` {#structCrow_1_1Rectangle_1a9ec1d9a8fbf9efcaedbf3ef40a01131c}

#### `public inline bool `[`ContainsOrIsEqual`](#structCrow_1_1Rectangle_1af070d8614c5aa98520b67c096d77b7fe)`(Rectangle r)` {#structCrow_1_1Rectangle_1af070d8614c5aa98520b67c096d77b7fe}

#### `public inline bool `[`Intersect`](#structCrow_1_1Rectangle_1a1fbab82b8b90558360954572e75a07cd)`(Rectangle r)` {#structCrow_1_1Rectangle_1a1fbab82b8b90558360954572e75a07cd}

#### `public inline Rectangle `[`Intersection`](#structCrow_1_1Rectangle_1a9ce003f6edfbc986e3bb896bc19ecbe2)`(Rectangle r)` {#structCrow_1_1Rectangle_1a9ce003f6edfbc986e3bb896bc19ecbe2}

#### `public inline override string `[`ToString`](#structCrow_1_1Rectangle_1ad3cd2c09f57f6ec6ade76d80baee2106)`()` {#structCrow_1_1Rectangle_1ad3cd2c09f57f6ec6ade76d80baee2106}

#### `public inline override int `[`GetHashCode`](#structCrow_1_1Rectangle_1a5780ca626dc6e0a4f92d5860a6795ceb)`()` {#structCrow_1_1Rectangle_1a5780ca626dc6e0a4f92d5860a6795ceb}

#### `public inline override bool `[`Equals`](#structCrow_1_1Rectangle_1a326a4e93efebb99e1cbe95bc94debb52)`(object obj)` {#structCrow_1_1Rectangle_1a326a4e93efebb99e1cbe95bc94debb52}

# struct `Crow::Size` {#structCrow_1_1Size}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`_width`](#structCrow_1_1Size_1ac66a8a4d62ada8047233808da133705f) | 
`public int `[`_height`](#structCrow_1_1Size_1a9e69ed9c8a0b47cc2a15e6037ed92204) | 
`public inline  `[`Size`](#structCrow_1_1Size_1a14a9c33819f2177edaa2a8c67d9d5056)`(int width,int height)` | 
`public inline  `[`Size`](#structCrow_1_1Size_1ac2b7bf2a28eb2d7ca22b9b772caefea3)`(int size)` | 
`public inline override int `[`GetHashCode`](#structCrow_1_1Size_1aafc2225e474295f7d54a662b586f608a)`()` | 
`public inline override bool `[`Equals`](#structCrow_1_1Size_1a905636f859b210aa24cd8233ed04fac8)`(object obj)` | 
`public inline override string `[`ToString`](#structCrow_1_1Size_1a733e0fa56ad4adee8a4a0f8c27885594)`()` | 

## Members

#### `public int `[`_width`](#structCrow_1_1Size_1ac66a8a4d62ada8047233808da133705f) {#structCrow_1_1Size_1ac66a8a4d62ada8047233808da133705f}

#### `public int `[`_height`](#structCrow_1_1Size_1a9e69ed9c8a0b47cc2a15e6037ed92204) {#structCrow_1_1Size_1a9e69ed9c8a0b47cc2a15e6037ed92204}

#### `public inline  `[`Size`](#structCrow_1_1Size_1a14a9c33819f2177edaa2a8c67d9d5056)`(int width,int height)` {#structCrow_1_1Size_1a14a9c33819f2177edaa2a8c67d9d5056}

#### `public inline  `[`Size`](#structCrow_1_1Size_1ac2b7bf2a28eb2d7ca22b9b772caefea3)`(int size)` {#structCrow_1_1Size_1ac2b7bf2a28eb2d7ca22b9b772caefea3}

#### `public inline override int `[`GetHashCode`](#structCrow_1_1Size_1aafc2225e474295f7d54a662b586f608a)`()` {#structCrow_1_1Size_1aafc2225e474295f7d54a662b586f608a}

#### `public inline override bool `[`Equals`](#structCrow_1_1Size_1a905636f859b210aa24cd8233ed04fac8)`(object obj)` {#structCrow_1_1Size_1a905636f859b210aa24cd8233ed04fac8}

#### `public inline override string `[`ToString`](#structCrow_1_1Size_1a733e0fa56ad4adee8a4a0f8c27885594)`()` {#structCrow_1_1Size_1a733e0fa56ad4adee8a4a0f8c27885594}

# namespace `Crow::IML` {#namespaceCrow_1_1IML}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`Crow::IML::BindingDefinition`](#classCrow_1_1IML_1_1BindingDefinition) | store binding source and target addresses and member names
`class `[`Crow::IML::Context`](#classCrow_1_1IML_1_1Context) | [Context](#classCrow_1_1IML_1_1Context) while parsing [IML](#namespaceCrow_1_1IML), this will store what's needed only while parsing and not during instancing
`class `[`Crow::IML::DataSourceBinding`](#classCrow_1_1IML_1_1DataSourceBinding) | 
`class `[`Crow::IML::EventBinding`](#classCrow_1_1IML_1_1EventBinding) | 
`class `[`Crow::IML::NamedNodeAddress`](#classCrow_1_1IML_1_1NamedNodeAddress) | 
`class `[`Crow::IML::NodeAddress`](#classCrow_1_1IML_1_1NodeAddress) | [Node](#structCrow_1_1IML_1_1Node) address is a list of nodes from root to leaf defining a unique node
`class `[`Crow::IML::NodeStack`](#classCrow_1_1IML_1_1NodeStack) | 
`struct `[`Crow::IML::MemberAddress`](#structCrow_1_1IML_1_1MemberAddress) | Address member of a node
`struct `[`Crow::IML::Node`](#structCrow_1_1IML_1_1Node) | [IML](#namespaceCrow_1_1IML)[Node](#structCrow_1_1IML_1_1Node) are defined with a type and the index in the parent,

# class `Crow::IML::BindingDefinition` {#classCrow_1_1IML_1_1BindingDefinition}

store binding source and target addresses and member names

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` `[`SourceNA`](#classCrow_1_1IML_1_1BindingDefinition_1a7bae4f4b7fe6db636a7cd5c0c9e9fdd5) | 
`public string `[`SourceMember`](#classCrow_1_1IML_1_1BindingDefinition_1af49e697b11413865be65d7b0f5dd6a63) | 
`public `[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` `[`TargetNA`](#classCrow_1_1IML_1_1BindingDefinition_1ab355d1e1bd7feb9642537515f7e8cab0) | 
`public string `[`TargetMember`](#classCrow_1_1IML_1_1BindingDefinition_1a133185ff6fbdfbcaaedeb1aac1b37cf5) | 
`public string `[`TargetName`](#classCrow_1_1IML_1_1BindingDefinition_1a871afbcab48cb6a7317a1e08b0bd1752) | 
`public bool `[`TwoWay`](#classCrow_1_1IML_1_1BindingDefinition_1a5b8ca6f60b63d0e0965c6f08a9373a07) | 
`public inline  `[`BindingDefinition`](#classCrow_1_1IML_1_1BindingDefinition_1a2b49a6d2f95e727789b91bcb81f25344)`(`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` _sourceNA,string _sourceMember)` | 
`public inline  `[`BindingDefinition`](#classCrow_1_1IML_1_1BindingDefinition_1a36666bb9a89b002456e1225eb790e30d)`(`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` _sourceNA,string _sourceMember,`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` _targetNA,string _targetMember,string _targetName,bool _twoWay)` | 
`public inline void `[`ResolveTargetName`](#classCrow_1_1IML_1_1BindingDefinition_1a987b95352712121569a2536a52fdf35c)`(`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` newTargetNA)` | replace the target node address with corresponding named node address, and clear the target name once resolved
`public inline override string `[`ToString`](#classCrow_1_1IML_1_1BindingDefinition_1a81644acd1bbf5e16256ab645f85b46f1)`()` | 

## Members

#### `public `[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` `[`SourceNA`](#classCrow_1_1IML_1_1BindingDefinition_1a7bae4f4b7fe6db636a7cd5c0c9e9fdd5) {#classCrow_1_1IML_1_1BindingDefinition_1a7bae4f4b7fe6db636a7cd5c0c9e9fdd5}

#### `public string `[`SourceMember`](#classCrow_1_1IML_1_1BindingDefinition_1af49e697b11413865be65d7b0f5dd6a63) {#classCrow_1_1IML_1_1BindingDefinition_1af49e697b11413865be65d7b0f5dd6a63}

#### `public `[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` `[`TargetNA`](#classCrow_1_1IML_1_1BindingDefinition_1ab355d1e1bd7feb9642537515f7e8cab0) {#classCrow_1_1IML_1_1BindingDefinition_1ab355d1e1bd7feb9642537515f7e8cab0}

#### `public string `[`TargetMember`](#classCrow_1_1IML_1_1BindingDefinition_1a133185ff6fbdfbcaaedeb1aac1b37cf5) {#classCrow_1_1IML_1_1BindingDefinition_1a133185ff6fbdfbcaaedeb1aac1b37cf5}

#### `public string `[`TargetName`](#classCrow_1_1IML_1_1BindingDefinition_1a871afbcab48cb6a7317a1e08b0bd1752) {#classCrow_1_1IML_1_1BindingDefinition_1a871afbcab48cb6a7317a1e08b0bd1752}

#### `public bool `[`TwoWay`](#classCrow_1_1IML_1_1BindingDefinition_1a5b8ca6f60b63d0e0965c6f08a9373a07) {#classCrow_1_1IML_1_1BindingDefinition_1a5b8ca6f60b63d0e0965c6f08a9373a07}

#### `public inline  `[`BindingDefinition`](#classCrow_1_1IML_1_1BindingDefinition_1a2b49a6d2f95e727789b91bcb81f25344)`(`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` _sourceNA,string _sourceMember)` {#classCrow_1_1IML_1_1BindingDefinition_1a2b49a6d2f95e727789b91bcb81f25344}

#### `public inline  `[`BindingDefinition`](#classCrow_1_1IML_1_1BindingDefinition_1a36666bb9a89b002456e1225eb790e30d)`(`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` _sourceNA,string _sourceMember,`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` _targetNA,string _targetMember,string _targetName,bool _twoWay)` {#classCrow_1_1IML_1_1BindingDefinition_1a36666bb9a89b002456e1225eb790e30d}

#### `public inline void `[`ResolveTargetName`](#classCrow_1_1IML_1_1BindingDefinition_1a987b95352712121569a2536a52fdf35c)`(`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` newTargetNA)` {#classCrow_1_1IML_1_1BindingDefinition_1a987b95352712121569a2536a52fdf35c}

replace the target node address with corresponding named node address, and clear the target name once resolved

#### Parameters
* `newTargetNA` Named [Node](#structCrow_1_1IML_1_1Node)

#### `public inline override string `[`ToString`](#classCrow_1_1IML_1_1BindingDefinition_1a81644acd1bbf5e16256ab645f85b46f1)`()` {#classCrow_1_1IML_1_1BindingDefinition_1a81644acd1bbf5e16256ab645f85b46f1}

# class `Crow::IML::Context` {#classCrow_1_1IML_1_1Context}

[Context](#classCrow_1_1IML_1_1Context) while parsing [IML](#namespaceCrow_1_1IML), this will store what's needed only while parsing and not during instancing

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public XmlTextReader `[`reader`](#classCrow_1_1IML_1_1Context_1a53a0d480bad64835ed64fb856803af7e) | 
`public Type `[`RootType`](#classCrow_1_1IML_1_1Context_1a0a6349257df0bb996ddbb782b94c53dd) | 
`public DynamicMethod `[`dm`](#classCrow_1_1IML_1_1Context_1ad08757225e9d2a15ae5896f5693bf788) | 
`public ILGenerator `[`il`](#classCrow_1_1IML_1_1Context_1ad2470eafbe4e9c54bce58edaa506f303) | 
`public NodeStack `[`nodesStack`](#classCrow_1_1IML_1_1Context_1a71e3e9e0f7423c5c6164dc885882fbb2) | 
`public Dictionary< string, List< `[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` > > `[`Names`](#classCrow_1_1IML_1_1Context_1a772635d6908fac316cd70402e2e8d3bb) | store addresses of named node for name resolution at end of parsing
`public Dictionary< `[`NodeAddress](#classCrow_1_1IML_1_1NodeAddress), Dictionary< string, List< [MemberAddress`](#structCrow_1_1IML_1_1MemberAddress)` > > > `[`Bindings`](#classCrow_1_1IML_1_1Context_1a1962d2fa7f3383e19f4ace6a9ab0efc8) | Store non datasource binding (in tree and template) by origine and orig member
`public List< `[`BindingDefinition`](#classCrow_1_1IML_1_1BindingDefinition)` > `[`UnresolvedTargets`](#classCrow_1_1IML_1_1Context_1acde55f5b9b72603a4e288dccd6049c3a) | Store binding with name in target, will be resolved at end of parsing
`public inline  `[`Context`](#classCrow_1_1IML_1_1Context_1ac8d365b3642bb89fc0dc2732fde4e333)`(Type rootType)` | 
`public inline void `[`StorePropertyBinding`](#classCrow_1_1IML_1_1Context_1af998925b2c0c402aa7f29c34c5c4b93d)`(`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` origNA,string origMember,`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` destNA,string destMember)` | 
`public inline void `[`StorePropertyBinding`](#classCrow_1_1IML_1_1Context_1a9792df574301cffbd2d87e55b0627194)`(`[`BindingDefinition`](#classCrow_1_1IML_1_1BindingDefinition)` bindDef)` | 
`public inline void `[`StoreCurrentName`](#classCrow_1_1IML_1_1Context_1a6574767a37f00135dce1fd85b23397c3)`(string name)` | 
`public inline void `[`ResolveNamedTargets`](#classCrow_1_1IML_1_1Context_1a11b83bee7c1a62cc173cb9ff94f34517)`()` | 
`public inline void `[`ResolveName`](#classCrow_1_1IML_1_1Context_1a702f370b4b46707afa9ae31c0105bb60)`(`[`BindingDefinition`](#classCrow_1_1IML_1_1BindingDefinition)` bd)` | 
`public inline void `[`emitCachedDelegateHandlerAddition`](#classCrow_1_1IML_1_1Context_1a15591b7a83f6e01627600ee4e5201c9f)`(int index,EventInfo evt,`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` address)` | Emits cached delegate handler addition in the context of instantiator (ctx)
`public inline void `[`emitHandlerMethodAddition`](#classCrow_1_1IML_1_1Context_1a4131c4f8a2562daa8ec1111b7d1e8853)`(EventBinding bd)` | Emits the handler method addition, done at end of parsing, Loc_0 is root node instance

## Members

#### `public XmlTextReader `[`reader`](#classCrow_1_1IML_1_1Context_1a53a0d480bad64835ed64fb856803af7e) {#classCrow_1_1IML_1_1Context_1a53a0d480bad64835ed64fb856803af7e}

#### `public Type `[`RootType`](#classCrow_1_1IML_1_1Context_1a0a6349257df0bb996ddbb782b94c53dd) {#classCrow_1_1IML_1_1Context_1a0a6349257df0bb996ddbb782b94c53dd}

#### `public DynamicMethod `[`dm`](#classCrow_1_1IML_1_1Context_1ad08757225e9d2a15ae5896f5693bf788) {#classCrow_1_1IML_1_1Context_1ad08757225e9d2a15ae5896f5693bf788}

#### `public ILGenerator `[`il`](#classCrow_1_1IML_1_1Context_1ad2470eafbe4e9c54bce58edaa506f303) {#classCrow_1_1IML_1_1Context_1ad2470eafbe4e9c54bce58edaa506f303}

#### `public NodeStack `[`nodesStack`](#classCrow_1_1IML_1_1Context_1a71e3e9e0f7423c5c6164dc885882fbb2) {#classCrow_1_1IML_1_1Context_1a71e3e9e0f7423c5c6164dc885882fbb2}

#### `public Dictionary< string, List< `[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` > > `[`Names`](#classCrow_1_1IML_1_1Context_1a772635d6908fac316cd70402e2e8d3bb) {#classCrow_1_1IML_1_1Context_1a772635d6908fac316cd70402e2e8d3bb}

store addresses of named node for name resolution at end of parsing

#### `public Dictionary< `[`NodeAddress](#classCrow_1_1IML_1_1NodeAddress), Dictionary< string, List< [MemberAddress`](#structCrow_1_1IML_1_1MemberAddress)` > > > `[`Bindings`](#classCrow_1_1IML_1_1Context_1a1962d2fa7f3383e19f4ace6a9ab0efc8) {#classCrow_1_1IML_1_1Context_1a1962d2fa7f3383e19f4ace6a9ab0efc8}

Store non datasource binding (in tree and template) by origine and orig member

#### `public List< `[`BindingDefinition`](#classCrow_1_1IML_1_1BindingDefinition)` > `[`UnresolvedTargets`](#classCrow_1_1IML_1_1Context_1acde55f5b9b72603a4e288dccd6049c3a) {#classCrow_1_1IML_1_1Context_1acde55f5b9b72603a4e288dccd6049c3a}

Store binding with name in target, will be resolved at end of parsing

#### `public inline  `[`Context`](#classCrow_1_1IML_1_1Context_1ac8d365b3642bb89fc0dc2732fde4e333)`(Type rootType)` {#classCrow_1_1IML_1_1Context_1ac8d365b3642bb89fc0dc2732fde4e333}

#### `public inline void `[`StorePropertyBinding`](#classCrow_1_1IML_1_1Context_1af998925b2c0c402aa7f29c34c5c4b93d)`(`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` origNA,string origMember,`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` destNA,string destMember)` {#classCrow_1_1IML_1_1Context_1af998925b2c0c402aa7f29c34c5c4b93d}

#### `public inline void `[`StorePropertyBinding`](#classCrow_1_1IML_1_1Context_1a9792df574301cffbd2d87e55b0627194)`(`[`BindingDefinition`](#classCrow_1_1IML_1_1BindingDefinition)` bindDef)` {#classCrow_1_1IML_1_1Context_1a9792df574301cffbd2d87e55b0627194}

#### `public inline void `[`StoreCurrentName`](#classCrow_1_1IML_1_1Context_1a6574767a37f00135dce1fd85b23397c3)`(string name)` {#classCrow_1_1IML_1_1Context_1a6574767a37f00135dce1fd85b23397c3}

#### `public inline void `[`ResolveNamedTargets`](#classCrow_1_1IML_1_1Context_1a11b83bee7c1a62cc173cb9ff94f34517)`()` {#classCrow_1_1IML_1_1Context_1a11b83bee7c1a62cc173cb9ff94f34517}

#### `public inline void `[`ResolveName`](#classCrow_1_1IML_1_1Context_1a702f370b4b46707afa9ae31c0105bb60)`(`[`BindingDefinition`](#classCrow_1_1IML_1_1BindingDefinition)` bd)` {#classCrow_1_1IML_1_1Context_1a702f370b4b46707afa9ae31c0105bb60}

#### `public inline void `[`emitCachedDelegateHandlerAddition`](#classCrow_1_1IML_1_1Context_1a15591b7a83f6e01627600ee4e5201c9f)`(int index,EventInfo evt,`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` address)` {#classCrow_1_1IML_1_1Context_1a15591b7a83f6e01627600ee4e5201c9f}

Emits cached delegate handler addition in the context of instantiator (ctx)

#### `public inline void `[`emitHandlerMethodAddition`](#classCrow_1_1IML_1_1Context_1a4131c4f8a2562daa8ec1111b7d1e8853)`(EventBinding bd)` {#classCrow_1_1IML_1_1Context_1a4131c4f8a2562daa8ec1111b7d1e8853}

Emits the handler method addition, done at end of parsing, Loc_0 is root node instance

#### Parameters
* `bd` Bd.

* `evt` passed as arg to prevent refetching it for the 3rd time

# class `Crow::IML::DataSourceBinding` {#classCrow_1_1IML_1_1DataSourceBinding}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public bool `[`TwoWay`](#classCrow_1_1IML_1_1DataSourceBinding_1acb55e0102108a513b1143888a9e1d35e) | 
`public `[`MemberAddress`](#structCrow_1_1IML_1_1MemberAddress)` `[`Source`](#classCrow_1_1IML_1_1DataSourceBinding_1a4a3f33126de868806569ab079f4aa7fd) | 
`public string `[`DataSourceMember`](#classCrow_1_1IML_1_1DataSourceBinding_1a36662a850cd3459aab534f761c7f4918) | 

## Members

#### `public bool `[`TwoWay`](#classCrow_1_1IML_1_1DataSourceBinding_1acb55e0102108a513b1143888a9e1d35e) {#classCrow_1_1IML_1_1DataSourceBinding_1acb55e0102108a513b1143888a9e1d35e}

#### `public `[`MemberAddress`](#structCrow_1_1IML_1_1MemberAddress)` `[`Source`](#classCrow_1_1IML_1_1DataSourceBinding_1a4a3f33126de868806569ab079f4aa7fd) {#classCrow_1_1IML_1_1DataSourceBinding_1a4a3f33126de868806569ab079f4aa7fd}

#### `public string `[`DataSourceMember`](#classCrow_1_1IML_1_1DataSourceBinding_1a36662a850cd3459aab534f761c7f4918) {#classCrow_1_1IML_1_1DataSourceBinding_1a36662a850cd3459aab534f761c7f4918}

# class `Crow::IML::EventBinding` {#classCrow_1_1IML_1_1EventBinding}

```
class Crow::IML::EventBinding
  : public Crow.IML.BindingDefinition
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public EventInfo `[`SourceEvent`](#classCrow_1_1IML_1_1EventBinding_1af991ab1eb3c183c3aef6fd62e10e3622) | 
`public inline  `[`EventBinding`](#classCrow_1_1IML_1_1EventBinding_1a8bbe1e21880b2c440350aeb5bbd73d76)`(`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` _sourceNA,EventInfo _sourceEvt,`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` _targetNA,string _targetMember,string _targetName)` | 

## Members

#### `public EventInfo `[`SourceEvent`](#classCrow_1_1IML_1_1EventBinding_1af991ab1eb3c183c3aef6fd62e10e3622) {#classCrow_1_1IML_1_1EventBinding_1af991ab1eb3c183c3aef6fd62e10e3622}

#### `public inline  `[`EventBinding`](#classCrow_1_1IML_1_1EventBinding_1a8bbe1e21880b2c440350aeb5bbd73d76)`(`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` _sourceNA,EventInfo _sourceEvt,`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` _targetNA,string _targetMember,string _targetName)` {#classCrow_1_1IML_1_1EventBinding_1a8bbe1e21880b2c440350aeb5bbd73d76}

# class `Crow::IML::NamedNodeAddress` {#classCrow_1_1IML_1_1NamedNodeAddress}

```
class Crow::IML::NamedNodeAddress
  : public Crow.IML.NodeAddress
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public string `[`Name`](#classCrow_1_1IML_1_1NamedNodeAddress_1abcff42c04df080cd0764992d8aa7fdef) | 
`public inline  `[`NamedNodeAddress`](#classCrow_1_1IML_1_1NamedNodeAddress_1ade4555fd49bf0be68043af98a2fb14be)`(string name,`[`Node`](#structCrow_1_1IML_1_1Node)` [] nodes)` | 

## Members

#### `public string `[`Name`](#classCrow_1_1IML_1_1NamedNodeAddress_1abcff42c04df080cd0764992d8aa7fdef) {#classCrow_1_1IML_1_1NamedNodeAddress_1abcff42c04df080cd0764992d8aa7fdef}

#### `public inline  `[`NamedNodeAddress`](#classCrow_1_1IML_1_1NamedNodeAddress_1ade4555fd49bf0be68043af98a2fb14be)`(string name,`[`Node`](#structCrow_1_1IML_1_1Node)` [] nodes)` {#classCrow_1_1IML_1_1NamedNodeAddress_1ade4555fd49bf0be68043af98a2fb14be}

# class `Crow::IML::NodeAddress` {#classCrow_1_1IML_1_1NodeAddress}

```
class Crow::IML::NodeAddress
  : public List< Node >
```  

[Node](#structCrow_1_1IML_1_1Node) address is a list of nodes from root to leaf defining a unique node

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress_1a65596f2096a21a25b66e5bcd03a83eb0)`(`[`Node`](#structCrow_1_1IML_1_1Node)` [] nodes)` | 
`public inline `[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` `[`ResolveExpression`](#classCrow_1_1IML_1_1NodeAddress_1aed65a0c58d8fef17185611ae7c48aab6)`(ref string expression)` | Gets the node adress from binding expression starting from this node and return in expression remaining part
`public inline `[`BindingDefinition`](#classCrow_1_1IML_1_1BindingDefinition)` `[`GetBindingDef`](#classCrow_1_1IML_1_1NodeAddress_1a28bb8970768c62bed82a93185050af85)`(string sourceMember,string expression)` | get [BindingDefinition](#classCrow_1_1IML_1_1BindingDefinition) from binding expression
`public inline override bool `[`Equals`](#classCrow_1_1IML_1_1NodeAddress_1a24f28ec2a269113340cc3f0a4f6131d9)`(object obj)` | 
`public inline override int `[`GetHashCode`](#classCrow_1_1IML_1_1NodeAddress_1a040457db236bb5065de266d247048249)`()` | 
`public inline override string `[`ToString`](#classCrow_1_1IML_1_1NodeAddress_1a9fd4123a2fc223ec9fd30ee6c3cf83dc)`()` | 

## Members

#### `public inline  `[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress_1a65596f2096a21a25b66e5bcd03a83eb0)`(`[`Node`](#structCrow_1_1IML_1_1Node)` [] nodes)` {#classCrow_1_1IML_1_1NodeAddress_1a65596f2096a21a25b66e5bcd03a83eb0}

#### `public inline `[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` `[`ResolveExpression`](#classCrow_1_1IML_1_1NodeAddress_1aed65a0c58d8fef17185611ae7c48aab6)`(ref string expression)` {#classCrow_1_1IML_1_1NodeAddress_1aed65a0c58d8fef17185611ae7c48aab6}

Gets the node adress from binding expression starting from this node and return in expression remaining part

#### `public inline `[`BindingDefinition`](#classCrow_1_1IML_1_1BindingDefinition)` `[`GetBindingDef`](#classCrow_1_1IML_1_1NodeAddress_1a28bb8970768c62bed82a93185050af85)`(string sourceMember,string expression)` {#classCrow_1_1IML_1_1NodeAddress_1a28bb8970768c62bed82a93185050af85}

get [BindingDefinition](#classCrow_1_1IML_1_1BindingDefinition) from binding expression

#### `public inline override bool `[`Equals`](#classCrow_1_1IML_1_1NodeAddress_1a24f28ec2a269113340cc3f0a4f6131d9)`(object obj)` {#classCrow_1_1IML_1_1NodeAddress_1a24f28ec2a269113340cc3f0a4f6131d9}

#### `public inline override int `[`GetHashCode`](#classCrow_1_1IML_1_1NodeAddress_1a040457db236bb5065de266d247048249)`()` {#classCrow_1_1IML_1_1NodeAddress_1a040457db236bb5065de266d247048249}

#### `public inline override string `[`ToString`](#classCrow_1_1IML_1_1NodeAddress_1a9fd4123a2fc223ec9fd30ee6c3cf83dc)`()` {#classCrow_1_1IML_1_1NodeAddress_1a9fd4123a2fc223ec9fd30ee6c3cf83dc}

# class `Crow::IML::NodeStack` {#classCrow_1_1IML_1_1NodeStack}

```
class Crow::IML::NodeStack
  : public Stack< Node >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`NodeStack`](#classCrow_1_1IML_1_1NodeStack_1a507a43c096fc6ecc23f57eb564503044)`()` | 
`public inline void `[`IncrementCurrentNodeIndex`](#classCrow_1_1IML_1_1NodeStack_1ab0a9e78e681417a060fbd37350f8f2b1)`()` | 
`public inline void `[`DecrementCurrentNodeIndex`](#classCrow_1_1IML_1_1NodeStack_1a04e54f0e62b674adc3c8e5b76167472f)`()` | 
`public inline void `[`ResetCurrentNodeIndex`](#classCrow_1_1IML_1_1NodeStack_1a5d491300bcc3058fccbf2eeef4139267)`()` | 

## Members

#### `public inline  `[`NodeStack`](#classCrow_1_1IML_1_1NodeStack_1a507a43c096fc6ecc23f57eb564503044)`()` {#classCrow_1_1IML_1_1NodeStack_1a507a43c096fc6ecc23f57eb564503044}

#### `public inline void `[`IncrementCurrentNodeIndex`](#classCrow_1_1IML_1_1NodeStack_1ab0a9e78e681417a060fbd37350f8f2b1)`()` {#classCrow_1_1IML_1_1NodeStack_1ab0a9e78e681417a060fbd37350f8f2b1}

#### `public inline void `[`DecrementCurrentNodeIndex`](#classCrow_1_1IML_1_1NodeStack_1a04e54f0e62b674adc3c8e5b76167472f)`()` {#classCrow_1_1IML_1_1NodeStack_1a04e54f0e62b674adc3c8e5b76167472f}

#### `public inline void `[`ResetCurrentNodeIndex`](#classCrow_1_1IML_1_1NodeStack_1a5d491300bcc3058fccbf2eeef4139267)`()` {#classCrow_1_1IML_1_1NodeStack_1a5d491300bcc3058fccbf2eeef4139267}

# struct `Crow::IML::MemberAddress` {#structCrow_1_1IML_1_1MemberAddress}

Address member of a node

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public string `[`memberName`](#structCrow_1_1IML_1_1MemberAddress_1a2a9b5058a6866502133a1fcde45dab99) | 
`public MemberInfo `[`member`](#structCrow_1_1IML_1_1MemberAddress_1a23aae3966eca24e61d1f7b4e6bbe67e7) | 
`public `[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` `[`Address`](#structCrow_1_1IML_1_1MemberAddress_1a558d5475fbda883caff41f5166884275) | 
`public inline  `[`MemberAddress`](#structCrow_1_1IML_1_1MemberAddress_1aca031136274a54d493206fcff390ba35)`(`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` _address,string _member,bool findMember)` | 
`public inline  `[`MemberAddress`](#structCrow_1_1IML_1_1MemberAddress_1adb5f4b54d70ea0529b00bde504531303)`(`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` _address,MemberInfo _member)` | 
`public inline override bool `[`Equals`](#structCrow_1_1IML_1_1MemberAddress_1aa9829cace337e63a1888149b159c7907)`(object obj)` | 
`public inline override int `[`GetHashCode`](#structCrow_1_1IML_1_1MemberAddress_1ab52c61e0673f7c0fcee7dc6ba4c1d163)`()` | 
`public inline bool `[`tryFindMember`](#structCrow_1_1IML_1_1MemberAddress_1a7b555c5fe2d9d2845434bb3e031c5d25)`()` | 

## Members

#### `public string `[`memberName`](#structCrow_1_1IML_1_1MemberAddress_1a2a9b5058a6866502133a1fcde45dab99) {#structCrow_1_1IML_1_1MemberAddress_1a2a9b5058a6866502133a1fcde45dab99}

#### `public MemberInfo `[`member`](#structCrow_1_1IML_1_1MemberAddress_1a23aae3966eca24e61d1f7b4e6bbe67e7) {#structCrow_1_1IML_1_1MemberAddress_1a23aae3966eca24e61d1f7b4e6bbe67e7}

#### `public `[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` `[`Address`](#structCrow_1_1IML_1_1MemberAddress_1a558d5475fbda883caff41f5166884275) {#structCrow_1_1IML_1_1MemberAddress_1a558d5475fbda883caff41f5166884275}

#### `public inline  `[`MemberAddress`](#structCrow_1_1IML_1_1MemberAddress_1aca031136274a54d493206fcff390ba35)`(`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` _address,string _member,bool findMember)` {#structCrow_1_1IML_1_1MemberAddress_1aca031136274a54d493206fcff390ba35}

#### `public inline  `[`MemberAddress`](#structCrow_1_1IML_1_1MemberAddress_1adb5f4b54d70ea0529b00bde504531303)`(`[`NodeAddress`](#classCrow_1_1IML_1_1NodeAddress)` _address,MemberInfo _member)` {#structCrow_1_1IML_1_1MemberAddress_1adb5f4b54d70ea0529b00bde504531303}

#### `public inline override bool `[`Equals`](#structCrow_1_1IML_1_1MemberAddress_1aa9829cace337e63a1888149b159c7907)`(object obj)` {#structCrow_1_1IML_1_1MemberAddress_1aa9829cace337e63a1888149b159c7907}

#### `public inline override int `[`GetHashCode`](#structCrow_1_1IML_1_1MemberAddress_1ab52c61e0673f7c0fcee7dc6ba4c1d163)`()` {#structCrow_1_1IML_1_1MemberAddress_1ab52c61e0673f7c0fcee7dc6ba4c1d163}

#### `public inline bool `[`tryFindMember`](#structCrow_1_1IML_1_1MemberAddress_1a7b555c5fe2d9d2845434bb3e031c5d25)`()` {#structCrow_1_1IML_1_1MemberAddress_1a7b555c5fe2d9d2845434bb3e031c5d25}

# struct `Crow::IML::Node` {#structCrow_1_1IML_1_1Node}

[IML](#namespaceCrow_1_1IML)[Node](#structCrow_1_1IML_1_1Node) are defined with a type and the index in the parent,

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Type `[`CrowType`](#structCrow_1_1IML_1_1Node_1a15f9b005f951775aa2d30d6995c84b46) | Current node type
`public int `[`Index`](#structCrow_1_1IML_1_1Node_1a06fd0965fd27eefa41f4f17a08f0b35e) | Index in parent, -1 for template
`public inline  `[`Node`](#structCrow_1_1IML_1_1Node_1a23fae4f983e44139fe72d54c89a3f9c0)`(Type crowType,int _index)` | 
`public inline MethodInfo `[`GetAddMethod`](#structCrow_1_1IML_1_1Node_1a847580df493e3eb6aa768aea3f9242ed)`(int childIdx)` | retrieve the child addition method depending on the type of this node
`public inline override bool `[`Equals`](#structCrow_1_1IML_1_1Node_1a6eb5fd6b52058333d3be13042c89521c)`(object obj)` | 
`public inline override int `[`GetHashCode`](#structCrow_1_1IML_1_1Node_1a7c147f4d90819965a80295fe597fd24c)`()` | 
`public inline override string `[`ToString`](#structCrow_1_1IML_1_1Node_1a8f602db1200ffe1f4b0665753438e701)`()` | 

## Members

#### `public Type `[`CrowType`](#structCrow_1_1IML_1_1Node_1a15f9b005f951775aa2d30d6995c84b46) {#structCrow_1_1IML_1_1Node_1a15f9b005f951775aa2d30d6995c84b46}

Current node type

#### `public int `[`Index`](#structCrow_1_1IML_1_1Node_1a06fd0965fd27eefa41f4f17a08f0b35e) {#structCrow_1_1IML_1_1Node_1a06fd0965fd27eefa41f4f17a08f0b35e}

Index in parent, -1 for template

#### `public inline  `[`Node`](#structCrow_1_1IML_1_1Node_1a23fae4f983e44139fe72d54c89a3f9c0)`(Type crowType,int _index)` {#structCrow_1_1IML_1_1Node_1a23fae4f983e44139fe72d54c89a3f9c0}

#### `public inline MethodInfo `[`GetAddMethod`](#structCrow_1_1IML_1_1Node_1a847580df493e3eb6aa768aea3f9242ed)`(int childIdx)` {#structCrow_1_1IML_1_1Node_1a847580df493e3eb6aa768aea3f9242ed}

retrieve the child addition method depending on the type of this node

#### Returns
The child addition method

#### Parameters
* `childIdx` child index or, template root node has index == -1

#### `public inline override bool `[`Equals`](#structCrow_1_1IML_1_1Node_1a6eb5fd6b52058333d3be13042c89521c)`(object obj)` {#structCrow_1_1IML_1_1Node_1a6eb5fd6b52058333d3be13042c89521c}

#### `public inline override int `[`GetHashCode`](#structCrow_1_1IML_1_1Node_1a7c147f4d90819965a80295fe597fd24c)`()` {#structCrow_1_1IML_1_1Node_1a7c147f4d90819965a80295fe597fd24c}

#### `public inline override string `[`ToString`](#structCrow_1_1IML_1_1Node_1a8f602db1200ffe1f4b0665753438e701)`()` {#structCrow_1_1IML_1_1Node_1a8f602db1200ffe1f4b0665753438e701}

# namespace `Crow::IML2` {#namespaceCrow_1_1IML2}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`Crow::IML2::Reader`](#classCrow_1_1IML2_1_1Reader) | 

# class `Crow::IML2::Reader` {#classCrow_1_1IML2_1_1Reader}

```
class Crow::IML2::Reader
  : public XmlTextReader
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public Type `[`RootType`](#classCrow_1_1IML2_1_1Reader_1a2d50bc917844fcea64017204a6f80e1f) | 
`public Context `[`context`](#classCrow_1_1IML2_1_1Reader_1a16a86592129c79aacd947cce5c79cd73) | 
`public inline InstanciatorInvoker `[`GetLoader`](#classCrow_1_1IML2_1_1Reader_1add7850342dde869f9c3af8fe6e842701)`()` | Finalize instatiator MSIL and return LoaderInvoker delegate
`public inline  `[`Reader`](#classCrow_1_1IML2_1_1Reader_1a5605be244a81a5b8db771d7fc298a67e)`(string path)` | 
`public inline  `[`Reader`](#classCrow_1_1IML2_1_1Reader_1a8881e86463c52eeb3aa31d9e03d2044d)`(Stream stream)` | 
`public inline  `[`Reader`](#classCrow_1_1IML2_1_1Reader_1a1a1b9ce9a7ec997e0532bde81e313af2)`(Context ctx,string xmlFragment)` | Used to parse xmlFrament with same code generator linked If ilGen=null, a new Code Generator will be created.

## Members

#### `public Type `[`RootType`](#classCrow_1_1IML2_1_1Reader_1a2d50bc917844fcea64017204a6f80e1f) {#classCrow_1_1IML2_1_1Reader_1a2d50bc917844fcea64017204a6f80e1f}

#### `public Context `[`context`](#classCrow_1_1IML2_1_1Reader_1a16a86592129c79aacd947cce5c79cd73) {#classCrow_1_1IML2_1_1Reader_1a16a86592129c79aacd947cce5c79cd73}

#### `public inline InstanciatorInvoker `[`GetLoader`](#classCrow_1_1IML2_1_1Reader_1add7850342dde869f9c3af8fe6e842701)`()` {#classCrow_1_1IML2_1_1Reader_1add7850342dde869f9c3af8fe6e842701}

Finalize instatiator MSIL and return LoaderInvoker delegate

#### `public inline  `[`Reader`](#classCrow_1_1IML2_1_1Reader_1a5605be244a81a5b8db771d7fc298a67e)`(string path)` {#classCrow_1_1IML2_1_1Reader_1a5605be244a81a5b8db771d7fc298a67e}

#### `public inline  `[`Reader`](#classCrow_1_1IML2_1_1Reader_1a8881e86463c52eeb3aa31d9e03d2044d)`(Stream stream)` {#classCrow_1_1IML2_1_1Reader_1a8881e86463c52eeb3aa31d9e03d2044d}

#### `public inline  `[`Reader`](#classCrow_1_1IML2_1_1Reader_1a1a1b9ce9a7ec997e0532bde81e313af2)`(Context ctx,string xmlFragment)` {#classCrow_1_1IML2_1_1Reader_1a1a1b9ce9a7ec997e0532bde81e313af2}

Used to parse xmlFrament with same code generator linked If ilGen=null, a new Code Generator will be created.

# namespace `go` {#namespacego}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`go::WrappedWidgetGroup`](#classgo_1_1WrappedWidgetGroup) | 

# class `go::WrappedWidgetGroup` {#classgo_1_1WrappedWidgetGroup}

```
class go::WrappedWidgetGroup
  : public Group
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`widgetSpacing`](#classgo_1_1WrappedWidgetGroup_1a472dd864d34b5ae79466beb67c66b05e) | 
`public Orientation `[`Orientation`](#classgo_1_1WrappedWidgetGroup_1a86da29c71393bd0ab74a66eca7dee96c) | 
`public inline  `[`WrappedWidgetGroup`](#classgo_1_1WrappedWidgetGroup_1a181ba3a977746cb175a61e2f339a8ad5)`()` | 
`public inline override void `[`UpdateLayout`](#classgo_1_1WrappedWidgetGroup_1aa7d85893d955316acab695aa943335a7)`()` | 

## Members

#### `public int `[`widgetSpacing`](#classgo_1_1WrappedWidgetGroup_1a472dd864d34b5ae79466beb67c66b05e) {#classgo_1_1WrappedWidgetGroup_1a472dd864d34b5ae79466beb67c66b05e}

#### `public Orientation `[`Orientation`](#classgo_1_1WrappedWidgetGroup_1a86da29c71393bd0ab74a66eca7dee96c) {#classgo_1_1WrappedWidgetGroup_1a86da29c71393bd0ab74a66eca7dee96c}

#### `public inline  `[`WrappedWidgetGroup`](#classgo_1_1WrappedWidgetGroup_1a181ba3a977746cb175a61e2f339a8ad5)`()` {#classgo_1_1WrappedWidgetGroup_1a181ba3a977746cb175a61e2f339a8ad5}

#### `public inline override void `[`UpdateLayout`](#classgo_1_1WrappedWidgetGroup_1aa7d85893d955316acab695aa943335a7)`()` {#classgo_1_1WrappedWidgetGroup_1aa7d85893d955316acab695aa943335a7}

# class `Crow::Gradient::ColorStop` {#classCrow_1_1Gradient_1_1ColorStop}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public double `[`Offset`](#classCrow_1_1Gradient_1_1ColorStop_1aec8afafe9412c8dcc5f89e662a857ee4) | 
`public `[`Color`](#structCrow_1_1Color)` `[`Color`](#classCrow_1_1Gradient_1_1ColorStop_1af83a308da5e4143ffc862c5dd01e14c4) | 
`public inline  `[`ColorStop`](#classCrow_1_1Gradient_1_1ColorStop_1a72443201edf08b6c0286840b029f64ef)`(double offset,`[`Color`](#structCrow_1_1Color)` color)` | 

## Members

#### `public double `[`Offset`](#classCrow_1_1Gradient_1_1ColorStop_1aec8afafe9412c8dcc5f89e662a857ee4) {#classCrow_1_1Gradient_1_1ColorStop_1aec8afafe9412c8dcc5f89e662a857ee4}

#### `public `[`Color`](#structCrow_1_1Color)` `[`Color`](#classCrow_1_1Gradient_1_1ColorStop_1af83a308da5e4143ffc862c5dd01e14c4) {#classCrow_1_1Gradient_1_1ColorStop_1af83a308da5e4143ffc862c5dd01e14c4}

#### `public inline  `[`ColorStop`](#classCrow_1_1Gradient_1_1ColorStop_1a72443201edf08b6c0286840b029f64ef)`(double offset,`[`Color`](#structCrow_1_1Color)` color)` {#classCrow_1_1Gradient_1_1ColorStop_1a72443201edf08b6c0286840b029f64ef}

# class `Crow::XCursorFile::toc` {#classCrow_1_1XCursorFile_1_1toc}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public uint `[`type`](#classCrow_1_1XCursorFile_1_1toc_1aee267ac074271f620c0512a6b515a7bb) | 
`public uint `[`subtype`](#classCrow_1_1XCursorFile_1_1toc_1aa24388a5b6a71b2442016bad6fe206ff) | 
`public uint `[`pos`](#classCrow_1_1XCursorFile_1_1toc_1ab46c01da7c20f8e612735fe16fbc2848) | 
`public inline  `[`toc`](#classCrow_1_1XCursorFile_1_1toc_1ac5a170c48b3ae23fdbb7f3ce78de36ff)`(BinaryReader sr)` | 

## Members

#### `public uint `[`type`](#classCrow_1_1XCursorFile_1_1toc_1aee267ac074271f620c0512a6b515a7bb) {#classCrow_1_1XCursorFile_1_1toc_1aee267ac074271f620c0512a6b515a7bb}

#### `public uint `[`subtype`](#classCrow_1_1XCursorFile_1_1toc_1aa24388a5b6a71b2442016bad6fe206ff) {#classCrow_1_1XCursorFile_1_1toc_1aa24388a5b6a71b2442016bad6fe206ff}

#### `public uint `[`pos`](#classCrow_1_1XCursorFile_1_1toc_1ab46c01da7c20f8e612735fe16fbc2848) {#classCrow_1_1XCursorFile_1_1toc_1ab46c01da7c20f8e612735fe16fbc2848}

#### `public inline  `[`toc`](#classCrow_1_1XCursorFile_1_1toc_1ac5a170c48b3ae23fdbb7f3ce78de36ff)`(BinaryReader sr)` {#classCrow_1_1XCursorFile_1_1toc_1ac5a170c48b3ae23fdbb7f3ce78de36ff}

Generated by [Moxygen](https://sourcey.com/moxygen)