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
It is possible to build as a UWP project although some modifications may need to be made.
*WindowApp cannot be used if building as UWP*

This means that WindowResources must be included in the self-implementation and needs to handle passed data accordingly 
(releasing it's data before closing graphics down)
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