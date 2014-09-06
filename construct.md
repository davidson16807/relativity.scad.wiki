`construct()` is best demonstrated by example:

    construct(){
        box(50, $show=$positive)
            rod(d=30, h=60, $show=$negative);
    }

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/construct.png)

`construct()` is relativity.scad's effort to implement constructive solid geometry that considers positive and negative spaces. It performs unions where positive space encounters positive space, and differences where positive space encounters negative space.

Its behavior rides upon the functionality exposed by the `$show` parameter in relativity.scad's [[primitives]]. Normally, `$show` sets whether a primitive should be rendered. A value of `$show=false` indicates a primitive does not display. Its children will not display either, unless stated otherwise by `$show=true`. This is useful for creating invisible placeholder objects that can be used to align other primitives:

    box(50, $show=false)
        rod(d=30, h=60, $show=true);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/show.png)

`construct()` simply introduces two special variables that can be used with `$show`: `$positive` and `$negative`. When `$show==$positive`, the object is shown as positive space, and when `$show==$negative`, the object is shown as negative space. `construct()` internally finds the difference of the children made when setting these variables to different values.

So all `construct()` really does is this:

	module construct(){
		difference(){
			assign($positive=true, $negative=false)
				children();
			assign($positive=false, $negative=true)
				children();
		}
	}