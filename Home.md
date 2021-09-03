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

# [CPU implementation](https://bugulet.com/schoolProjects/TTT/CPUmetaballs/index.html)
# [GPU implementation](https://bugulet.com/schoolProjects/TTT/GPUmetaballs/index.html)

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


# Comparing different number of objects on the CPU implementation

Tests will be conducted to see the performance impact of different number of objects compared to the different resolution test.

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/metaballnumberCPU.png?raw=true)

## **Analysis**
The current tests are consistent with the resolution ones, as we can see a hard decline in from the 60x40 resolution onwards.
The reason for this is not the lack of computational power, but the way that JavaScript operates.
JavaScript is a single threaded language, that albeit, with the optimizations of the V8 engine is pretty fast, it can not compare with more low level languages that give more control to the programmer, as such, a CPU implementation of metaballs with high enough resolution using JavaScript can not be achieved without big performance costs, unless some other algorithms are involved.

# Visual fidelity with different resolutions

As can be seen in the images below, we have to strive for bigger and better resolutions for our simulation, but unfortunately this cannot be achieved without using some optimization

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/34x22.png?raw=true)

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/60x40.png?raw=true)

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/90x60.png?raw=true)

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/180x120.png?raw=true)

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/360x240.png?raw=true)

# Performance improvements on the CPU implementation

One of the most used combination of algorithms when we are talking about generating geometry from voxel (or in our case pixel) data is the use of marching squares and linear interpolation

[This article](http://jamie-wong.com/2014/08/19/metaballs-and-marching-squares/) talks about the aforementioned algorithms in great detail, and can be used to fake a pixel perfect metaball simulation without great performance costs.

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/marchingSquares.png?raw=true)

The first step of marching squares is crucial, although not very impressive at first glance, as just like the author suggests, we have only traded our 90-degree corners for some 45-degrees ones.

What brings the point across however is the use of linear interpolation between the vertices which gives a much better simulation.

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/interpolation.png?raw=true)

This is great news, it means that we can simulate realistic looking isosurfaces without much hassle and computational overhead, but unfortunately…this is still CPU side.

As stated previously, JavaScript is a single threaded language, and as such, in a game development context, we can not afford our game loop to lag behind just for a liquid simulation, instead, we can use something that was made specifically for computing the very parallelized data that the algorithm boils down to.

That something is our graphics processing unit, which sat idly until now waiting for JavaScript to run.


# GPU vs CPU implementation

The base of the algorithm stays the same, we simply compute a sum of the distances from our current position to all the other metaballs, what changes however is the fact that we have to generalize more in order to be able to compute the metaballs using a fragment shader.

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/GPU%20vs%20CPU.png?raw=true)

As can be seen, we no longer have a double for loop on our CPUs hands, and instead just tell each fragment to compute the sum (and some other fancy demonstrational gizmos).

But how does the performance fare against our single core implementation?

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/GPU%20frames.png?raw=true)

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/200%20objects%20gpu.png?raw=true)

As can be seen the shader fared quite well, breaking a sweat only because the limit of 1024 uniforms would eventually be broken, but there are ways around that.

This performance is achieved with full per pixel calculation of the metaball volume, and it can still be greatly improved.

The biggest killer of performance in our code is not necessarily the amount of summation we are doing, but the fact that we must use an inverse proportion for the distance, which translate to a very slow division.

There are ways to circumvent this using some very useful polynomials, but when it comes to a web-based implementation for a JavaScript game, this performance is more than enough, even on mobile.

