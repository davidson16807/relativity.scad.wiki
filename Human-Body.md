In this tutorial we will show you how to model the human body. This is an ongoing project so make sure to check back for updates.

![](http://thingiverse-production-new.s3.amazonaws.com/renders/40/ce/9e/36/03/Screenshot_2015-03-09_22.41.58_preview_featured.jpg)

We're striving for realism, here - this is not meant to be a mannequin or cartoon character. We will attempt to maintain correct body proportions using a method that's common to classical figure drawing. Bone, muscle, and cartilage will all be present. If you have any experience in figure drawing, your input is welcome. Feel free to edit this document or submit a pull request with your changes to the body.scad script.

Also please note this is a project that is meant to push the limits of OpenSCAD. As of 3/10/2015, rendering a model of the full body takes over 2 minutes on my machine. This is done on an overclocked liquid cooled CPU. If you wish to follow along, it is *highly* recommended you do so by rendering one small region of the body at a time. As you will see, relativity.scad makes this rather easy with some help from the [[attach()|CSG-operations#attach]] module. It is also recommended you use a stable release of OpenSCAD - I've tried this on development builds but have gotten  mixed results. 

With that out of the way, let's begin. First we'll introduce you to the method of drawing we'll be using. We'll model the skeleton over several iterations of increasing complexity. This skeleton will provides us with a framework for modeling the rest of the body. We'll add attachment points to the skeleton, and the hull of these points will render the muscle. Then using the muscle, we can perform another set of hull operations in order to render the skin.

## Methodology

Artists have tried for millennia to model the human body, with varying degrees of success. The Egyptians, for instance, had a pretty well established method that involved drawing a number of dots on a 2d grid. You'd connect the dots and get a human:


Artists have a name for such a well established method of drawing. It's called a *cannon of proportion*. You might already be familiar with one such cannon used by the Romans. It was codified by a person named Vitruvius, then popularized by Leonardo Da Vinci in his famous drawing, *The Vitruvian Man*:

![](http://upload.wikimedia.org/wikipedia/commons/thumb/2/22/Da_Vinci_Vitruve_Luc_Viatour.jpg/300px-Da_Vinci_Vitruve_Luc_Viatour.jpg)

Here's what Vitruvius had to say about the method:

>For the human body is so designed by nature that the face, from the chin to the top of the forehead and the lowest roots of the hair, is a tenth part of the whole height; the open hand from the wrist to the tip of the middle finger is just the same; the head from the chin to the crown is an eighth, and with the neck and shoulder from the top of the breast to the lowest roots of the hair is a sixth; from the middle of the breast to the summit of the crown is a fourth... The length of the foot is one sixth of the height of the body; of the forearm, one fourth; and the breadth of the breast is also one fourth. The other members, too, have their own symmetrical proportions, and it was by employing them that the famous painters and sculptors of antiquity attained to great and endless renown.

As you can see, a lot of it has to do with how the size of major body parts compare with overall height. Put another way, it's how the size of body parts compare with one another. The head, for instance, is a unit of measure around which we can measure things like the distance between the chin and the chest. This is a practice that continues today, in modern figure drawing. 

There's just one problem with this sort of approach. Vitruvius only discusses the size of the body in two dimensions. He might say a certain part is so tall or so wide, but he only rarely mentions depth. Other more recent cannons (the one by Ruebens, for instance) do much the same. A lot of this has to do with the fact artists are concerned with modeling only two dimensions. It's true a good artist should be able to draw a figure at any angle and for that there are certain rules, but the artist has the privilege of falling back on intuition when nothing is offered by the canon. We, however, don't have that privilege. OpenSCAD needs to know exactly how deep we want these objects to be, and we want to base our numbers on sound judgement. 

## Skeleton

## Muscle

## Skin