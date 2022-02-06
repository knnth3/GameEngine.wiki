To use with any project, you must include the Windows header file in the main function as well as use Microsoft's version of main.
```C++
#ifndef WIN32_LEAN_AND_MEAN
#define WIN32_LEAN_AND_MEAN
#endif

#include <Windows.h>

int CALLBACK WinMain(_In_ HINSTANCE hInstance, _In_ HINSTANCE hPrevInstance, _In_ LPSTR lpCmdLine, _In_ int nCmdShow)
{
    int exitCode = 0;
    WindowApp window("My Application");
    if (window.Initialize())
    {
    	exitCode = window.Run();
    }

    return exitCode;
}
```

GraphicsWindow(WindowApp) has a few public functions
- The Initialize() function returns true on success
- The Run() function returns when the window closes.
*(The return value currently depends on the postclose function for Windows)*

In the example above, a GraphicsWindow named "WindowApp" was created. GraphicsWindow is an abstract class, so
it must be inherited. Below is the source code for "WindowApp".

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
```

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