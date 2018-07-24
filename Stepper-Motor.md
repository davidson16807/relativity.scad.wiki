## Stepper Motor Demo

In this tutorial, we'll model a [NEMA 17 stepper motor](http://reprap.org/wiki/NEMA_Motor). The Nema motor is a de facto standard for the reprap project and modeling it is a first step towards designing your own printer parts. 

So let's start with the specs:

![](http://reprap.org/mediawiki/images/thumb/7/70/Step_motor_nema_17_stepper_motor.jpg/450px-Step_motor_nema_17_stepper_motor.jpg)

We need a box that's 42mm x 42mm in size.

    box(42);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/motor/1.png)

Stack on top of that a clearance for gears that's 22mm in diameter and set it to whatever height sounds reasonable.

<pre>
box(42)
<b>align(top)
rod(d=22,h=10);</b>
</pre>

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/motor/2.png)

Now the screws. Screws are set 31mm apart, so position a rod at half this distance from the center along the x and y axes. We'll use `translated` to do it in all four corners of the motor.

<pre>
box(42)
align(top)
{
    rod(d=22,h=10);
    <b>
    translated(31*y, [-1,1]/2) 
    translated(31*x, [-1,1]/2) 
    rod(d=3,h=7);</b>
}
</pre>

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/motor/4.png)

## Screw Heads

We now have a pretty functional model for most practical purposes. Well, that was easy. Feels like this tutorial should have gone on longer. For the hell of it, let's put some heads on our screws.

<pre>
box(42)
align(top)
{
    rod(d=22,h=10);
    
    translated(31*y, [-1,1]/2) 
    translated(31*x, [-1,1]/2) 
    rod(d=3,h=7)
    <b>align(top)
    rod(d=6,h=2);</b>
}
</pre>

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/motor/5.png)

Add some screw slots, too. Here we need to perform a difference, but we can't just call `difference` because the screw slots are going to be the children of the screw heads. Instead, we'll assign the screw slots as negative space and use relativity's [[CSG operations]] to take the difference between positive and negative spaces.

<pre>
box(42, $class="positive")
align(top)
{
    rod(d=22,h=10);
    
    translated(31*y, [-1,1]/2) 
    translated(31*x, [-1,1]/2) 
    rod(d=3,h=7)
    align(top)
    differed("negative", "positive")
    rod(d=6,h=2)
    <b>align(top)
    box([4,1,1], anchor=top, $class="negative");</b>
}
</pre>

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/motor/6.png)

Let's make it a Philip's screw. We'll use `rotated` to take the slot above and apply it in two different directions.

<pre>
box(42, $class="positive")
align(top)
{
    rod(d=22,h=10);
    
    translated(31*y, [-1,1]/2) 
    translated(31*x, [-1,1]/2) 
    rod(d=3,h=7)
    align(top)
    differed("negative", "positive")
    rod(d=6,h=2)
    align(top)
    <b>rotated(90*z, [0,1])</b>
    box([4,1,1], anchor=top, $class="negative");
}
</pre>

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/motor/7.png)

Round out the screw heads. We'll split the screw head into two cylinders of different size, then use `hulled("positive")` to take the hull on just the positive space. 

<pre>
box(42, $class="positive")
align(top)
{
    rod(d=22,h=10);

    translated(31*y, [-1,1]/2) 
    translated(31*x, [-1,1]/2) 
    rod(d=3,h=7)
    align(top)
    differed("negative", "positive")
    <b>
    hulled("positive")
    rod(d=6,h=1.5)
    align(top)
    rod(d=5,h=1)
    </b>
    align(top)
    rotated(90*z, [0,1])
    box([4,1,1], anchor=top, $class="negative");
}
</pre>

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/motor/8.png)

## Rotor

Still not enough detail? Let's flesh out the rotor. Shorten the cylinder we modeled for the gear clearance and add a 5mm rotor shaft. 

<pre>
box(42, $class="positive")
align(top)
{
    <b>rod(d=22,h=1)
    align(top)
    rod(d=5, h=20);
    </b>
    translated(31*y, [-1,1]/2) 
    translated(31*x, [-1,1]/2) 
    rod(d=3,h=7)
    align(top)
    differed("negative", "positive")
    hulled("positive")
    rod(d=6,h=1.5)
    align(top)
    rod(d=5,h=1)
    align(top)
    rotated(90*z, [0,1])
    box([4,1,1], anchor=top, $class="negative");
}
</pre>

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/motor/9.png)

Stick a gear on top.

<pre>
box(42, $class="positive")
align(top)
{
    rod(d=22,h=1)
    align(top)
    rod(d=5, h=20)
    align(top)
    <b>rod(d=15, h=8);
    </b>
    translated(31*y, [-1,1]/2) 
    translated(31*x, [-1,1]/2) 
    rod(d=3,h=7)
    align(top)
    differed("negative", "positive")
    hulled("positive")
    rod(d=6,h=1.5)
    align(top)
    rod(d=5,h=1)
    align(top)
    rotated(90*z, [0,1])
    box([4,1,1], anchor=top, $class="negative");
}
</pre>


