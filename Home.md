# Javascript and WebGL implementation of metaballs

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/200%20objects%20gpu.png?raw=true)

# Brief description
Metaballs (not meatballs unfortunately) are n-dimensional isosurfaces that are usually used in computer graphics to simulate organic looking shapes.

The core property of metaballs is the fact that when in proximity, they merge, similar to fluids, which is yet another application of them.

The main idea behind how they are simulated is fairly simple, the volume of the shape is defined by the sum of the distance between the virtual points which constitute the origin point of one metaball, if said sum is bigger than a predefined threshold, we know that the calculated point is inside the ball.

The processing time for this set of isosurfaces is defined by several factors, but the most major 2 are: 
* simulation resolution
* number of computed objects.


The following prototype is built using Typescript and the P5js framework, together with some great features of ES6.


**Evaluation proposal:** Performance comparison (tested with different simulation resolution and object quantity) between CPU and GPU calculation of metaballs or other simple isosurfaces using JavaScript and WebGL.

**Relevance:** Metaballs are used in a large array of fields, but if it were to talk about the field of game development, they are incredibly useful when simulating realtime liquids, in combination with some other algorithms such as Boids and some classical mechanics as can be seen in the articles below

* https://gamedevelopment.tutsplus.com/tutorials/make-a-splash-with-dynamic-2d-water-effects--gamedev-236
* https://www.gamedev.net/articles/programming/graphics/exploring-metaballs-and-isosurfaces-in-2d-r2556/





# Comparing different resolutions on the CPU implementation

For this test, simulation resolutions from 14 x 9 up to 720 x 480 were tested to see how much the performance would be affected. 

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/resolutionCPU.png?raw=true)

## **Analysis**
The tests were conducted using 100 simulated objects.

As can be seen above, after a certain threshold the framerate drops substantially as the number of calculations per frame increase exponentially.

The framerate is unfortunately capped at 60 frames by the browser, so the only way to see substantial changes in the data is to increase the strain (namely the number of objects being simulated) on the system to an extend to which it may not be practical in a real world web based example.

It can be seen however that the highest resolution possible is desirable, and as such different techniques can be used

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/34x22.png?raw=true)

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/60x40.png?raw=true)

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/90x60.png?raw=true)

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/180x120.png?raw=true)

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/360x240.png?raw=true)
