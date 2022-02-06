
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
In addition, the camera can be attatched to any 3D model and will then follow it.
```C++
ECamera Camera = WindowResources::GetGraphics()->GetCamera();
Camera->AttatchToModel(3DModel);
```

### Textures
Unfortunately 3D model textures are currently disabled, but vertex colors still work.

Textures for 2D can be obtained through the BrushManager static class *include<BrushManager.h>*.
Options are avaiable there to give an object colors, and textures. 
The interface works like the MeshLoader in that the BrushManager gives an ID to access it's resources.
```C++
int imageID = BrushManager::CreateNewImage("Assets/textures/MainMenu.png", error);

Engine::Square imageCanvas;
imageCanvas.SetBrush(imageID, BRUSH_TEXTURE_IMAGE);

```
images need to be deleted once done being used.
```C++
BrushManager::DeleteImage(imageID);
```


### Multiple/Custom Shaders currently disabled (working on new api)
Effects for 2D can be created using the Effects_2D virtual class *include <Effects_2D.h>*.
Using the CreateFunction, you may chain effects by setting different m_beginEffect and m_finalEffect.
Effects are added to the BrushManager as well to be applied and are cleared from there as well.

### Wireframe
Wireframe can be enabled as an option through the GraphicsDevice

### Text
Text inherits from std::string and can easily be passed a string to display
The settings are not changed with new string values passed
