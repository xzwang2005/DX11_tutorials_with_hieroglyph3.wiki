## A bare-bone Hieroglyph application  
Class **Application** is a common start point to quickly setup a Hieroglyph 3 project.  At minimum, there are six pure virtual functions need to be overridden in your code.  These functions are called during different stages during the program's life cycle:  
**Initialization:**  
`virtual bool ConfigureEngineComponents(); `  
`virtual void Initialize(); `  
**MessageLoop:**  
`virtual void Update();   `  
`virtual void TakeScreenShot();   `  
**Shutdown:**  
`virtual void Shutdown();  `  
`virtual void ShutdownEngineComponents();   `  
You can see these functions being called in the WinMain function (DX11_tutorials_with_hieroglyph3\Hieroglyph3\Source\Application\main.cpp), which defines the entry point of the program. Update() and TakeScreenShot() are called in Application::MessageLoop() to handel windows messages.  

### Some explanations on those functions   
**bool ConfigureEngineComponents()** is the place to initialize Direct3D. It usually involves the following steps:  
1. Create the ID3D11Device and ID3D11DeviceContext interfaces. In Hieroglyph3, it is done with the RendererDX11 class.   
2. Create an IDXGISwapChain instance. You need to supply a window handle to the function that creates the swap chain. Here, Win32RenderWindow class is used.   
3. Create render target view to swap chain's back buffer  
4. Create the depth/stencil buffer and its view.   
5. Bind the render target view and depth/stencil view to the output merger stage  
6. Set the viewport   

**void Initialize()** is the place to setup the scene for rendering. For example, load 3D models and textures etc. We will see more in the next tutorial.  

**void Shutdown()** and **void ShutdownEngineComponents()** release any resources used in the program.   

**void TakeScreenShot()** and **void Update()** is called in every render cycle. Application class has a timer member variable (m_pTimer) which is very useful. Before render a frame, the timer is updated so that other elements can be updated accordingly. In this tutorial, the timer is used to change the background color of the window. Generally, almost all animated objects in the scene need to be updated based on time elapsed (how many degrees rotated, how far the object moved etc.).   
After the color is calculated, the scene is cleared with the new color and the rendered buffer is presented to the screen.  

A lot of the code in this tutorial is boiler-plate that is necessary to setup a project. In fact, there is another class RenderApplication (subclassing from Application) that handles these initialization/shutdown routine for you. That will be covered in another tutorial.