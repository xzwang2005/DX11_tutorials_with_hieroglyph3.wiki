## What you need before compile the code
1. Visual Studio 2013 Community edition (or Pro edition)
2. Install Windows SDK (8.0 and above)
3. DirectX SDK

## How to build and run the code
Clone the source code or download the zip file and unzip to your computer. Open the solution with Visual Studio 2013, make sure you run the Visual Studio as Administrator. Compile~

## How's the solution organized
The solution includes three projects for building Hieroglyph (desktop version) framework:   
1. LuaLib  
2. DirectXTK  
3. Hieroglyph3  
Hieroglyph depends on LuaLib and DirectXTK to build.  
The rest projects are tutorials showing how to use Hieroglyph3, therefore, they depend on Hieroglyph3. It is also required that D3DCompiler.lib for shader reflection and DXGUID.lib.