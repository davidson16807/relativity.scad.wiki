relativity.scad uses parent-child relationships to express alignments between objects in space. However, the same sorts of relationship are used by the builtin openscad modules to express CSG operations like difference, intersection, and hull. This causes a problem when you want to, say, take the difference between a parent object and its child. 

Enter `differed()`. 

`differed()` takes two arguments: the first argument represents the class name for objects representing positive space, the second argument represents the class name for objects representing negative space. The class of a object can be assigned through a special variable, `$class`. 

`differed()` is best demonstrated by example:

    differed("positive space", "negative space"){
        box(50, $class="positive space")
            rod(d=30, h=60, $class="negative space");
    }

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/construct.png)

Classes are something that will be familiar to anyone who's spent some time in html/jquery - on their own, classes don't affect the render in any way. They require modules like `differed()` to give them meaning. 
