
# *WARNING:* This guide is outdated and no longer applies!

This guide covers using textures to get more detail in your scenes, including how we rely on "perspective correct UV interpolation".

# Overview

First, let's talk about the kinds of situations we'd want textures in, then how they work with V3D.

We're going to see how a Minecraft-like game would work. On my laptop, V3D can render about 10k polygons at 20 fps. We know a cube is 12 polygons by default, but that's for a single colour per face. To get the same 16x16 resolution that minecraft has, we'd need `12*16*16` = 3072 triangles per cube, which would only let us render 3 cubes at 20 fps. Not the most fun experience...

So, is there a way to get 20 fps, with 16x16 textures, while also supporting lots of cubes?

Unsurprisingly, textures are the way forward. Textures let us give extra detail to the triangles we draw by using an image as a reference. Each corner of the triangle is given "UV coordinates" which point to a pixel in the image. These are between 0 and 1, where (0, 0) refers to the top left of the image, and (1, 1) refers to the bottom right. When drawing the triangle, V3D interpolates the UV value, essentially scanning across the pixels in the image while drawing the triangle in 3D.

# Visualising UVs

To understand how UV interpolation works, we can visualise the UV values.

We're going to draw a square in the middle of the screen, then use a custom palette and fragment shader to show the UVs. We'll leave a gap in between the triangles, so there'll be a black band between them. The code for this is in [`examples/`](https://github.com/exerro/v3d/blob/main/examples/uvs.lua)

