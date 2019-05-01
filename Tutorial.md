
# SimpleGL Tutorial
## Introduction
OpenGL, the most prevalent graphics specification, is used to render 3D scenes, and can be leveraged to make animations like movies and visualizations of physics simulations and interactive video games. However, current OpenGL implementation libraries are hard to learn and use due to the high level of customizability and functionality offered, even though much of this customizability isn't needed for the majority of use cases.

SimpleGL is a beginner-friendly, easy to use wrapper around GLFW, an open source implementation of OpenGL. By abstracting away and defaulting parts of OpenGL, SimpleGL significantly decreases the ramp up time for learning how to write a graphics program compared to barebones GLFW and dramatically decreases the lines of code needed to write a graphics program for those use cases that don't require extreme customizability.

This tutorial will walk through the writing of a simple graphics program from start to finish. It assumes the reader has worked with C++ before. For the full source code see (TODO: put in repo).

## Required Environment and Preliminary Steps

- C++17
- clang: macOS version `Apple LLVM version 10.0.1 (clang-1001.0.46.3)`
- ar (command line tool)
- glfw3: Run `brew install glfw3` if using Mac OS.

Make sure you have all of the above installed. Then, download the source code in this repository and run `make` in the top level. This will generate a `libSimplegl.a` file in the generated `build/` directory.

(You can run `make clean` if you ever need to remove all the created files.)

## Creating the Program
### Setting up the Scene
Create a file named `hellosimplegl.cpp`. Include "simplegl.hpp" in the program and set up a main function. All of SimpleGL is inside the sgl namespace, so we can use `using namespace sgl` to make it easier to use SimpleGL functions.
So far, the file should look like this:
```C++
#include "simplegl.hpp"
using namespace sgl;
int main(int argc, char** argv){

}
```
To start using SimpleGL create a Scene object (let's use the default values--for more options see the [API](https://github.com/Lahav174/SimpleGL/wiki/SimpleGL-API)):
```C++
Scene s; // default screen size is 800 x 600
```
Everything you want to see at the end on the screen, needs to get added to the Scene object, which is also what ultimately handles rendering all the objects it contains.
### Adding objects to the Scene
Objects in SimpleGL are called identified and operated on by their `ObjId`. These objects can be one of the types provided by SimpleGL (sphere, truncated cone, cylinder, cone, pyramid, torus, box, composite). Composite is a special type of object that is made of two or more objects. You can also add a custom object which can be initialized from a .obj file.

The default objects, with the exception of composite, can be created with default parameters.

To add any object, you must use the `add_obj()` function which acts on a Scene object and returns an `ObjId` which as mentioned above, allows you to identify the object for transformations later. For a full explanation of all the options with respect to this function please see the [API](https://github.com/Lahav174/SimpleGL/wiki/SimpleGL-API), otherwise, here we will demonstrate how to use this function by example.

The only required parameter for `add_obj()` is the type of object you are creating. For example, let's add a few basic default objects:
```C++
// add a default sphere and default box
ObjId my_sphere = s.add_obj(Shape::sphere);
ObjId my_box = s.add_obj(Shape::box);
```
For all objects, you can also specify a non-default color using the `color` type which is a typedef of type glm::vec3, a 3-element vector that specifies the RGB values of a color. 
```C++
// add a default box with a color
color myColor = glm::vec3(0.8, 0.6, 0.8);
ObjId my_box2 = s.add_obj(Shape::box, myColor);
```
Some shapes can have additional non-default parameters. Like the pyramid, which defaults to 3 sides. We can change this value, by using the `obj_params` type. This type encapsulates all the possible parameters for any kind of object, including custom objects from .obj files and composite objects. Thus it's a bit complicated.

Here's a diagram showing the structure of `obj_params`, where the dotted line means the parent node can be either of the children nodes, and the solid lines mean the child is a field of the parent node:
```mermaid
graph TD;
A(obj_params) --> B(comp)
A --> C(glp_params)
C -.-> D(params)
C -.->  E(string)
D --> F(sides)
D --> G(accuracy)
```
That is to say, the `obj_params` contains two fields, `comp` which is a vector of `ObjId`s and `glp_params`, where `glp_params` is a variant of `params` and string and where `params` has two integer fields, `sides` and `accuracy`.

Here's an example where we create a pyramid object that has a non-default number of sides:
```C++
// add pyramid with 7 sides 
obj_params oparams;
params p = {.accuracy = 7};
oparams.glp_params = p;
ObjId my_pyramid = s.add_obj(Shape::pyramid, myColor, oparams); // myColor is defined above
```
As you can see we set the `accuracy` field here which requires creating an `obj_params` and a `params` and then setting the `accuracy` field in `params` and then assigning our `params` variable to our `obj_params`'s `glp_params` field.

In a similar vein, we can use the correct fields of `obj_params` to create composite objects. Let's make a composite of the default box and sphere we created above.
```C++
// we created my_sphere and my_box above
obj_params opComposite;
opComposite.comp = {my_sphere, my_box};
ObjId c1 = s.add_obj(Shape::composite, myColor, opComposite);
```
Creating a composite object is as simple as creating the objects you want to compose first and then setting the `obj_params`'s `comp` field to be a vector of the objects you want to compose and then calling `add_obj` with the parameters and the type `Shape::composite`. 

We can also load objects from .obj files using the right settings of `obj_params` and `add_obj()`. If you don't have your own .obj file you want to load, the SimpleGL repository has several .obj files to choose from in `test/obj_files/`. Pick one and get the filepath of that file. Here we chose to use kitten.obj
```C++
obj_params oparamKitten;
oparamKitten.glp_params = "/path/to/test/obj_files/kitten.obj"; // replace this with your filepath
ObjId my_kitten = s.add_obj("kitten", myColor, oparamKitten);
```
### Transforming the objects
So far we have only added objects to the scene. Now let's move them to a different area of the screen, scale, or rotate them. These transformations are accomplished via transformation functions that operate on an `ObjId` type. They are documented in detail in the  [API](https://github.com/Lahav174/SimpleGL/wiki/SimpleGL-API). Here we will explore a few transformations by example.

Let's translate and scale the pyramid we just added.
```C++
my_pyramid.translate(glm::vec3(4.2,1.2,-0.2));
my_pyramid.scale(0.5);
```
TODO add more here

### Rendering the scene

At this point we are satisfied with the transformations and are ready to render the scene. This is a simple one line call:
```C++
s.render();
``` 
This call will open up a window with the scene rendered when you run the program. The window will be open until you close it (you can do so by hitting the esc key). You can use your mouse or the keyboard controls stated in the README to move around the scene and manipulate the view and objects.

## Compile and Execute the Program

 We will need to link with -lSimplegl when compiling. 

> Written with [StackEdit](https://stackedit.io/).