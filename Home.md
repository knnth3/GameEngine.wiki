Engine is a Dll based graphics api based on the DirectX 11 interface.
This means that this program can only run on Windows OS.

Standard Build
--------------
To include in a project all that is required is Engine.dll and the include folder found in any of the example files.

If you have build problems that relate to:
error C7510: 'Callback': use of dependent template name must be prefixed with 'template'

ensure that conformance mode is set to off:
Configuration Properties > C/C++ > Language > Conformance mode = No

Extras
-------------

### UWP Build
The UWP version has not been updated in a while and may follow different rules than described here.
*There is also a known memory leak with the current version and is not advised to build and run.*

### Features that can be added to the user-definded Window Implementation:
- Input
- Graphics(required HWND)
- Timer

*GraphicsDevice should still be able to work if you pass the apps HWND to it. (later on I may add a separate function to allow
a CoreWindow aswell)*

### Custom Data Structures
#### include <Library.h>
- Library is a template class that stores and handles objects creation and destruction using shared pointers.
#### include <universal_map.h>
- Univeral_map is a unordered_map that stores any object wraped in a shared pointer using universal_struct.