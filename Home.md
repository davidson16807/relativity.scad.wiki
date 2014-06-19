##The OpenSCAD General Library of Relativity

### Table of Contents  
[Centering](#centering)  
[Alignment](#alignment)  
[Orientation](#orientation)  
[Scaling](#scaling)  
[Miscellaneous](#miscellaneous)  
[Demos](#demos)

This OpenSCAD library adds functionality to size, position, and orient objects relative to other geometric primitives.   

To do so, the library introduces a new set of modules to replace the default geometric primitives in OpenSCAD:

Module | Replaces
--------- | --------------
[[box]] | [cube](http://en.wikibooks.org/wiki/OpenSCAD_User_Manual/The_OpenSCAD_Language#cube)
[[rod]] | [cylinder](http://en.wikibooks.org/wiki/OpenSCAD_User_Manual/The_OpenSCAD_Language#cylinder)
[[ball]] | [sphere](http://en.wikibooks.org/wiki/OpenSCAD_User_Manual/The_OpenSCAD_Language#sphere)
[[space]] | 

All the original geometry primitives are still there if you need them, and you can decide how much or how little to use them. The new primitives have most all the behavior of their old counterparts, but with two important distinctions. 

### Centering

First, in place of `center` is a new attribute, `anchor`. This attribute specifies where the axis of rotation is to be placed relative to the object. The `anchor` attribute is given as a vector whose elements range from -1 (e.g. bottom of axis) to 1 (e.g. top of axis). A value of 0 indicates the anchor is to be centered along an axis. By default, `anchor` is [0,0,-1], indicating the bottom center of the object.

The following statements are equivalent:

    cube(50, center=false);
    box(50, anchor=[-1,-1,-1]);

    cube(50, center=true);
    box(50, anchor=[0,0,0]);

    cylinder(50, center=false);
    rod(50, anchor=[0,0,-1]);

    sphere(50, center=false);
    ball(50, anchor=[0,0,0]);

### Alignment
The second distinction among these new primitives allows for the creation of child objects. By default, a child object is positioned with its origin at the center of its parent:  

	box(50, anchor=[0,0,-1])
	sphere(d=55, center=true);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/children1.png)

this however can be changed using of a second operation, [[align]]:

	box(50, anchor=[0,0,-1])
	align([0,0,1])
	sphere(d=60);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/children2.png)

when combined with the anchor parameter, this can easily allow for stacking objects end-to-end:

	box(50, anchor=[0,0,-1])
	align([0,0,1])
	ball(50, anchor=[0,0,-1])
	align([0,0,1])
	rod(50, anchor=[0,0,-1]);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/children3.png)

To allow for readable code, relativity.scad comes with a few constants representing commonly used values for the `align` operator:

	top = [0,0,1];
	center=[0,0,0];
	bottom = [0,0,-1];
        x = [1,0,0];
        y = [0,1,0];

As mentioned, the `align` parameter defaults to `bottom`. All told, the code above can be rewritten:

	box(50)
	align(top)
	ball(50)
	align(top)
	rod(50);

### Orientation
Child objects by default will maintain the same z-axis orientation as their parent objects

	box(50, anchor=[0,0,-1])
	align([0,1,0])
	rod(d=50, h=50, anchor=[0,-1,0]);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/children4.png)

This, however, can be changed with the use of another parameter, `tilt`. When `tilt == true`, the z-axis of a child object will point away from its parent. 

	box(50, anchor=[0,0,-1])
	align([0,1,0],tilt=true)
	rod(d=50, h=50, anchor=[0,0,-1]);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/tilt.png)

Alternatively, the [[orient]] function can be used to point the top of a child object in any arbitrary direction. Sometimes rotation using `orient` can be more intuitive than using `rotate`

	box(50, anchor=[0,0,-1])
	align([0,1,0])
	orient([0,1,1])
	rod(d=50, h=50, anchor=[0,0,-1]);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/orient.png)

### Sizing

relativity.scad exposes a dynamic variable, `$parent_sizing`, in case there are any unforseen circumstances where something needs to be done relative to a parent object. This can also be used when setting the size of a child, say, when creating a fractal: 

	box([50,50,50])
	align(top)
	box(0.8*$parent_size)
	align(top)
	box(0.8*$parent_size);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/parent_size1.png)

To ease the use of `$parent_size`, geometric primitives for `rod` and `ball` accept `size` as their first parameter argument, much like `cube` and `box`. 

	rod([50,50,50])
	align(top)
	rod(0.8*$parent_size)
	align(top)
	rod(0.8*$parent_size);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/parent_size2.png)

An interesting consequence to this means you can pass `rod` and `ball` different values for x,y, and z:

	rod([50,50,50])
	align(top)
	rod([$parent_size.x*.5, $parent_size.y*.7, $parent_size.z*.9])
	align(top)
	rod([$parent_size.x*.5, $parent_size.y*.7, $parent_size.z*.9]);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/parent_size3.png)

Another, more unfortunate side effect means `rod` currently does not currently support multiple diameters/radii through the `d1` and `d2` parameters. This may change as need arises, but for now you can still use the original `cylinder` primitive when circumstances call for it.

In the examples above, we often create a child object that has the same shape as it parent but with a slightly smaller size. relativity.scad also offers an additional module, `parent()` for these circumstances. When invoked as a child, the `parent()` module creates an object with the same size and shape as its parent.  Size can be optionally supplied if one only wants to copy the shape.

	ball(d=50)
	align(top)
	parent(anchor=bottom)
	align(top)
	parent(.5*$parent_size, anchor=bottom);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/parent1.png)

The [[tree demo]] provides a good example for the `parent()` and `$parent_size` functionality.

### Miscellaneous

The library also provides a number of helper functions relevant to generating printable models

Module | Description
--------- | --------------
[[minkowski_difference]] | subtracts one child object from the perimeter of another 
[[buffer]] | adds to an object's perimeter along the xy plane 
[[erode]] | subtracts from an object's perimeter along the xy plane 
[[wrap]] | returns  an object that wraps around a given child along the xy lane 
[[hollow]] | hollows out an object along the xy plane 
[[slice]] | returns a 3d slice of the object with a given height 
[[bed]] | projects an object and extrudes a 3d object from it; good for aking printable beds 
[[mill]] | like difference(), but removes any overhang that may obstruct ttempts to mill or print an object 
[[bridge]] | like hull(), but excludes the hulls for individual child bjects to allow combining detailed geometries 
[[bridged]] | variant of bridge() that includes child objects in the result 

as well as functions relevant to generating repeated patterns:

Module | Description
--------- | --------------
[[mirrored]] | form bilaterally symmetric objects using the mirror() function 
[[rotated]] | form radially symmetric objects by repeated calls to rotate() 
[[translated]] | form repeating patterns by repeated calls to translate() 

### Demos

* [[Stepper Motor]]
* [[Smartrap Motor Mount]]
* [[Flower]]
* [[Tree|tree demo]]
* [[Centipede]]