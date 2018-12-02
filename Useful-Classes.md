### WindowResources
When using the GraphicsWindow, you also gain access to the WindowResources static class.
This contains all of the nessesary interfaces that the window creates.

**Included by default:**
- Input
- Timer
- Graphics (also passed as an argument in the Render() function)

If the user would like to add other "Add-ons" to the WindowResources, there are functions provided to do so. Keep in mind that anything given to WindowResources becomes "Global" and needs to be thread safe to avoid any undefined behavior.
*More info can be found by hovering over the WindowResources object (in VS) or looking up the specified header file.*

### Input
Input is obtained using the WindowResources:
```C++
EInput input = WindowResources::GetInput();
EKeyboard keyboard = input->GetKeyboard();
EMouse mouse = input->GetMouse();
```
To be able to get projected 3D mouse coordinates, you have to pass the camera to the mouse:
``C++
mouse->AttatchCamera(camera);
``

### Console
The console refers to the in-game window where messages can be posted.
```C++
EConsole console = WindowResources::GetConsole();
console->Log("My Message");
```
The console can be opened/closed using the ToggleConsole() function in the GraphicsWindow.

### Model
Engine::Model is a container for the data of a 3D model. Models can be set with a MeshID given by Engine::MeshLoader.
*By default, a cube will be loaded as a place holder*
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
