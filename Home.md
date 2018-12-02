Engine is a Dll based graphics api based on the DirectX 11 interface.
This means that this program can only run on Windows OS.
- It is possible to create a renderer that does not use DirectX 11 although a new RenderBatch must be created (More info Below)

Standard Build
--------------
To include in a project all that is required is Engine.dll and the include folder found in any of the example files.

If you have build problems that relate to:
error C7510: 'Callback': use of dependent template name must be prefixed with 'template'

ensure that conformance mode is set to off:
Configuration Properties > C/C++ > Language > Conformance mode = No

Usage
--------------
To use with any project, you must include the Windows header file in the main function as well as use Microsoft's version of main.
```C++
#ifndef WIN32_LEAN_AND_MEAN
#define WIN32_LEAN_AND_MEAN
#endif

#include <Windows.h>

int CALLBACK WinMain(_In_ HINSTANCE hInstance, _In_ HINSTANCE hPrevInstance, _In_ LPSTR lpCmdLine, _In_ int nCmdShow)
{
    return 0;
}
```

In the main function, a GraphicsWindow is created. Because GraphicsWindow is pure virtual funtion,
it must be inherited.
```C++
#include <Engine\GraphicsWindow.h>

class WindowApp:
	public Graphics::GraphicsWindow
{
public:
	WindowApp(std::string appName);

private:
	virtual void Update()override;
	virtual void Render(const Graphics::EGraphics& graphics)override;
	virtual void Resume()override;
	virtual void Suspend()override;
};

int main(){
	int val = 0;
	WindowApp window("My Application");
	if (window.Initialize())
	{
		val = window.Run();
	}
	return val;
}
```

GraphicsWindow has a few public functions
- The Initialize() function returns true on success
- The Run() function returns when the window closes.
*(The return value currently depends on the postclose function for windows)*

### Required
GrapicsWindow requires a ```std::string``` to be passed through it's initializer to set the window title.
```C++
WindowApp::WindowApp(std::string appName):
	GraphicsWindow(appName)
{
}
```
GrapicsWindow has pure virtual functions that are required to be filled out. These functions are called
by the update thread in GraphicsWindow
```C++
virtual void Update(void);
virtual void Render(const Graphics::EGraphics& graphics);
virtual void Resume(void);
virtual void Suspend(void);
 ```

Additional Useful Classes
--------------
### WindowResources
When using the GraphicsWindow, you also gain access to the WindowResources static class.
This contains all of the nessesary interfaces that the window creates.

**Included by default:**
- Input
- Timer
- Graphics (also passed as an argument in the Render() function)

If the user would like to add other "Add-ons" to the WindowResources, there are functions provided to do so. Keep in mind that anything given to WindowResources becomes "Global" and needs to be thread safe to avoid any undefined behavior.
*More info can be found by hovering over the WindowResources object (in VS) or looking up the specified header file.*

### Model
Engine::Model is a container for the data of a 3D model. Models can be set with a MeshID given by Engine::MeshLoader.
```C++
Engine::Model m_model;
m_model.SetMesh(bodyID);
m_model.SetSecondaryMesh(headID);
```

It contains functions to scale, rotate and translate.
```C++
model::Scale(x, y, z);
model::SetPosition(x, y, z);
model::SetRelativeRotation(x, y, z);
model::SetWorldRotation(x, y, z);
```

If the .SEF contains an animation, you have to call the model's update() function
```C++
m_model.Update(secondsElapsed);
```

Animation States can be set using:
```C++
m_model.SetAnimation(index);
```

### MeshLoader
Mesh loader is used to load SEF (Scene Element File) models. To create sef models, use the included SEF model converter in the Root.

To load a Model:
```C++
int MeshID = MeshLoader::LoadModel(ModelPath);
```


### Skybox
Engine::Skybox is a setup struct that can be used to setup the sky-box image for the world.
```C++
Skybox sb;
sb.path = "Assets/textures/Default/cubemap.dds";
graphics->SetSkybox(sb);
```

To draw the skybox, you need to make a Model that has special properties. This part can be done in the constructor of the Graphics Window.
```C++
m_skybox.Scale(10000, 10000, 10000);
m_skybox.SetDrawStyle(DRAW_STYLE_CUBEMAP | DRAW_STYLE_CULL_FRONT);  
```

During the Update() function, you must set the skybox position using the camera's position
```C++
ECamera camera = WindowResources::GetGraphics()->GetCamera();
m_skybox.SetPosition(camera->GetPosition());
```

During the Render() function, you must draw the skybox.
```C++
graphics->Draw(m_skybox);
```

### Timer
ETimer helps with issuing timed events. It keeps track of the elapsed time since the previous tick.


UWP Build
---------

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

Customizations
==============

Custom GraphicsDevice
---------------------
It is possible to create a custom GraphicsDevice and pass it in at run time if desired.
*Keep in mind it may be better to also create a new suitable window class*.

I will later on make the GraphicsDevice virtual and easily inheritable to then be able to implement a new renderer like opengl

Any new Graphics renderer can be passed to the WindowResources static class and be used throught the app

Custom Input
------------
Any new class impementations derived of InputDevice can be passed to the Input class AttatchKeyboard() function and will 
be used instead of the default implementation

Mouse input cannot yet be replaced but will be in the future.

Usage
=====

### Engine supports both 3D and 2D rendering
- 2D rendering draws according to the painter's algorithm
- 3D rendering draws behind 2D

### Objects that can be drawn: (in Graphics namespace)
*2D*
```C++
Graphics::Text t;
Graphics::Line l;
Graphics::Square s;
```
*3D*
```C++
Graphics::Model m;
```
### Creating 3D models
3D models can be created/loaded through the MeshLoader static class (reads in .bin files created by the Binary Model Converter in root).
These objects pass a MeshID when loaded/Created that can be given to a Model using SetMesh() function.
*By default, a cube will be loaded as a place holder*

### Drawing objects
**Objects can _only_ be drawn in the Render() function!**
#### Ex: (order from back to front = model->text->square->line)
```C++
void WindowApp::Render(const std::shared_ptr<Graphics::GraphicsDevice>& graphics)
{
	graphics->Draw(text);
	graphics->Draw(square);
	graphics->Draw(model);
	graphics->Draw(line);
}
```
Each drawable object has similar set functions to control the color, rotation, scale, position, etc.
In addition, the camera can be attatched to any 3D model and will then follow it. (can be obtained through graphics->GetCamera())

### Textures, currently disabled for 3D (working on new api)
Textures for 2D can be obtained through the BrushManager static class *include<BrushManager.h>*.
Options are avaiable there to give an object colors, and textures. 
The interface works like the MeshLoader in that the BrushManager gives an ID to access it's resources.
The ID is given in a std::string that can be passed to a 2D object to be used.

### Multiple/Custom Shaders currently disabled (working on new api)
Effects for 2D can be created using the Effects_2D virtual class *include <Effects_2D.h>*.
Using the CreateFunction, you may chain effects by setting different m_beginEffect and m_finalEffect.
Effects are added to the BrushManager as well to be applied and are cleared from there as well.

### Wireframe
Wireframe can be enabled as an option through the GraphicsDevice

### Text
Text inherits from std::string and can easily be passed a string to display
The settings are not changed with new string values passed

Anything else
-------------
### Custom Data Structures
#### include <Library.h>
- Library is a template class that stores and handles objects creation and destruction using shared pointers.
#### include <universal_map.h>
- Univeral_map is a unordered_map that stores any object wraped in a shared pointer using universal_struct.