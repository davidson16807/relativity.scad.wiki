In this tutorial we will show you how to model the human body. This is an ongoing project so make sure to check back for updates.

![](http://thingiverse-production-new.s3.amazonaws.com/renders/40/ce/9e/36/03/Screenshot_2015-03-09_22.41.58_preview_featured.jpg)

We're striving for realism, here - this is not meant to be a mannequin or cartoon character. We will attempt to maintain correct body proportions using a method that's common to classical figure drawing. Bone, muscle, and cartilage will all be present. If you have any experience in figure drawing, your input is welcome. Feel free to edit this document or submit a pull request with your changes to the body.scad script.

Also please note this is a project that is meant to push the limits of OpenSCAD. As of 3/10/2015, rendering a model of the full body takes over 2 minutes on my machine. This is done on an overclocked liquid cooled CPU. If you wish to follow along, it is *highly* recommended you do so by rendering one small region of the body at a time. As you will see, relativity.scad makes this rather easy with some help from the [[attach()|CSG-operations#attach]] module. It is also recommended you use a stable release of OpenSCAD - I've tried this on development builds but have gotten  mixed results. 

With that out of the way, let's begin. First we'll introduce you to the method of drawing we'll be using. We'll model the skeleton over several iterations of increasing complexity. This skeleton will provides us with a framework for modeling the rest of the body. We'll add attachment points to the skeleton, and the hull of these points will render the muscle. Then using the muscle, we can perform another set of hull operations in order to render the skin.

## Methodology

Artists have tried for millennia to model the human body, with varying degrees of success. The Egyptians, for instance, had a well established method that involved drawing a number of dots on a 2d grid and connecting them:


Artists have a name for such a well established method of drawing. It's called a *cannon of proportion*. Maybe the most famous cannon of proportions was devised by this guy named Vitruvius. You might know about this cannon thanks to Leonardo DaVinci and his work, *The Vitruvian Man*:  

## Skeleton

## Muscle

## Skin