![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/motor/10.png)

Drill a hole in the gear and slide the shaft through it

<pre>
box(42, $class="positive")
align(top)
{
    rod(d=22,h=1)
    align(top)
    rod(d=5, h=20)
    align(top)
    <b>translate(2*up)
    differed("negative", "positive")
    rod(d=15, h=8, anchor=$outward)
    rod(d=5, $class="negative");
    </b>
    translated(31*y, [-1,1]/2) 
    translated(31*x, [-1,1]/2) 
    rod(d=3,h=7)
    align(top)
    differed("negative", "positive")
    hulled("positive")
    rod(d=6,h=1.5)
    align(top)
    rod(d=5,h=1)
    align(top)
    rotated(90*z, [0,1])
    box([4,1,1], anchor=top, $class="negative");
}
</pre>

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/motor/11.png)

Now add some gear teeth and a belt catch

<pre>
box(42, $class="positive")
align(top)
{
    rod(d=22,h=1)
    align(top)
    rod(d=5, h=10)
    align(top)
    translate(2*up)
    differed("negative", "positive")
    rod(d=15, h=8, anchor=$outward){
        rod(d=5, $class="negative");
        <b>
        align(bottom)
        rod(d=17, h=1);
        
        rotated(360/20*z, [1:20])
        align(x)
        align(bottom)
        rod(d=1.75, anchor=$outward, $class="negative");
        </b>
    }
    
    translated(31*y, [-1,1]/2) 
    translated(31*x, [-1,1]/2) 
    rod(d=3,h=7)
    align(top)
    differed("negative", "positive")
    hulled("positive")
    rod(d=6,h=1.5)
    align(top)
    rod(d=5,h=1)
    align(top)
    rotated(90*z, [0,1])
    box([4,1,1], anchor=top, $class="negative");
}
</pre>

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/motor/12.png)

# Decorations

Some models have a shallow well around the rotor. Let's draw that!

<pre>
differed("negative", "positive")
box(42, $class="positive")
align(top)
{
    <b>rod(d=35,h=0.25, anchor=$outward, $class="negative")
    align(bottom)
    rod(d=22,h=2, anchor=$outward, $class="positive")</b>
    align(top)
    rod(d=5, h=10)
    align(top)
    translate(2*up)
    differed("negative", "positive")
    rod(d=15, h=8, anchor=$outward){
        rod(d=5, $class="negative");
    
        align(bottom)
        rod(d=17, h=1);
        
        rotated(360/20*z, [1:20])
        align(x)
        align(bottom)
        rod(d=1.75, anchor=$outward, $class="negative");
    }
    
    translated(31*y, [-1,1]/2) 
    translated(31*x, [-1,1]/2) 
    rod(d=3,h=7)
    align(top)
    differed("negative", "positive")
    hulled("positive")
    rod(d=6,h=1.5)
    align(top)
    rod(d=5,h=1)
    align(top)
    rotated(90*z, [0,1])
    box([4,1,1], anchor=top, $class="negative");
}
</pre>

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/motor/13.png)

Other models have a chamfer on their sides, so we'll add that too.

<pre>
differed("negative", "positive")
box(42, $class="positive"){
    <b>
    align([-y,y])
    align([-x,x])
    rotate(45*z)
    box([5,5,indeterminate], $class="negative", anchor=center)
    box([10,10,20], anchor=center);
    </b>
    align(top)
    {

        rod(d=35,h=0.25, anchor=$outward, $class="negative")
        align(bottom)
        rod(d=22,h=2, anchor=$outward, $class="positive")
        align(top)
        rod(d=5, h=10)
        align(top)
        translate(2*up)
        differed("negative", "positive")
        rod(d=15, h=8, anchor=$outward){
        rod(d=5, $class="negative");

        align(bottom)
        rod(d=17, h=1);

        rotated(360/20*z, [1:20])
        align(x)
        align(bottom)
        rod(d=1.75, anchor=$outward, $class="negative");
        }

        translated(31*y, [-1,1]/2) 
        translated(31*x, [-1,1]/2) 
        rod(d=3,h=7)
        align(top)
        differed("negative", "positive")
        hulled("positive")
        rod(d=6,h=1.5)
        align(top)
        rod(d=5,h=1)
        align(top)
        rotated(90*z, [0,1])
        box([4,1,1], anchor=top, $class="negative");
    }
}
</pre>

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/demos/motor/14.png)

And there we have it - a finely detailed motor in under 50 lines of code.

Oh, you want more? Why not [[make a motor mount|Motor Mount]]?