
This guide covers using the `v3dd` tool to debug and learn about our programs.

The goal is to become comfortable with the tool and understand how it can be used to find issues with our code.

# Overview

`v3dd` is a tool which runs V3D programs with its own copy of the `v3d` library. It adds validation and logging so you can find errors and trace what your program is doing.

<p>
  <img width="460"
    alt="Screenshot of v3dd capture screen showing tree view of expanded objects, calls with expanded parameters, and validation errors"
    src="https://user-images.githubusercontent.com/2530315/219721024-f5f4d556-bcba-43fd-b3f8-d020cdcbc691.png">
</p>

There's a lot to unpack there, so don't worry about it too much. Just note how you can see
* Objects - everything your program has created
* Calls - all the useful function calls your program has made
* Errors - as well as being annotated in the call tree, errors are shown in a dedicated tree at the bottom

In this guide, we'll be seeing some new concepts that haven't been covered in the guides. It's fine if you don't understand some of the things being shown - it's important not to be overwhelmed by the amount of information presented here. The goal of this guide is to show how `v3dd` can be used to find problems and learn about how V3D works, not to understand every bit of information shown. However, by the end of these guides, we'll have covered everything being shown here.

# Setup

You'll need `v3dd` downloaded for this to work. See the [Installation](https://github.com/exerro/v3d/wiki/Installation#v3dd) guide for details if you've not downloaded it already.

We'll need a program to test. Here's the example from the [[Hello Triangle]] guide:

```lua
local v3d = require '/v3d'

local framebuffer = v3d.create_framebuffer_subpixel(term.getSize())
local geometry = v3d.create_geometry_builder(v3d.DEFAULT_LAYOUT)
	:set_data('position', { 0, 1, -1, -1.1, -1, -1, 1.1, -1, -1 })
	:set_data('colour', { colours.red })
	:build()
local transform = v3d.identity()
local pipeline = v3d.create_pipeline {
	layout = v3d.DEFAULT_LAYOUT,
	colour_attribute = 'colour',
}

framebuffer:clear(colours.lightBlue)
pipeline:render_geometry(geometry, framebuffer, transform)
framebuffer:blit_term_subpixel(term)
```

Save this file somewhere, e.g. `example.lua`, then run `v3dd -c example.lua`. The `-c` parameter tells it to view a capture straight away. A capture is a snapshot of what your program has done since the last frame was drawn. You can use `ctrl+T` to exit.

## Analysing the capture objects

When you run the command above, you should see a page like this:

