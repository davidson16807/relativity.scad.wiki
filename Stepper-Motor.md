##Stepper Motor Demo

In this tutorial, we'll model a [NEMA 17 stepper motor](http://reprap.org/wiki/NEMA_Motor). The Nema motor is a de facto standard for the reprap project and modeling it is a first step towards designing your own printer parts. 

So let's start with the specs:

![](http://reprap.org/mediawiki/images/thumb/7/70/Step_motor_nema_17_stepper_motor.jpg/450px-Step_motor_nema_17_stepper_motor.jpg)

We need a box that's 42mm x 42mm in size.

	box([42,42,42], anchor=[0,0,-1]);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/motor1.png)

Stack on top of that a clearance for gears that's 22mm in diameter and set it to whatever height sounds reasonable.

	box(42)
	align(top)
	rod(d=22,h=10);

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/motor2.png)

Now the screws. Screws are set 31mm apart, so position a rod at half this distance from the center along the x and y axes.

	box(42)
	align(top)
	{
		rod(d=22,h=10);
		
		translate([15.5,15.5,0]) 
		rod(d=3,h=7);
	}

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/motor3.png)

We'll mirror these across x and y to complete the set. 

	box(42)
	align(top)
	{
		rod(d=22,h=10);
		
		mirrored([1,0,0])
		mirrored([0,1,0])
		translate([15.5,15.5,0]) 
		rod(d=3,h=7);
	}

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/motor4.png)

We now have a pretty functional model for most practical purposes. Well, that was easy. Feels like this tutorial should have gone on longer. For the hell of it, let's add some caps to our screws.

	box(42)
	align(top)
	{
		rod(d=22,h=10);
		
		mirrored([1,0,0])
		mirrored([0,1,0])
		translate([15.5,15.5,0]) 
		rod(d=3,h=7)
			align([0,0,1])
			rod(d=6,h=2);
	}

![](https://raw.githubusercontent.com/davidson16807/relativity.scad/master/images/motor5.png)

Since we plan to use this motor in other projects, it's also a good idea to wrap this in a module for easy reuse. We'll abstract away the few values that aren't hard set by the specifications. Also note were we put `children()` - this will allow us to position things relative to the motor in a manner that makes the most sense to us.

	module motor(gear_height=10, screw_length=7, 
		anchor=bottom){
		box(42, anchor=anchor)
		{
			children();
	
			align(top)
			{
				rod(d=22,h=gear_height);
				
				mirrored([1,0,0])
				mirrored([0,1,0])
				translate([15.5,15.5,0]) 
				rod(d=3,h=screw_length)
					align([0,0,1])
					rod(d=6,h=2);
			}
		}
	}
