    module minkowski_difference()

`minkowski_difference` is intended to compliment the `minkowski` module that already comes available with OpenSCAD. When given two children, `minkowski` performs [Minkowski addition](http://en.wikipedia.org/wiki/Minkowski_addition), adding one object onto the borders of the other.

`minkowski_difference` however performs the inversion, removing one object from the borders of the other.

Implementing such a low level operation is difficult using the OpenSCAD language, but it is possible. relativity.scad accomplishes this by modeling the negative space of an object, then performing minkowski addition on that negative space and finding the negative space of the result. 

In pseudocode, you can think of it this way:

    minkowski_difference(a,b):
    	return -(-a + b)

OpenSCAD does not have a good way to represent negative space. This makes sense, because the negative space of any finite object will be infinite in size. Such an object is obviously not printable, so its not useful to implement in OpenSCAD. relativity.scad gets around this fact by finding the minkowski addition between the two children and subtracting the second one from the result. 

You can think of this as creating a mould around the first object. The object is removed from the mould, and the walls of the mould are lined with some space filling material. You then cast an object from the mould, and the resulting cast is slightly smaller than the object you started with. This cast is the minkowski difference.

Altogether, the `minkowski_difference` module is implemented as follows:

	module minkowski_difference(){
		difference(){
			children(0);
			minkowski() {
				difference(){
					minkowski() {
						children(0);
						children(1);
					}
					children(0);
				}
				children(1);
			}
		}
	}

Even by itself, `minkowski` is a slow operation. It goes without saying that `minkowski_difference` is even slower. Unless time is not a concern for you, `minkowski_difference` should be used sparingly, and when use should consider simple geometries. 