![Image showing UVs with the top right corner blue and bottom left green](https://user-images.githubusercontent.com/2530315/215606270-9e8d16d8-10d3-4998-8471-d6e00d0209ad.png)

The top left of the quad is all black, meaning U=0 and V=0. For the rest of the pixels, the red component of the colour equals U, so it gets red further to the right of the quad, and the green component equals V, so it gets green further down the quad. At the bottom right, we see yellow, meaning U and V are both 1.

You can see the code for this in the [examples/ folder](https://github.com/exerro/v3d/blob/main/examples/uvs.lua)

## Cube UVs

The default cube that's created using `create_debug_cube` includes UV values, so we can use that to draw something. Let's put a circle on each face of a cube. We'll modify the fragment shader example code to end up with this:

```lua
local v3d = require '/v3d'

local framebuffer = v3d.create_framebuffer_subpixel(term.getSize())
local camera = v3d.create_camera()
local pipeline = v3d.create_pipeline {
    cull_face = false,
    -- instruct V3D to interpolate the UV values
    -- without this, they will always equal 0
    interpolate_uvs = true,
    fragment_shader = function(uniforms, u, v)
        if (u - 0.5) ^ 2 + (v - 0.5) ^ 2 > 0.25 then
            -- here, we're not inside the circle, so discard the pixel
            return nil
        end

        return 2 ^ (1 + math.floor(uniforms.u_faceID / 2 + 0.5))
    end,
}
local geometry_list = {}
geometry_list[1] = v3d.create_debug_cube()

while true do
    camera.yRotation = camera.yRotation + 0.04
    local s = math.sin(camera.yRotation)
    local c = math.cos(camera.yRotation)
    local distance = 2
    camera.x = s * distance
    camera.z = c * distance
    framebuffer:clear(colours.white)
    pipeline:render_geometry(geometry_list, framebuffer, camera)
    framebuffer:blit_subpixel(term)
    sleep(0.05)
end
```

First, we pass `interpolate_uvs = true` to the pipeline options. By default, V3D doesn't interpolate UV values to preserve performance. We have to explicitly tell it to interpolate them if we want to use UVs and textures.

Next, we use a fragment shader that uses the UV coordinates to work out if each pixel is within a circle originating at the centre of the face. The UV coordinates are passed as extra parameters after the uniform variables. If the pixel we're drawing is outside the circle, we discard the pixel. Otherwise, we calculate a colour for the face.

Finally, we've removed the 2nd cube. The result?

![Video of rotating cube with a circle of each face and transparent corners](https://user-images.githubusercontent.com/2530315/215609217-6b053938-3308-4993-8528-442dd898df3f.gif)

We can invert this too, so the cube has a hole in the centre of each face. It's good to experiment. Here, I've changed the `if` statement in the fragment shader to this: `if (u - 0.5) ^ 2 + (v - 0.5) ^ 2 < 0.16 then`, leading to the following rendering.

![Video of rotating cube with holes cut into centre of faces](https://user-images.githubusercontent.com/2530315/215609702-7dd4dd58-00ef-43e9-b1ff-9e77fb51ee98.gif)

Changing the formula to `if math.sqrt((u - 0.3) ^ 2 + (v - 0.3) ^ 2) % 0.2 < 0.1 then` results in the following rendering.

![Video of rotating cube with multiple concentric circles on each face](https://user-images.githubusercontent.com/2530315/215610373-d30fd7c6-580e-4972-8616-e8b68c85a2cc.gif)

As you can see, UVs by themselves are quite powerful in letting us create pretty visuals on faces.

You can see the code for this in the [examples/ folder](https://github.com/exerro/v3d/blob/main/examples/uvs_circle_cube.lua)

## Animated graphics

We can also use uniform values to animate graphics. For example, if we pass in a `t` value, we can move the centre and radius of the circles over time. Updating `t` every frame so it matches real-world time will let us animate the circles.

![Video of rotating cube with animated concentric circles on each face](https://user-images.githubusercontent.com/2530315/215619996-90d9fcff-edac-4ad8-99b7-4f2b3b7bc32b.gif)

You can see the code for this in the [examples/ folder](https://github.com/exerro/v3d/blob/main/examples/uvs_circle_cube_animated.lua)

# Using textures

Everything so far has been programmatically generating the pixel data. What if we want to draw what's on the face ahead-of-time instead? We can start with a basic program drawing a red cube using a fragment shader.

```lua
local v3d = require '/v3d'

local framebuffer = v3d.create_framebuffer_subpixel(term.getSize())
local camera = v3d.create_camera()
local pipeline = v3d.create_pipeline {
    interpolate_uvs = true, -- we're still interpolating UVs
    fragment_shader = function() return colours.red end,
}
local geometry_list = {}
geometry_list[1] = v3d.create_debug_cube()

while true do
	camera.yRotation = camera.yRotation + 0.04
	local s = math.sin(camera.yRotation)
	local c = math.cos(camera.yRotation)
	local distance = 2
	camera.x = s * distance
	camera.z = c * distance
	framebuffer:clear(colours.white)
	pipeline:render_geometry(geometry_list, framebuffer, camera)
	framebuffer:blit_subpixel(term)
	sleep(0.05)
end
```

I'll use the following `example.nfp` content as a texture.

```
dddddddddddddddd
d5d55d5dd5d55d5d
5d55d5d5d55d55d5
87c887c887c7c878
c878c87c7c88787c
7c8c77c87887cc87
87c7c878878c87c8
c7c87c78cc7c878c
878c87c7c87887c8
c8c77c87878cc87c
7c78c78878c87c88
77cc7c78cc7c8787
878787c7c87887c8
c8887c87887cc87c
7c7c87887cc87c88
8c7c87c887c7c878
```

In paint, it looks like this

![Screenshot of the paint program loading the image written above](https://user-images.githubusercontent.com/2530315/215615161-45e59edf-066c-4fd4-b51c-b947d9ec234a.png)

To load the image, we can use `paintutils.loadImage`.

```lua
local image = paintutils.loadImage 'example.nfp'
```

Next, we want to tell the pipeline to use that image as a texture. This is done by setting the fragment shader to something that reads from the texture using UV coordinates. For convenience, V3D provides a function that returns a fragment shader which does that, called `create_texture_sampler`.

```lua
local pipeline = v3d.create_pipeline {
    interpolate_uvs = true, -- we're still interpolating UVs
    fragment_shader = v3d.create_texture_sampler(),
}
```

After that, we need to tell the fragment shader which image to draw, and how big it is. We use uniform variables for this. By default, we use `u_texture`, `u_texture_width`, and `u_texture_height`.

```lua
pipeline:set_uniform('u_texture', image)
pipeline:set_uniform('u_texture_width', #image[1])
pipeline:set_uniform('u_texture_height', #image)
```

If we run this code, we should see a cube like this:

![Image of cube with texture representing dirt, with wrong palette colours](https://user-images.githubusercontent.com/2530315/215616174-a733ec4e-7deb-4ec3-8ede-eac83c10dcd4.png)

However, we can do a bit better with the colours by providing some different palette colours for the greys.

First, we set the colours:

```lua
term.setPaletteColour(colours.lightGrey, 0.4, 0.3, 0.2)
term.setPaletteColour(colours.grey, 0.4, 0.33, 0.24)
```

At the end, we reset them:

```lua
term.setPaletteColour(colours.lightGrey, term.nativePaletteColour(colours.lightGrey))
term.setPaletteColour(colours.grey, term.nativePaletteColour(colours.grey))
```

And finally, we wrap our loop in a `pcall`:

```lua
pcall(function()
	while true do
		-- ...
	end
end)
```

![Image of cube with texture representing dirt](https://user-images.githubusercontent.com/2530315/215614983-82a5e100-fcc3-4240-b417-e0a2c03943fa.png)

You can see the code for this in the [examples/ folder](https://github.com/exerro/v3d/blob/main/examples/uvs_textures.lua)

## A note on transparent textures

V3D supports transparent textures out-of-the-box.

To illustrate this, use the following image content in `transparent_example.nfp`:

```
8888888888888888
8              8
8            8 8
8           8  8
8          8   8
8              8
8              8
8              8
8              8
8              8
8              8
8   8          8
8  8           8
8 8            8
8              8
8888888888888888
```

When face culling is disabled, you'll see the following:

![Image of cube with Minecraft-like partially transparent glass texture](https://user-images.githubusercontent.com/2530315/215619317-fe544f07-9d67-4040-93bf-9ebd9ad0c8ba.png)

You can see the code for this in the [examples/ folder](https://github.com/exerro/v3d/blob/main/examples/uvs_textures_transparent.lua)

# Exercise

Try using your own images with different sizes, and your own fragment shaders using UVs to achieve weird effects.

# [Next steps: Debugging](https://github.com/exerro/v3d/wiki/Debugging)
