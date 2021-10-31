## Dotnet development environment
First ensure you have a working dotnet sdk, it can be installed following [those instructions](https://docs.microsoft.com/en-us/dotnet/core/install/).
**crow** assembly target `netcoreapp3.0`, so ensure the sdk is installed, on debian:
```sh
sudo apt install dotnet-sdk-3.1
```
On linux systems, you may install also the [vscode editor](https://code.visualstudio.com/docs/setup/linux).

## Native libraries
Because **crow** try to be multiplatform, several opensource native libraries are needeed:
- [GLFW3](https://www.glfw.org/) for platform dependant integration.
- [Cairo Graphic Library](https://cairographics.org/) for 2d graphic rendering.
- [rsvg library](https://developer.gnome.org/rsvg/) for svg rendering with cairo.

### Linux systems:

On linux, those libraries are easy to install from all major distributions, on debian based systems (debian, ubuntu, ...), they may be installed with a single command:
```sh
sudo apt install libglfw3-dev libcairo2-dev librsvg2-dev
```
### Windows:
For windows, I've bundle a [win64 zip](https://onedrive.live.com/download?cid=B3181664476E9B48&resid=B3181664476E9B48%21493&authkey=AJCso6KAKMCBfAM) with required dlls, or you may build them yourself using [vcpkg package manager](https://docs.microsoft.com/en-us/cpp/build/vcpkg?view=vs-2019):
```bash
git clone https://github.com/Microsoft/vcpkg.git
cd vcpkg
.\bootstrap-vcpkg.bat

vcpkg install glfw3:x64-window cairo:x64-window librsvg:x64-window
```
You may then put those dll in a directory given with the command (in c#):
```csharp
System.AppContext.GetData("NATIVE_DLL_SEARCH_DIRECTORIES")
```
For other way to resolve native dll, check [microsoft doc](https://docs.microsoft.com/en-us/dotnet/core/dependency-loading/default-probing).