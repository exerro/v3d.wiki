
# General 3D rendering

It's good to be aware of some general concepts related to 3D rendering. This is not specifically related to V3D, and you can skim over it if you like.

## Shapes

We typically represent 3D shapes as a collection of triangles. At a minimum, these triangles are each composed of 3 vertices with an X, Y, and Z value.

You'll see triangles referred to as polygons (polys) at times, but typically polygons with 3D rendering libraries are just triangles.

## Z divide

To be able to draw 3D things in 2D, we need to ["project"](https://en.wikipedia.org/wiki/3D_projection) them. There are an infinite number of ways to do this, but we typically use perspective projection for 3D rendering, which takes the X and Y values and divides them by the Z value. This is sometimes referred to as a "Z divide", and it's what major libraries like OpenGL and Vulkan use ([kinda](https://www.learnopengles.com/tag/perspective-divide/)).

## Cameras

You might have noted that simply taking the X and Y and dividing by Z isn't very useful. How do we move around? The trick commonly used in raster based graphics engines is, instead of moving "our view" around (this is complicated and significantly slower than a simple Z divide), we move the entire world around _us_. To turn to the right, we rotate the entire world to the left. To move upwards, we move the entire world downwards. It's a nice little hack that keeps our programs fast, and works exactly the same since we only care about objects' relative position to us.

In short terms, to move around the world, we apply the inverse of that motion to the entire world around us instead.

## Framebuffers

It's extremely rare to draw straight to the screen, including with libraries like OpenGL. Instead, we draw to a temporary buffer called a "frame buffer", which, as the name suggests, buffers our video frames. Once we've finished drawing to the framebuffer, we quickly draw the framebuffer to the screen.

## UVs and textures

Quite a lot of the time, we want textures to add extra detail to our scenes. Textures are essentially pictures applied to the surface of triangles we're drawing. You could just draw more triangles (2 per pixel in the image), but this quickly gets out of control with large images.

The challenge is to work out which pixel(s) in the image we want to use for a pixel we're drawing on the screen. It's hard/impossible to turn our 2D screen position back into something in 3D and then work out a 2D position in the texture from that. Instead, we add some extra information to our triangle vertices: UV coordinates. This is two numbers between 0 and 1 that represent a point in our texture: (0, 0) is top left, (1, 0) is top right, (0, 1) is bottom left, and variations of those move linearly across the texture. When we do the Z divide for our X and Y, we do something similar with the U and V. This lets us calculate the U and V values for every pixel we draw to the screen, which we can then use to look up a pixel in the texture.
