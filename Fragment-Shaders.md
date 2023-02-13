
# *WARNING:* This guide is outdated and no longer applies!

This guide covers using fragment shaders to customise how pixels are drawn.

# Setup

Similar to the last guide, we'll start with two cubes with the camera rotating about them.

```lua
local v3d = require '/v3d'

local framebuffer = v3d.create_framebuffer_subpixel(term.getSize())
local camera = v3d.create_camera()
local pipeline = v3d.create_pipeline {
    -- TODO: we'll edit this later
}
local geometry_list = {}
geometry_list[1] = v3d.create_debug_cube()
geometry_list[2] = v3d.create_debug_cube(-2, 0, 0, 0.5)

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

# Using a fragment shader

Next, we'll add a `fragment_shader` to our pipeline options.

A fragment shader is a function that's called for every single pixel that gets drawn. Whatever colour it returns is used for the colour of the pixel that's drawn, overriding any colours defined by the geometry.

```lua
local pipeline = v3d.create_pipeline {
    fragment_shader = function()
        return colours.green
    end,
}
```

![Video of two green cubes rotating](https://user-images.githubusercontent.com/2530315/215549951-137e1543-ffd4-45d9-852d-76b74fb6fe5c.gif)

As you can see, since our fragment shader returns green, every pixel that's drawn in both cubes is green.

# Uniform values

A "uniform" value is a value which stays the same over every pixel of a face, or even all the geometry we're drawing. We can access these values from the fragment shader by giving it a parameter.

```lua
local pipeline = v3d.create_pipeline {
    fragment_shader = function(uniforms)
        return uniforms.my_custom_colour
    end,
}
```

While there are some built-in uniform variables that we don't assign ourselves, the main purpose of uniform variables is to let us pass values into the fragment shader. To do this, we set the value using the pipeline.

```lua
pipeline:set_uniform('my_custom_colour', colours.purple)
```

![Video of two purple cubes rotating](https://user-images.githubusercontent.com/2530315/215550896-ae546d0d-5a72-41e8-9de7-5eac045fffdf.gif)

## Built-in uniforms

There are some built in values that fragment shaders can access as uniforms.

### `u_instanceID`

This is the index of the geometry instance within the list of geometry we passed to `render_geometry`. We can change our code in the fragment shader to highlight this.

```lua
local pipeline = v3d.create_pipeline {
    fragment_shader = function(uniforms)
        return 2 ^ (3 + uniforms.u_instanceID)
    end,
}
```

![Video of two cubes of different colours](https://user-images.githubusercontent.com/2530315/215551438-8948bbd5-8a6e-4fcb-97e6-ae9e2b7c0421.gif)

As you can see, all the pixels of each "instance" are coloured the same, but the two cubes are different colours because they occupy different indices of our `geometry_list`.

### `u_faceID`

This is the index of the face within its geometry. For example, a cube has 6 faces (composed of 12 triangles), so `u_faceID` would range between 1 and 12.

```lua
local pipeline = v3d.create_pipeline {
    fragment_shader = function(uniforms)
        return 2 ^ (3 + uniforms.u_faceID)
    end,
}
```

![Video of cubes with multi-coloured triangles](https://user-images.githubusercontent.com/2530315/215551919-51952650-d6f9-48d4-abc4-57f800d1061d.gif)

As you can see, all the pixels of each triangle are coloured the same, but each triangle is coloured differently. However, the corresponding triangle with the same index in the second cube is coloured the same as in the first cube, because the index of that triangle is the same within its cube.

### `u_face_colour`

This is the original colour of the face that would've been drawn if the fragment shader wasn't assigned. It may be `nil` if using geometry that doesn't contain a colour for each face.

# Discarding pixels

You can discard pixels from a fragment shader by returning `nil`. When a pixel is discarded, the colour and depth of the pixel are not written to the framebuffer, essentially skipping over that pixel. For example, we can discard all pixels from odd numbered face indices.

We'll also disable face culling to illustrate the effect better.

```lua
local pipeline = v3d.create_pipeline {
    cull_face = false,
    fragment_shader = function(uniforms)
        if uniforms.u_faceID % 2 == 1 then
            return nil
        end
        return 2 ^ (1 + uniforms.u_faceID / 2)
    end,
}
```

![Video showing rotating cubes with only half the triangles drawn](https://user-images.githubusercontent.com/2530315/215552783-2c514125-2351-4640-9df3-08fcdbc99492.gif)

As you can see, only half the triangles are drawn, letting us "see through" the cube.

# Accessing framebuffer coordinates

> There's more planned features here! Stay tuned...

# Accessing depth values

> There's more planned features here! Stay tuned...

# Writing depth values

> There's more planned features here! Stay tuned...

# Conclusion

We've shown that by using fragment shaders, we can customise which colours get drawn to the framebuffer.

You can see the code for this guide in the [`examples/` folder](https://github.com/exerro/v3d/blob/main/examples/fragment_shaders.lua)

# [Next steps: Textures](https://github.com/exerro/v3d/wiki/Textures)
