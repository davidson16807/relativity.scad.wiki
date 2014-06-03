##Tree Demo

In this demo, we'll use our newfound abilities to align and scale objects relative to one another to create a fractal pattern: a tree. 

Let's start with the trunk. 

	rod(d=20, h=100);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/tree1.png)

Now let's stick a branch on it. We'll use `parent` to copy the shape and size of the trunk. From there, we just scale it down some.

	rod(d=20, h=100)
		align(top)
		scale([0.8, 0.8, 0.8])
		parent(anchor=bottom);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/tree2.png)

Most real trees have more than one branch, though, so we'll rotate and mirror it.

	rod(d=20, h=100)
		align(top)
		mirrored([1,0,0])
		rotate([0,15,0])
		scale([0.8, 0.8, 0.8])
		parent(anchor=bottom);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/tree4.png)