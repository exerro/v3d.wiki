
This guide covers using more complex geometry and transforms.

The goal is to create a multi-coloured cube which spins on the spot.

# Setup

We'll start with some code to do the basics of rendering, as shown in the previous tutorial.

```lua
local v3d = require '/v3d'

local framebuffer = v3d.create_framebuffer_subpixel(term.getSize())
local transform = v3d.identity()
local pipeline = v3d.create_pipeline {
    layout = v3d.DEFAULT_LAYOUT,
    colour_attribute = 'colour',
}

local geometry = error 'TODO' -- TODO: create a cube

while true do -- we want to run this in a loop so we can see the cube rotating

    -- TODO: update the transform to simulate spinning

    framebuffer:clear(colours.white)
    pipeline:render_geometry(geometry, framebuffer, transform)
    framebuffer:blit_term_subpixel(term)
    sleep(0.05)
end
```

# Create a cube

To create the multi-coloured cube, we'll use a built in utility function called [`create_debug_cube`](https://github.com/exerro/v3d/wiki/API-Reference#v3dcreate_debug_cube). This returns a `V3DGeometryBuilder` instance which we can build.

```lua
local geometry = v3d.create_debug_cube():build()
```

## Update pipeline layout

The `create_debug_cube` function returns geometry with a different layout: [`v3d.DEBUG_CUBE_LAYOUT`](https://github.com/exerro/v3d/wiki/API-Reference#v3ddebug_cube_layout). This is because the cube contains a bunch of other information like UV values, face normals, face indices, and more.

When we build it, the `V3DGeometry` will contain all this information mixed in with the position and colour that we care about. If we give this to a pipeline with the `v3d.DEFAULT_LAYOUT`, it'll get confused and either crash or draw something incorrect. We'll cover different ways of handling this in later guides, but for now we'll update the pipeline layout to match.

```lua
local pipeline = v3d.create_pipeline {
    layout = v3d.DEBUG_CUBE_LAYOUT,
    colour_attribute = 'colour',
}
```

## Let's show it

If we were to run our application at this point, we'd not see anything. This is because we're essentially "inside" the cube at (0, 0, 0), so every side of the cube is facing away from us and V3D is choosing not to draw them.

To fix this, let's transform the cube in the Z direction by starting out with a different `transform`:

```lua
local transform = v3d.translate(0, 0, -2)
```

Moving the cube negative in the Z direction moves it further away from us.

![Picture of front cube face](https://user-images.githubusercontent.com/2530315/218882723-c3612595-aa19-46c7-b358-36fcb13dfa94.png)

# Rotate the cube

We want the cube to rotate by a fixed amount every frame. To do this, we'll update the transform every frame to rotate it in the Y axis. We can combine transforms with the `*` operator. If we have two transforms `A` and `B`, `A * B` will give us a transform that does `B` first and then `A` afterwards.
For us, we want to rotate the cube a bit more first every frame, then do the transform from the previous frame. This will look like `new_transform = old_transform * rotation_transform`.

```lua
while true do
    transform = transform * v3d.rotate(0, 0.05, 0)

    -- ...
```

![Video of rotating cube](https://user-images.githubusercontent.com/2530315/218883199-3aa2228d-e7a6-4a07-b7b5-ef7e8daecd01.gif)

One thing we might want to do is use the `v3d.camera()` transform, which lets us provide a position, rotation, and FOV for an imaginary camera. It actually just creates a normal transform for us using translation, rotation, and scaling, but it'll make things look a bit nicer. We want our imaginary camera to be at `(0, 0, 2)`, so we use this instead of the simple translation:

```lua
local transform = v3d.camera(0, 0, 2)
```

Here's the full code:

```lua
local v3d = require '/v3d'

local framebuffer = v3d.create_framebuffer_subpixel(term.getSize())
local transform = v3d.camera(0, 0, 2)
local pipeline = v3d.create_pipeline {
    layout = v3d.DEBUG_CUBE_LAYOUT,
    colour_attribute = 'colour',
}

local geometry = v3d.create_debug_cube():build()

while true do
    transform = transform * v3d.rotate(0, 0.05, 0)

    framebuffer:clear(colours.white)
    pipeline:render_geometry(geometry, framebuffer, transform)
    framebuffer:blit_term_subpixel(term)
    sleep(0.05)
end
```

# Exercises

All we're doing is rotating the cube. Try playing with the transform. Here's some ideas for what you can put in the loop:

* `transform = transform * v3d.rotate(0.05, 0.1, 0.2)` - spinning in many directions
* `transform = v3d.rotate(0, 0.1, 0) * transform` - spinning around us
* `transform = transform * v3d.rotate(0, 0.05, 0) * v3d.scale(0.99, 1, 1)` - rotating and getting thinner

# [Next steps: Depth Testing and Face Culling](https://github.com/exerro/v3d/wiki/Depth-Testing-and-Face-Culling)
