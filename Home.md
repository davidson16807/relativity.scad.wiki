# The OpenSCAD General Library of Relativity

### Table of Contents  
[Installation](#installation)  
[Primitives](#primitives)  
[Centering](#centering)  
[Alignment](#alignment)  
[Orientation](#orientation)  
[Sizing](#sizing)  
[Styling](#styling-aka-csg)  
[Demos](#demos)

### Installation
To use the library on your own machine, download "relativity.scad" from the project page on Thingiverse. This will get you the latest stable release. Alternatively, you can download the latest unstable release of relativity.scad from the root folder of the project page on github.

Once you download the file, place it in the OpenSCAD folder on your machine. The location of this folder varies by operating system. Start OpenSCAD and type the following:

    include <relativity.scad>

Its important you import relativity using the "include" keyword. relativity.scad needs to declare variables during its initialization. If you import relativity.scad with the "use" keyword, OpenSCAD will not load these variables, and strange behavior will result!


### Primitives 

This OpenSCAD library adds functionality to size, position, and orient objects relative to other geometric primitives.   

To do so, the library introduces a new set of modules to replace the default geometric primitives in OpenSCAD:

Render | Module | Replaces
--- | --- | ---
[[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/primitives/box.png \| width=150px]] | [[box]] | [cube](http://en.wikibooks.org/wiki/OpenSCAD_User_Manual/The_OpenSCAD_Language#cube)
[[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/primitives/rod.png \| width=150px]] | [[rod]] | [cylinder](http://en.wikibooks.org/wiki/OpenSCAD_User_Manual/The_OpenSCAD_Language#cylinder)
[[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/primitives/ball.png \| width=150px]] | [[ball]] | [sphere](http://en.wikibooks.org/wiki/OpenSCAD_User_Manual/The_OpenSCAD_Language#sphere)

All the original geometry primitives are still there if you need them, and you can decide how much or how little to use them. The new primitives have most all the behavior of their old counterparts, but with two important distinctions. 

### Centering

First, in place of `center` is a new attribute, `anchor`. This attribute specifies where the axis of rotation is to be placed relative to the object. The `anchor` attribute is given as a vector whose elements range from -1 (e.g. bottom of axis) to 1 (e.g. top of axis). A value of 0 indicates the anchor is to be centered along an axis. 

|  | +1 | 0 | -1 |
| :--- | :--- | :--- | :--- |
X| ![anchor = \[1,0,0\]](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/anchor100.png) anchor = [1,0,0] | ![anchor = \[0,0,0\]](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/anchor000.png) anchor = [0,0,0]| ![anchor = \[-1,0,0\]](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/anchor-100.png) anchor = [-1,0,0] 
Y| ![anchor = \[0,1,0\]](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/anchor010.png) anchor = [0,1,0] | ![anchor = \[0,0,0\]](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/anchor000.png) anchor = [0,0,0] | ![anchor = \[0,-1,0\]](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/anchor0-10.png) anchor = [0,-1,0]
Z| ![anchor = \[0,0,1\]](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/anchor001.png) anchor = [0,0,1] | ![anchor = \[0,0,0\]](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/anchor000.png) anchor = [0,0,0]| ![anchor = \[0,0,-1\]](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/anchor00-1.png) anchor = [0,0,-1] 
 

### Alignment
The second distinction among these new primitives allows for the creation of child objects. By default, a child object is positioned with its origin at the center of its parent:  

	box(50, anchor=[0,0,-1])
	    sphere(d=55);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/children1.png)

this however can be changed using of a second operation, [[align]]:

	box(50, anchor=[0,0,-1])
	    align([0,0,1])
	    sphere(d=60);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/children2.png)

You can align objects along any axis. The value passed to `align()` is a vector whose elements range from -1 (e.g. bottom of axis) to 1 (e.g. top of axis). A value of 0 indicates an object is to be placed at the center of its parent along that axis. 

|  | +1 | 0 | -1
| --------- | --------- | --------- | --------- |
X | ![align([1,0,0])](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/align100.png) align([1,0,0]) | ![align([0,0,0])](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/align000.png) align([0,0,0]) | ![align([-1,0,0])](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/align-100.png) align([-1,0,0]) 
Y | ![align([0,1,0])](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/align010.png) align([0,1,0]) | ![align([0,0,0])](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/align000.png) align([0,0,0]) | ![align([0,-1,0])](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/align0-10.png) align([0,-1,0]) 
Z | ![align([0,0,1])](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/align001.png) align([0,0,1]) | ![align([0,0,0])](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/align000.png) align([0,0,0]) | ![align([0,0,-1])](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/align00-1.png) align([0,0,-1])

You can also pass a list of vectors. When you pass a list of vectors, `align()` will create duplicates of its children in the locations indicated by your vectors. 

	box(50, anchor=[0,0,-1])
	    align([[0,0,1], [0,1,0]])
	    sphere(d=60);

The examples above use `sphere()` as their child object. However, `ball()` can also be be used as a child. Using `ball()` will allow us to combine `align()` and `anchor`, making it easy to stack objects end-to-end:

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
	z = [0,0,1];

It is also possible to combine this constant with `+` or `-` operators, since OpenSCAD does (simple) vector calculations.
        
There are also two special variables that are exposed by the `align()` module, `$inward` and `$outward`. `$inward` points towards the center of a parent object, while `$outward` points away from it.

The `anchor` parameter defaults to `$inward`. This is meant to facilitate stacking objects. All told, the code above can be rewritten:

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

This, however, can be changed with the use of another module, `orient`. The [[orient]] module will redirect the top of a child object to face a given direction. Sometimes rotation using `orient` can be more intuitive than using `rotate`

	box(50, anchor=[0,0,-1])
	align([0,1,0])
	orient([0,1,1])
	rod(d=50, h=50, anchor=[0,0,-1]);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/orient.png)

You can also pass a list of vectors to `orient`. In this case, `orient` will create duplicates of its children with their tops facing the directions you specify in the list. 

    //OpenSCAD logo:  
    differed("hole", "not(hole)")  
    ball(50)  
    orient([x,y,z])  
    rod(d=25, h=50, $class="hole");  

### Sizing

relativity.scad exposes a dynamic variable, `$parent_size`, in case there are any unforeseen circumstances where something needs to be done relative to a parent object. This can also be used when setting the size of a child, say, when creating a fractal: 

	box([50,50,50])
	align(top)
	box(0.8*$parent_size)
	align(top)
	box(0.8*$parent_size);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/parent_size1.png)

The [[tree demo | https://github.com/davidson16807/relativity.scad/wiki/Tree]] provides a good example for the `parent()` and `$parent_size` functionality.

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

Another, more unfortunate side effect means `rod` does not currently support multiple diameters/radii through the `d1` and `d2` parameters. This may change as need arises. You can still use the original `cylinder` primitive when circumstances call for it, but a better idea might be to perform the hull between two rods, one of infinitesimal height.
 
    hulled() rod(d=30, h=infinitesimal) rod(d=10, h=20);


### Styling (AKA "CSG")

Relativity.scad transforms the way you work with objects in OpenSCAD. You'll find yourself working a lot more with "tree-like" structures, where geometric primitives nest inside one another. This is similar to the way you write using nested tags in html. Just like html, there is a system for performing operations on the tree-like structure. In html, there's css. In relativity, there's the [[CSG operations|CSG-operations]]:


Module | Demo | Code
--------- | -------------- | -------------
[[differed\|CSG-operations#differed]] | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/csg/differed.png \| width=100px]] | <pre>differed("hole","not(hole)") <br/> ball(50)  <br/> orient([x,y,z])  <br/> rod(d=25, h=50, $class="hole"); </pre> | performs difference() between two object classes
[[hulled\|CSG-operations#hulled]] | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/csg/hulled.png \| width=100px]] | <pre>hulled("hole")<br/> ball(50)  <br/> orient([x,y,z])  <br/> rod(d=25, h=50, $class="hole");  </pre>   | performs hull() on all objects of a class
[[intersected\|CSG-operations#intersected]] | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/csg/intersected.png \| width=100px]] | <pre>intersected("hole", "not(hole)")<br/> ball(50)  <br/> orient([x,y,z])  <br/> rod(d=25, h=50, $class="hole");  </pre>   | performs intersection() between two object classes
[[show\|CSG-operations#show]] | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/csg/show.png \| width=100px]] | <pre>show("hole")<br/> ball(50)  <br/> orient([x,y,z])  <br/> rod(d=25, h=50, $class="hole");  </pre>   | shows only objects of a given class
[[hide\|CSG-operations#hide]] | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/csg/hide.png \| width=100px]] | <pre>hide("hole")<br/> ball(50)  <br/> orient([x,y,z])  <br/> rod(d=25, h=50, $class="hole");  </pre>   | hides all objects of a given class
[[colored]] | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/csg/colored.png \| width=100px]] | <pre>colored("red", "hole") <br/> ball(50) <br/> orient([x,y,z]) <br/> rod(d=25, h=50, $class="hole"); </pre>  
[[scaled]] | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/csg/scaled.png \| width=100px]] | <pre>scaled(0.95, "hole") <br/> ball(50) <br/> orient([x,y,z]) <br/> rod(d=25, h=50, $class="hole"); </pre>  
[[resized]] | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/csg/resized.png \| width=100px]] | <pre>resized([47,47,47], "hole") <br/> ball(50) <br/> orient([x,y,z]) <br/> rod(d=25, h=50, $class="hole"); </pre>  
[[mirrored]] | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/csg/mirrored.png \| width=100px]] | <pre> mirrored(y) <br/> rotated(22*z, class="hole") <br/> ball(50) <br/> orient([x,y,z]) <br/> rod(d=25, h=50, $class="hole"); </pre>  | forms bilaterally symmetric objects using the mirror() function 
[[rotated]] | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/csg/rotated.png \| width=100px]] | <pre>rotated(22*z, class="hole") <br/> ball(50) <br/> orient([x,y,z]) <br/> rod(d=25, h=50, $class="hole"); </pre>  | forms radially symmetric objects by repeated calls to rotate() 
[[translated]] | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/csg/translated.png \| width=100px]] | <pre>translated(10*z, class="hole") <br/> ball(50) <br/> orient([x,y,z]) <br/> rod(d=25, h=50, $class="hole"); </pre>  | forms repeating patterns by repeated calls to translate() 


## Selectors

Selectors are the means through which CSG operations specify class. Selectors are strings whose format is meant to resemble a subset of [CSS selector syntax](http://www.w3schools.com/cssref/css_selectors.asp). 

Illustrations below uses the following code:

    colored("blue", ...)
    ball(50, $class="parent")
    {
        align(x)
        ball(40, $class="child A")
        align(x)
        ball(30, $class="grandchild");
        
        align(z)
        ball(40, $class="child B")
        align(z)
        ball(30, $class="grandchild");
        
        align(-x)
        ball(40, $class="child C")
        align(-x)
        ball(30, $class="grandchild");
    }

As of version 2015.02.14, selectors support the following syntax:

| Selector | Description | Comments |
| --------- | -------------- | -------- |
| * | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/selectors/all.png]] | selects all primitives | 
| A,B | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/selectors/A%2CB.png]] | Selects all primitives of class "A" or "B" | note the lack of whitespace
| not(A) | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/selectors/not(A).png]] | Selects all primitives where $class does *not* contain "A" | 
| child.A | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/selectors/child.A.png]] | Selects all primitives both of class "child" and "A". NOTE: this differs from CSS, where "." indicates a selection based on class
| parent grandchild | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/selectors/parent%20grandchild.png]] | Selects all primitives of class "grandchild" with any ancestor of class "parent" | 
| parent>grandchild | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/selectors/parent%3Egrandchild.png]] | Selects all primitives of class "grandchild" whose parent is of class "parent". All "grandchild" objects have "child" objects as their parent, so no object is selected.  | 
| parent child,B grandchild | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/selectors/parent%20child%2CB%20grandchild.png]] | Note how operators are applied - operators are applied left to right. There is no order of operation.
| (parent child),B grandchild | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/selectors/(parent%20child)%2CB%20grandchild.png]] | Selects two types of primitives. The first type is of class "grandchild" with ancestor of class "A". The second type is of class "grandchild" with ancestor of class "B". NOTE: Normal operator precedence is overridden by parentheses, unlike CSS.

Note that syntax shown above may be subject to change. This is particularly the case where incongruities exist with the CSS selector syntax.



 
 
### Demos
Link | Render |  Description
--- | --- | ---
[[Tree]] | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/tree/7.png \| width=200px]] | A fractal tree rendered using `parent()` and `mirrored()`
[[Stepper Motor]] | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/motor/14.png \| width=200px]]  | A high fidelity NEMA-17 stepper motor written in 50 lines of code
[[Motor Mount]] | [[https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/mount/2.png \| width=200px]] | A stepper motor mount made easy with `attach()`
[[Human Body]] | [[http://thingiverse-production-new.s3.amazonaws.com/renders/ad/09/2b/a0/8c/render_preview_featured.jpg \| width=200px]] | A human body designed using techniques in classical figure drawing. Work in progress. Not for the faint-hearted.
[[Flower \| width=200px]] |  | 
[[Centipede \| width=200px]] |  | 