![](https://user-images.githubusercontent.com/2530315/219724019-02488bba-3fd8-467c-ba07-639fbea3f4f7.png)

Let's start by looking through the objects. Use the up and down arrows to navigate, and left and right arrows to close or open the tree.

### Framebuffer

If we look in the "Framebuffer" tree, we see a single framebuffer, "@V3DFramebuffer5". We can expand that to see the fields of the framebuffer: in this case, it's width and height.

![](https://user-images.githubusercontent.com/2530315/219727470-cbf94131-0c7d-4d57-9e0d-41f3c635da4e.png)

> Note that the number 5 in the name doesn't mean it's the 5th framebuffer we've made, but instead that it's the 5th object that we've made. `v3dd` starts off making some objects, so this number probably won't start at 1 for objects you make.

### Geometry

Some objects have special details shown besides the fields. A good example of this is geometry, where we can view the raw data contained within the geometry.

![](https://user-images.githubusercontent.com/2530315/219728778-918889d4-4133-41f4-894e-350ab51e0793.png)

This is the first new insight into how V3D works! In previous guides, we learned that you add data to a geometry builder before using `build()` to get a `V3DGeometry` instance. We learned that `V3DGeometry` stores the data in a flat, optimised format. Using `v3dd`, we can see exactly what this format is:
* Face data is stored at the start of the geometry
* Vertex data follows, storing all the data for a single vertex before moving onto the next vertex

You may also notice that the vertex data for this geometry instance perfectly matches what we gave to `set_data` in the example code.

### Pipeline

Moving on to the "Pipeline" tree, we can take a look at the pipeline we created in more detail. Expand the "options" tree, and you'll see what options the pipeline is using.

![](https://user-images.githubusercontent.com/2530315/219730367-524e9bbd-f38f-4f9d-b969-b5b778ae11aa.png)

As you can see, this differs to the options we provided when creating the pipeline. This is because the fields we didn't provide have defaulted to certain values which you can see here.

If something isn't behaving how you'd expect, you can see exactly what it's doing here. For example, `pack_attributes` defaults to `true`, which affects how attribute values are passed into fragment shaders. Using this tool might help you find issues like that. Remember, you don't need to understand all the information `v3dd` gives to you right now.

## Analysing the function calls

`v3dd` records lots of the functions we call. As with the objects, we can expand the trees to see more information.

### `create_framebuffer_subpixel`

Expand the first function call.

![image](https://user-images.githubusercontent.com/2530315/219738378-8964f30f-d2c6-4292-8952-604432413b0c.png)

The first lines here show the parameters we've given the function, and the last lines show the detail of the object returned. In this case, that's the framebuffer we've created, with its width and height fields being shown.

As you can see, the width and height we pass in to `create_framebuffer_subpixel` are multiplied by `(2, 3)` before creating the framebuffer to account for the extra "pixels" we're getting from using terminal subpixels.

Also note that the framebuffer returned is `V3DFramebuffer5` - the same framebuffer we saw when looking through the objects.

### `create_pipeline`

Expand the `create_pipeline` function call, and then expand the options trees in both the parameters and the returned pipeline.

![](https://user-images.githubusercontent.com/2530315/219739959-b84631a4-b508-4c58-bfc6-83607513c948.png)

Here we can see the difference between the options we gave the pipeline, and the options it's using. For example, `position_attribute` in the input options is `nil`, but it's `"position"` in the pipeline's options.

### `:clear`

Expand the `:clear` function call. The `:` prefix means it's a method we've called on an object. When we expand it, we'll see a `self` parameter, which is the object we called the method on.

![](https://user-images.githubusercontent.com/2530315/219741784-a0b56b9d-ce09-4b4f-a1a7-8d13f90d6d70.png)

As you can see, `clear` takes a 2nd parameter called `clear_depth` which we've not covered yet. `v3dd` can help you discover new parameters and capabilities in the library like this.

We can also see the colour we've cleared the framebuffer to, `8`, which corresponds to `colours.lightBlue`.

### `:render_geometry`

Here's the most useful thing. When we render geometry, we get to see all the information of what we're drawing.

![](https://user-images.githubusercontent.com/2530315/219742245-885979a8-8762-4b5d-b143-22a81b174ee8.png)

You can inspect all the parameters, for example check how many vertices your geometry has and what positions they have, as well as what transformation you're applying to them. If something isn't being drawn, this is a good way to check why.

In the future, there'll be even more options here, such as viewing statistics about what was drawn and visualising the pixels of what was drawn.

# Making changes

We're going to change the example program, then re-run it with `v3dd -c example.lua` or `v3dd example.lua` to view the new capture.

## Using a different transform

Instead of using `v3d.identity()` as the transform, let's use `v3d.camera()` with an FOV of `math.pi / 2`:

```lua
local transform = v3d.camera(math.pi / 2)
```

When we look at the transforms used, we can see two of the numbers have changed.

![](https://user-images.githubusercontent.com/2530315/219745972-83f01098-6ea4-47c7-ac29-c4573d4129a9.png)

## Running a loop

It's kind of annoying not being able to see what our program is doing. Because we're passing `-c`, `v3dd` is opening the capture view straight away. We can use `backspace` to exit back to the program, but because the program only draws one frame, this will return us to the terminal.

We should therefore run a loop to draw our program. We can change the transform every frame as well to illustrate this.

```lua
local v3d = require '/v3d'

local framebuffer = v3d.create_framebuffer_subpixel(term.getSize())
local geometry = v3d.create_geometry_builder(v3d.DEFAULT_LAYOUT)
	:set_data('position', { 0, 1, 0, -1.1, -1, 0, 1.1, -1, 0 })
	:set_data('colour', { colours.red })
	:build()
local transform = v3d.camera(0, 0, 2, 0, math.pi / 2)
local pipeline = v3d.create_pipeline {
	layout = v3d.DEFAULT_LAYOUT,
	colour_attribute = 'colour',
}

while true do
    transform = transform * v3d.rotate(0, 0.05, 0)
    framebuffer:clear(colours.lightBlue)
    pipeline:render_geometry(geometry, framebuffer, transform)
    framebuffer:blit_term_subpixel(term)
    sleep(0.05)
end
```

Now, instead of using `v3dd -c`, we get rid of the `-c` flag. We should then see a rotating triangle. Then, press `f12` to view the capture view, and `backspace` to return to the program.

![](https://user-images.githubusercontent.com/2530315/219752657-879f079d-7738-4fc5-887b-fec8eef66470.png)

One interesting point is that you may see many transforms in the "Objects" tree, and the exact number may rise and fall. This is because we're constantly creating new transforms every frame, and the old ones don't get cleared up straight away (we rely on Lua's garbage collector to do that for us).

## Using a debug cube

Now let's switch out the triangle for a debug cube.

```lua
local geometry = v3d.create_debug_cube():build()
local transform = v3d.camera(0, 0, 2, 0, math.pi / 2)
local pipeline = v3d.create_pipeline {
	layout = v3d.DEBUG_CUBE_LAYOUT,
	colour_attribute = 'colour',
}
```

If we then inspect the geometry we've created (either in the "Objects" tree, or in the ":render_geometry" tree), we can see it's very different to before.

![](https://user-images.githubusercontent.com/2530315/219754479-2cf4a8d2-2c83-427c-9205-7717532546b7.png)

We briefly touched on this in the last guide: debug cubes contain a lot more information than just vertex positions. `v3dd` lets us see all this information and how it's unpacked into the geometry. We can see that there's 36 vertices now instead of just 3, with 12 faces (2 per cube side). There's a lot more attributes too, and the strides are higher. I'll save a deeper analysis of this for a later guide, but maybe this clears up why we need to tell the pipeline to use the `v3d.DEBUG_CUBE_LAYOUT`... if we didn't, it'd get confused about all those extra values in the way.

## Making a mistake

Let's test the validation by passing some invalid parameters to the function.

Change the `render_geometry` line to this:

```lua
pipeline:render_geometry("hello", false, nil)
```

Now, when we run the program, we're put straight into the capture view even without `-c`, and we can see a load of validation errors.

![](https://user-images.githubusercontent.com/2530315/219757108-6a92b136-8a63-4442-b9a1-478e151a3a6d.png)

# Summary

This wraps up this guide. We've gone over how to run your program with `v3dd` and view captures. Captures let you view information about your program, including all the objects in use, as well as all the functions you've called since the last frame was drawn.

In future guides, we'll be making use of `v3dd` to explain concepts and debug issues, so make sure you're comfortable using it.

# [Next steps: Review](https://github.com/exerro/v3d/wiki/Guides-1-Review)
