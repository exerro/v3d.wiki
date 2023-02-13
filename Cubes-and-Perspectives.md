
# *WARNING:* This guide is outdated and no longer applies!

This guide covers using more complex geometry and multiple camera angles.

The goal is to create a multi-coloured cube which we pan around dynamically.

# Setup

We'll start with some code to do the basics of rendering, as shown in the previous tutorial.

```lua
local v3d = require '/v3d'

local framebuffer = v3d.create_framebuffer_subpixel(term.getSize())
local camera = v3d.create_camera()
local pipeline = v3d.create_pipeline()
local geometry_list = {} -- this will store our cube later

-- TODO: create a cube and add it to geometry_list

while true do -- we want to run this in a loop so we can see the camera rotating dynamically

    -- TODO: update the camera to simulate panning around

    framebuffer:clear(colours.white)
    pipeline:render_geometry(geometry_list, framebuffer, camera)
    framebuffer:blit_subpixel(term)
    sleep(0.05)
end
```

# Create a cube

To create the multi-coloured cube, we'll use a built in utility function called [`create_debug_cube`](https://github.com/exerro/v3d/wiki/API-Reference#v3dcreate_debug_cube). This returns a `V3DGeometry` instance with UVs and colour. Note, we don't use the UVs yet.

```lua
geometry_list[1] = v3d.create_debug_cube()
```

## Second cube

To better illustrate that it's the camera rotating around the cube, rather than the cube rotating, we'll add a second cube further to the left.

```lua
geometry_list[2] = v3d.create_debug_cube(-1, 0, 0, 0.5)
```

## Let's show it

If we were to run our application at this point, we'd not see anything. This is because the camera is inside the first cube. By default, "back-face culling" is turned on, so the rasterizer won't draw any triangles that are facing away from us. Since we're inside the cube, all its triangles are facing away from us, and nothing is drawn.

To fix this, let's move the camera further back by increasing it's Z value. This will move us outside the cube, and far-enough away that we can see the second one too.

```lua
camera.z = 2
```

![image](https://user-images.githubusercontent.com/2530315/215272333-6517dc7a-7473-4b0e-8223-04b041bd21b1.png)

# Rotate the camera

We want the camera to rotate by a fixed amount every frame. To do this, we'll add to its `yRotation` value.

```lua
    camera.yRotation = camera.yRotation + 0.04
```

However, since we're not moving the camera, it will very quickly be looking away from the cubes, and we won't be able to see anything.

## Move the camera

Let's say we always want to be looking at the centre. To do this, we can use some trigonometry to work out the X and Z values for the camera position.

```lua
    local s = math.sin(camera.yRotation)
    local c = math.cos(camera.yRotation)
    local distance = 2

    camera.x = s * distance
    camera.z = c * distance
```

We can also remove the `camera.z = 2` line because we're updating it every frame now.

# Conclusion

To summarise everything from this guide, we've...

* Created the framebuffer, camera, and pipeline
* Created two cubes using `create_debug_cube`
* Ran a loop, drawing the cubes and presenting to the screen
* Updated the camera position and direction in that loop

```lua
local v3d = require '/v3d'

local framebuffer = v3d.create_framebuffer_subpixel(term.getSize())
local camera = v3d.create_camera()
local pipeline = v3d.create_pipeline()
local geometry_list = {}

-- Create two cubes, one large central one, and a smaller one to the side.
geometry_list[1] = v3d.create_debug_cube()
geometry_list[2] = v3d.create_debug_cube(-2, 0, 0, 0.5)

while true do
    -- Rotate the camera every frame.
    camera.yRotation = camera.yRotation + 0.04

    -- Position the camera every frame so it's looking at the centre.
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

![Video of two coloured cubes rotating](https://user-images.githubusercontent.com/2530315/215272815-d5c5e945-a901-4cd9-805f-6c3ca12229bd.gif)

You can see the code for this guide in the [examples/ folder](https://github.com/exerro/v3d/blob/main/examples/cubes_and_perspectives.lua)

# Exercise

Instead of having the camera rotate and move by itself, try using your keyboard to control the camera. For example, when the left arrow is pressed, add a small value to the camera's Y rotation.

# [Next steps: Depth Testing and Face Culling](https://github.com/exerro/v3d/wiki/Depth-Testing-and-Face-Culling)
