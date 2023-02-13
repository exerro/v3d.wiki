
# *WARNING:* This guide is outdated and no longer applies!

This guide covers the purpose and functionality of depth testing and face culling, and how we can use it in our applications.

The goal is to mess around with pipeline settings to achieve different effects.

# Setup

Like in the last guide, let's start off with some code to draw some rotating cubes.

```lua
local v3d = require '/v3d'

local framebuffer = v3d.create_framebuffer_subpixel(term.getSize())
local camera = v3d.create_camera()
local pipeline = v3d.create_pipeline {
    -- TODO: we'll edit these later
}
local geometry_list = {}

-- Create two cubes, one large central one, and a smaller one inside it.
geometry_list[1] = v3d.create_debug_cube()
geometry_list[2] = v3d.create_debug_cube(0, 0, 0, 0.5)
geometry_list[2]:rotate_y(math.pi) -- rotate the object 180 degrees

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

![Video of rotating coloured cube](https://user-images.githubusercontent.com/2530315/215273708-77b93c3f-55cf-4a7f-8269-4700d62eda52.gif)

# Frame breakdown

Let's think about what's happening each frame.

We're clearing the framebuffer to white, which sets every pixel to white. Then, we're rendering the geometry. This iterates one by one through each object and draws it. First, it draws the larger cube `geometry_list[1]`. Next, it draws the smaller cube `geometry_list[2]`. So why can't we see the second cube?

This is where depth testing comes in. Every time a triangle is drawn, it stores the depth for each pixel as well as the colour. We can see this using [`blit_subpixel_depth`](https://github.com/exerro/v3d/wiki/API-Reference#v3dframebufferblit_subpixel_depth)

```lua
while true do
    -- ...

    -- replace `framebuffer:blit_subpixel(term)` with this
    framebuffer:blit_subpixel_depth(term)
    sleep(0.05)
end

for i = 0, 15 do
    term.setPaletteColour(2 ^ i, term.nativePaletteColour(2 ^ i))
end
```

![Video of rotating cube depth values](https://user-images.githubusercontent.com/2530315/215274002-ac133ced-d542-4c9a-8881-155ec9195f5e.gif)

Whenever a new pixel is about to be drawn, it first compares the depth of the new pixel with the depth of the old pixel. If the new pixel is deeper (i.e. behind) the old one, it won't draw it.

## Disabling depth testing

We can disable depth testing in the pipeline settings. To do this, set `depth_test = false,` in the pipeline settings.

```lua
local pipeline = v3d.create_pipeline {
    depth_test = false,
}
```

![Video of rotating coloured cube with smaller cube in front](https://user-images.githubusercontent.com/2530315/215274121-27c93539-e66d-470b-9127-e4d379c3dd69.gif)

As you can see, without depth testing, the small cube inside the larger one is drawn as if it's in front.

## Disabling face culling

As well as disabling depth testing, let's disable face culling and see what happens.

```lua
local pipeline = v3d.create_pipeline {
    depth_test = false,
    cull_face = false,
}
```

![Video of cubes being drawn with no face culling or depth testing](https://user-images.githubusercontent.com/2530315/215274395-34e7b402-5963-4d9f-9591-c34e74b56435.gif)

As you can see, it's a total mess of triangles. It's very hard to work out where the front and back is.

This is because both the front and the back of the cubes are being drawn, and the order they're drawn in isn't based on their depth, so sometimes the rear face is more visible, and sometimes the front face is.

# Feature not a bug

So, with face culling and depth testing turned off, everything seems to turn into a unintelligible mess. Why would you ever want to do that?

## Disabling depth testing

Sometimes, you want to draw something on top, *always*. For example, think of games showing highlights through walls, or 3D HUD elements.

Additionally, depth testing reduces performance by about 8%. If you have your own way of making sure objects drawn later are in front of previously drawn ones, then you can disable it for a bit of extra performance.

Note, when disabling depth testing, you'll only see a performance gain if you disable `depth_store` as well, e.g.

```lua
local pipeline = v3d.create_pipeline {
    depth_test = false,
    depth_store = false,
}
```

`depth_test` determines whether new pixels are drawn if they're behind old ones, and `depth_store` determines whether the framebuffer's depth values are updated when a new pixel is drawn. The engine lets you control these independently, and only when both are disabled will you see a significant performance improvement.

## Disabling face culling

Face culling actually results in a performance gain, so it's best to leave it on. However, there are certain situations where you want to turn it off, or switch it to cull front faces.

Setting `cull_face = v3d.CULL_FRONT_FACE` will make the front faces invisible.

In this recording, the front face is culled, and we're only drawing the larger cube.

![Recording as described above](https://user-images.githubusercontent.com/2530315/215274838-6aa72088-1b85-4e36-bf36-0acb533b4dc7.gif)

As you can see, it looks like you can see "inside" the cube.

With face culling disabled or set to cull front faces, you can use shaders in ways you'd not normally be able to, for example drawing lights and effects in localised regions. This is a fairly advanced feature, and you probably won't need to use it, but it's good to know about anyway.

# Conclusion

We've looked over how V3D handles depth testing and face culling, and seen why they're important in a lot of situations.

We've also learnt how to visualise the depth buffer by using `blit_subpixel_depth`.

Finally, we've learnt how to change pipeline settings by passing a table to `create_pipeline`.

You can see the code for this guide in the [examples/ folder](https://github.com/exerro/v3d/blob/main/examples/depth_testing_and_face_culling.lua)

# [Next steps: Fragment Shaders](https://github.com/exerro/v3d/wiki/Fragment-Shaders)
