Welcome to the Spawn wiki!

Spawn is a code generator based on Rosyln. It allows you to use classes to build objects that will generate code for you. The initial generator I am creating outputs C# code, although it is designed with support for multiple generator support. You can create your own using the base Spawn library.

This project started to support generating a wrapper for c and c++ libraries like OpenGL and Vulkan. The concept was to consume an xml file supplied by Chronos such as vk.xml or gl.xml, parse them and map them to Spawn classes and then generate the wrapper code.

I will be presenting documentation on this site for the base Spawn and Spawn CSharp generator, and I will be linking to SpawnOfVulkan a vulkan code generator that will parse the latest vk.xml from Chronos and generate a C# wrapper for it.


