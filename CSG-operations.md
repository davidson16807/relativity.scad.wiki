relativity.scad uses parent-child relationships to express alignments between objects in space. However, the same sorts of relationship are used by the built-in openscad modules to express CSG operations like difference, intersection, and hull. This presents a problem when you want to perform CSG operations between a parent object and its child. 

Enter the CSG operations. 

CSG operations in relativity.scad follow the same naming convention that's used throughout the library - take the name of the built in module and use the past tense to find the equivalent in relativity.scad. As an example, the `differed()` function is a stand in for `difference` in vanilla OpenSCAD. 

All CSG operations work by specifying the class of objects on which they should operate. Object class is assigned through a special variable, `$class`. Classes should be a familiar concept to anyone who's spent some time in html, css, jquery, etc., but if they aren't, no worries - just read on.

##differed

    differed(positive, negative, unaffected=undef)

`differed()` takes two arguments: the first argument gives the class name for objects representing positive space, the second argument gives the class name for objects representing negative space. 

`differed()` is best demonstrated by example:

    differed("positive", "negative"){
        box(50, $class="positive")
            rod(d=30, h=60, $class="negative");
    }

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/construct.png)

An additional parameter, `unaffected`, specifies the class or classes that should be unaffected by the presence of negative space. By default, `unaffected` is set to any class that is not already covered under the `positive` or `negative` parameters.

In essence, `differed()` can be thought of as follows:

	module differed(positive, negative, unaffected){
		difference(){
			show(positive)
				children();
			show(negative)
				children();
		}
		show(unaffected)
			children();
	}

##hulled

    hulled(class="*")

`hulled()` takes a single argument expressing an object class. `hulled()` finds all primitives with that class and performs a hull operation over them. Everything not specified by the `class` selector is left untouched.

In essence, `hulled()` can be thought of as follows:

	module hulled(class){
		hull()
		show(class)
		children();

		hide(class)
		children();
	}

##intersected

    intersected(class1, class2, unaffected=undef)

`intersected()` takes two arguments expressing object class. `intersected()` finds all primitives with those classes and performs an intersection between them.

An additional parameter, `unaffected`, specifies the class or classes that should render as if no intersection was applied. By default, `unaffected` is set to anything that is not covered by the `class1` or `class2` parameters.

##show

    show(class)

`show()` will exclusively render primitives that match the class selector you provide. 
 
 
##hide

    hide(class)

`hide()` will exclusively render primitives that do *not* match the class selector you provide. 

##attach
 
    attach(class)
 
New to version 2015.02.14. `attach()` is just an all-around neat function. `attach()` enables you to create a module with multiple references to the `children()` operator. When it comes time to invoke the module, you can pick and choose which of these references will handle the child modules you pass to it. 

This might be easier to understand with an example. Let's take the [motor demo] (https://github.com/davidson16807/relativity.scad/wiki/Stepper-Motor)for instance :

	box(42)
	align(top)
	{
	    rod(d=22,h=10);
	    
	    translated(31*y, [-1,1]/2) 
	    translated(31*x, [-1,1]/2) 
	    rod(d=3,h=7);
	}

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/motor4.png)

What if we want to make a motor mount? One way we can do it is to wrap some material around the screws and rotor. We'll take the hull of the wrappers then subtract out some space for the motors, like so: 
 
	differed("motor")
	hulled("wrapper")
	box(42, $class="motor")
	align(top)
	{
	    rod(d=22,h=10)
	    rod(d=30,h=10, $class="wrapper");
	    
	    translated(31*y, [-1,1]/2) 
	    translated(31*x, [-1,1]/2) 
	    rod(d=3,h=10)
	    rod(d=10,h=10, $class="wrapper");
	}

But now the motor and the mount are mixed in with one another. What if we want to keep them separate? 

Enter `attach()`. First we'll setup a module that just contains parts for the motor. We'll include the `children()` operator where we think we'll want other parts to interface with the design.

	module motor(){
		box(42, $class="motor")
		align(top)
		{
		    rod(d=22,h=10, $class="motor rotor")
		    children();
		    
		    translated(31*y, [-1,1]/2) 
		    translated(31*x, [-1,1]/2) 
		    rod(d=3,h=10, $class="motor screw")
		    children();
		}
	}

When we invoke the `motor()` module, we'll include the wrappers as child modules, then perform `differed()` and `hulled()` as we did before.

	differed("motor")
	hulled("wrapper")
	motor(){
		attach("rotor")
		rod(d=30,h=10, $class="wrapper");
		
		attach("screw")
	        rod(d=10,h=10, $class="wrapper");
	}

Neat, but how does it work? Well, when you execute the code above, every child module that is supply to motor() module upon invocation gets inserted into every instance of the `children()` operator inside the module. All attach() does is filter which child should render in a particular location. It does this by checking the the classes assigned to the child's parent location. 

In other words, the above code could be rewritten as follows:

	differed("motor")
	hulled("wrapper")
	motor(){
		show("rotor>*")
		rod(d=30,h=10, $class="wrapper");
		
		show("screw>*")
	        rod(d=10,h=10, $class="wrapper");
	}

##Classes

Object class is assigned through a special variable, `$class`. `$class` by convention is a string variable expressing the space delimited classes that are associated with an object. By convention, compound words are "dash-delimited", however relativity.scad is able to support other conventions as well, including "underscore_delimited" and "CamelCase" class names. As with other special variable, $class will be inherited from a parent unless explicitly stated otherwise.

On its own, a class doesn't affect the render in any way. It's only through modules like `differed()` that a class gets its meaning. 
 
##Selectors

Selectors are the means through which CSG operations specify class. Selectors are strings whose format is meant to resemble a subset of [CSS selector syntax](http://www.w3schools.com/cssref/css_selectors.asp). 

As of version 2015.02.14, selectors support the following syntax:

Selector| Description | Comments
--------- | -------------- | --------
* | selects all primitives | 
foo,bar | Selects all primitives of class "foo" or "bar" | note the lack of whitespace
foo.bar | Selects all primitives both of class "foo" and "bar" | this differs from CSS, where "." indicates a selection based on class
foo bar | Selects all primitives of class "bar" with any ancestor of class "foo" | 
foo>bar | Selects all primitives of class "bar" whose parent is of class "foo" | 
not(foo) | Selects all primitives where $class does *not* contain "foo" | 
foo bar,baz boo | Selects primitives with ancestor of class "foo". Selected primitives are either of class "bar", or are of class "boo" while also having an ancestor of class "baz" | Note how operators are applied - operators are applied left to right. There is no order of operation.
(foo bar),baz boo | Selects two types of primitives. The first type is of class "bar" with ancestor of class "foo". The second type is of class "foo" with ancestor of class "baz". | Normal operator precedence is overridden by parentheses, unlike CSS

Note that syntax shown above may be subject to change. This is particularly the case where incongruities exist with the CSS selector syntax.

####A note on selector tags
The similarities between relativity and CSS might lead one to believe they can search for objects  in relativity with the help of selector tags such as "." or "#". While this is a really cool idea, it is currently unimplemented to avoid confusing users who are not familiar with CSS. I expect this will change if there turns out to be sufficient demand for this feature. 