relativity.scad uses parent-child relationships to express alignments between objects in space. However, the same sorts of relationship are used by the built-in openscad modules to express CSG operations like difference, intersection, and hull. This presents a problem when you want to perform CSG operations between a parent object and its child. 

Enter the CSG operations. 

CSG operations in relativity.scad follow the same naming convention that's used throughout the library - take the name of the built in module and use the past tense to find the equivalent in relativity.scad. All CSG operations work by specifying the classes of objects on which they should operate. Object class is assigned through a special variable, `$class`. Classes should be a familiar concept to anyone who's spent some time in html, css, jquery, etc.

##`differed`

`differed()` takes two arguments: the first argument gives the class name for objects representing positive space, the second argument gives the class name for objects representing negative space. 

`differed()` is best demonstrated by example:

    differed("positive space", "negative space"){
        box(50, $class="positive space")
            rod(d=30, h=60, $class="negative space");
    }

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/construct.png)

##`hulled`

`hulled()` takes a single argument expressing an object class. `hulled()` finds all primitives with that class and performs a hull operation over them.

##`intersected`
`intersected()` takes a single argument expressing an object class. `intersected()` finds all primitives with that class and performs an intersection between them.

##A note on classes

Object class is assigned through a special variable, `$class`. `$class` by convention is a string variable expressing the space delimited classes that are associated with an object. Just like any other special variable, $class will be inherited from a parent unless explicitly stated otherwise.
 
Classes will be something familiar to anyone who's spent some time in html, css, or jquery. on its own, a class doesn't affect the render in any way. It's only through modules like `differed()` that a class gets its meaning.

There is one big difference between classes in relativity.scad and jquery - class names in relativity.scad must be composed of only a single character. This is due to limitations within OpenSCAD concerning text processing. I expect this will change within later versions of OpenSCAD.

Some people might also expect this means they can search for objects much like in jquery, using selector tags such as "." or "#". While this is a really cool idea, it is presently unimplemented. So far class selection is determined using OpenSCAD's built in `search()` function. This means you will have to watch out when targeting similarly named classes, e.g. "screwhead" will turn up as a result in a search for a class called "screw". 