##Tree Demo

In this demo, we'll use our newfound abilities to align and scale objects relative to one another to create a fractal pattern: a tree. 

Let's start with the trunk. 

	rod(d=20, h=100);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/tree1.png)

Now let's stick a branch on it. We'll use `parent` to copy the shape and size of the trunk. From there, we just scale it down some.

	rod(d=20, h=100)
		scale([0.8, 0.8, 0.8])
		parent(anchor=bottom)