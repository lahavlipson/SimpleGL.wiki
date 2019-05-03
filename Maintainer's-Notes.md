Self link: [Maintainer's Notes](https://github.com/Lahav174/SimpleGL/wiki/Maintainer's-Notes) for documentation on SimpleGL implementation details.

See [Design Document](https://github.com/Lahav174/SimpleGL/wiki/Design-Document) for design considerations into implementing SimpleGL.

See [SimpleGL API](https://github.com/Lahav174/SimpleGL/wiki/SimpleGL-API) for documentation for SimpleGL users.

See [SimpleGL Tutorial](https://github.com/Lahav174/SimpleGL/wiki/SimpleGL-Tutorial) for a walk-through on how to write your first program using SimpleGL.

# Overview

In this document we will introduce the specifics about how we implemented the SimpleGL library, including the OOP design and our code style, to help future maintainers of this library keep a consistent development style.

# File Organization and Style

We organize our files as follows:

- `./`: README, LICENSE, Makefile, etc.
- `include/`: contains all the required third party libraries
- `src/`: contains all the `.cpp` and `.hpp` files
- `test/obj_files/`: contains some example .obj files

- `test/shader_files/`: contains examples of GLSL shaders
- `test/src/`: contains all the tests and demos

Please make sure that files are organized accordingly. Feel free to add subdirectories under `test/` if you want to store any other types of files (e.g. textures). If you want to split `src/` into subdirectories, make sure the Makefile is also updated accordingly.

## Makefile

Our Makefile will do most things automatically, with one exception that everytime you add a new test under `test/src/`, you'll need to append it to the list of `TESTS` in the Makefile.

Below is how to use the Makefile:

- Run `make` to generate our library, libSimplegl.a, in the generated `build/` directory.

- Run `make tests` to create the test executables in the `build/` directory. You can also run `make <test_name>` to create one specific test executable.

- Run `make clean` to remove all the created files including the `libSimplegl.a` file and the created build directory and everything therein.

Feel free to update the Makefile to make it more powerful/easier to use.

## Code Style

We try to stick to a consistent code style:

- use camel case for class names, enums, and typedef types
- use underscores for variable names and method names
- use all caps for constants and #include guards
- no more than 80 characters per line

A uniform style will make the code more readable, so we hope you can upheld this principle. 

# Scene Setup Boilerplate

If you have worked with OpenGL before, you will know that you need a multitude of method calls that start with "glfw"or "gl". And depending on the specific math library you use, you will write code using that library to deal with the linear algebra. As explained [here](https://github.com/Lahav174/SimpleGL/wiki/SimpleGL-API#the-scene-class), the `Scene` class handles almost all of this boilerplate related to setting up a window, shaders (along with the `Shader` class), and callbacks, among others. 

When we implemented this part, we mostly referenced the [LearnOpenGL tutorials](https://learnopengl.com/). These tutorials contain some initial object-oriented design like the `Shader` class, and we adapted them into our own `Shader` and `Scene` classes. 

As you know from the [design doc](https://github.com/Lahav174/SimpleGL/wiki/Design-Document#overview), SimpleGL aims to simplify OpenGL but at the same time this also reduces the customizability that OpenGL comes with. Here, the window setup portion is pretty mature, but the shading and callback portion can still be greatly customized. 

## Shading

Right now we preset the shader code to be constant string literals and directly compile and link them at the very beginning. We default the scene to use the hardcoded shaders because programming in GLSL would add another layer of complexity and we want to free the beginner users from thinking about that. We do provide the option for users to pass in their own vertex shader and fragment shader code, but there is no option for more advanced settings like geometry shader. We could augment the current `Scene` class to allow more customizability, but we hope that these changes should not defy the principle that we want to keep this library simple for beginners.

## Callbacks

We preset for error, frame buffer size, key, mouse, and scroll callbacks. One thing to note is that right now the user's mouse is *always* captured (they can't move their cursor outside of the active window), which could very much be undesirable in certain scenarios. We do allow the users to pass in a callback function that will be called at the end of each render loop iteration and to choose whether to enable full key controls, but there is currently no way for them to replace these callbacks with their own. As before, we hope this could be augmented without damaging the simplicity of the library.

# `BaseObj`, `ObjId` and OOP

One important aspect of SimpleGL is that it presents an abstract concept of "Object" - which is essentially a bag of triangles - along with a set of operations that users can perform on them. We put a lot of considerations into designing this abstraction and its interface, as documented [here](https://github.com/Lahav174/SimpleGL/wiki/Design-Document#objects). 

`BaseObj` is the resultant abstraction, and we made it an abstract class with virtual functions. Although there is no official concept of abstract class or interface in C++, by making functions virtual, we are essentially following an object-oriented programming paradigm. Object transformations like rotations, translations, and scaling are very common in OpenGL programming, so we provide these functions so that the user can directly call them without worry about the matrix algebra. In addition, we exploit the instancing of OpenGL in the design of `BaseObj` - OpenGL can render multiple instances of the same geometry but with different transformations. 

Then we created two concrete subclasses `Mesh` and `Composite` that inherit from `BaseObj`. These two classes will deal with the actual OpenGL geometry and hold data of them. 

<p align="center">
<img src="https://github.com/Lahav174/SimpleGL/blob/master/images/ObjectsDiagram.png" width=100%/>
</p>

## Meshes

`Mesh` represents a single object entity, either loaded from .obj files or created using `glp` method calls (`glp` is a third party library that we use to help with creating geometry primitives like spheres and cubes). Each `Mesh` instance has the knowledge of its vertex buffer object and its vertex attribute object, and a list of `RenderInfo`s that contains informations about object colors and object transformations which will be used at render time.

If you have worked with VBOs and VAOs before, you'll know that there are some boilerplate setup for them, and this is done in `Mesh` constructor and destructor. Right now, the types of geometry primitives you can create are limited to the ones provided by `glp` (listed [here](https://github.com/Lahav174/SimpleGL/wiki/Design-Document#objects)), and once a primitive is added to the scene, all the subsequence instances of this shape would have the same underlying vertices data. This could be undesirable when a user wants to have a pyramid of 3 sides and another of 7 sides, but most of the time it is acceptable, so we leave it as future work. 

## Composites

`Composite`, on the other hand, represents an object entity composed of more than one other objects. It does not own any geometry data, but instead keeps track of a list of object references to `Mesh` instances - `ObjId`s. As the name suggests, when transformations are applied to a `Composite` object, the objects it own will also transform accordingly. 

Composite objects are not rendered because they are essentially groupings of `Mesh` instances; we only render `Mesh` instances in our render loop.

## ObjIds

We just mentioned that composite objects would keep track of a list of `ObjId`s. In fact, `ObjId` would be the only way for users to manipulate any object in SimpleGL. 

Every `ObjId` contains a pointer to the underlying object, and an id to identify which instance it is. We hide details about `BaseObj`, `Mesh`, and `Composite` and don't expose any pointers to these objects by making the two fields private. This way, the library can have full control in terms of managing the resources required for these objects. 

In short, `ObjId` would be the interface that users interact with, and it should stay updated with the `BaseObj` interface. 

## Potential Extensions

One limitation with `BaseObj` (essentially with `Mesh`) is that we only load in vertex positions and normals data. There is no support for texture coordinates, and therefore no way to apply textures to objects, and there is no way to add other custom data associated with each vertex. To extend this possibility to the users, the following ideas could work:

1. make the `add_obj()` method virtual so that users can implement a custom way of adding objects to the scene (which involves enhancing `ObjType`, producing more than just position and normal data, etc.)
2. let users implement another subclass of `BaseObj` and pass in a custom function to `add_obj()` to create the data needed by this new subclass
3. make our glp wrapper more general so that it can handle creating objects using another library/function of the user's choice

It would not be very straightforward and some refactoring would have to happen.

# SimpleGL Errors 

When an error happens, we try to still carry out the task by using defaults, but if that doesn't work, we'll return an error condition with a message to help users identify the bug. As the library grows, there will be more errors that we want to remind the users about. You can add more error codes as needed. 

# Future Work

SimpleGL in its current state is far from being complete. Here I will discuss some future work ideas:

1. As mentioned [earlier](#meshes), we want to further allow different underlying data for a single type of primitives
2. Once we actually allow texture coordinate data, we could think of make a `Texture` class that does the boilerplate
3. Let the user specify scene configuration through JSON files (or any other formats) and provide the functionality of storing the current scene configuration into a file
4. Provide multi-threading support

These are things that we wanted to get in but didn't have time to, but feel free to add more functionalities as long as it stays true the our principle of making OpenGL simple. 

> Written with [Typora](typora.io).