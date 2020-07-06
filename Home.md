# Javascript and WebGL implementation of metaballs

![](https://github.com/Bugulet/TTT-redo/blob/master/ttt-photos/200%20objects%20gpu.png?raw=true)

# Brief description
Metaballs (not meatballs unfortunately) are n-dimensional isosurfaces that are usually used in computer graphics to simulate organic looking shapes.

The core property of metaballs is the fact that when in proximity, they merge, similar to fluids, which is yet another application of them.

The main idea behind how they are simulated is fairly simple, the volume of the shape is defined by the sum of the distance between the virtual points which constitute the origin point of one metaball, if said sum is bigger than a predefined threshold, we know that the calculated point is inside the ball.
