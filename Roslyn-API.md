Using Roslyn as the base code generator has been an interesting experience. It can be difficult to wrap ones head around the API as it is deep and very verbose.

The nice thing about using this library though, is that the code generation is pushed directly into the project in your solution that you tell it to.

So the concept would be create your solution. Add a console app for code generation. Run console app and code is generated and put in the project and directory you tell it to.

As I expand on the documentation I will be documenting exactly how to do this (hint see the Output Definition class and the ISpawnService).