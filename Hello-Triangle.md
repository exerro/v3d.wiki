
This guide covers using the library to draw a simple triangle.

# Import the library

> If you've not downloaded the library yet, check out [[Installation]].

To import the library, you just need to require it. Assuming it's at the root of your filesystem, use the following.

```lua
local v3d = require '/v3d'
```

Using a language server or IDE plugin like [Sumneko's VSCode extension](https://github.com/sumneko/vscode-lua) is strongly recommended. The library uses annotations from that extension to provide type information and inline documentation.

# Object creation

## Framebuffers

The first object we'll create is the "framebuffer". Framebuffers in V3D store colour and depth information for your screen. Whenever you draw a triangle, you draw it to a framebuffer, rather than directly to the screen. You can then draw the framebuffer to the screen later.

To create a framebuffer, we'll use the [`create_framebuffer_subpixel`](https://github.com/exerro/v3d/wiki/API-Reference#v3dcreate_framebuffer_subpixel) function.

```lua
local framebuffer = v3d.create_framebuffer_subpixel(term.getSize())
```

This will create a full-screen framebuffer that's ready for "subpixel rendering" - a technique that lets us get higher resolution by utilising ComputerCraft's subpixel characters.

## Geometry

The next object we'll create is some geometry. This is V3D's primitive type that contains triangles to draw. First, we create the geometry, giving it a geometry type. We'll cover that later.

To create the geometry, we'll use the [`create_geometry`](https://github.com/exerro/v3d/wiki/API-Reference#v3dcreate_geometry) function.

```lua
local geometry = v3d.create_geometry(v3d.GEOMETRY_COLOUR)
```

Next, we add a triangle to the geometry using the [`add_colour_triangle`](https://github.com/exerro/v3d/wiki/API-Reference#v3dgeometryadd_colour_triangle) function.

```lua
geometry:add_colour_triangle(0, 0.8, -2, -0.9, -0.8, -2, 0.9, -0.8, -2, colours.red)
```

This is adding a single red triangle to the geometry, making sure to specify the corners of the triangle in counter-clockwise order.

## Cameras

We have a target to draw to, and we have the object to draw, but we also need to know where in the world to draw it from. It would be unfortunate not to be able to move around and look around in the world.

To provide this information, V3D uses a "camera" object. To create a camera, we'll use the [`create_camera`](https://github.com/exerro/v3d/wiki/API-Reference#v3dcreate_camera) function.

```lua
local camera = v3d.create_camera()
```

We're not going to change any camera settings right now, so it'll be at the origin (0, 0, 0) looking "forward" with a sensible FOV.

## Pipelines

The final object to create is a "pipeline", which is the least intuitive of them all. A pipeline is an object which lets you actually draw triangles to a framebuffer. It's given some settings upon creation which control how it draws those triangles, including which features you want to use, and what kinds of geometry it's compatible with.

The pipeline we'll use here doesn't do anything fancy, so we can create a default pipeline using the [`create_pipeline`](https://github.com/exerro/v3d/wiki/API-Reference#v3dcreate_pipeline) function.

```lua
local pipeline = v3d.create_pipeline()
```

There are lots of settings you can provide when creating a pipeline which we'll cover in later guides.

## Summary

To summarise what we've got so far, there's...
* a framebuffer to draw pixels to
* a geometry object containing the triangle we want to draw
* a camera from whose perspective we'll be drawing
* a pipeline with settings controlling how we'll draw triangles

```lua
local framebuffer = v3d.create_framebuffer_subpixel(term.getSize())
local geometry = v3d.create_geometry(v3d.GEOMETRY_COLOUR)
local camera = v3d.create_camera()
local pipeline = v3d.create_pipeline()

geometry:add_colour_triangle(0, 0.8, -2, -0.9, -0.8, -2, 0.9, -0.8, -2, colours.red)
```

# Rendering

Now we have all the objects set up, it's time to actually draw things.

## Clearing the framebuffer

Before rendering a frame, it's good practise to clear the framebuffer to get rid of any pixels that have been drawn previously. When doing this, we can give it a colour to clear to. We're going to clear the framebuffer to light blue to illustrate that.

```lua
framebuffer:clear(colours.lightBlue)
```

## Drawing the geometry

With a clear framebuffer, we're ready to draw our geometry. We use the pipeline to do this.

```lua
pipeline:render_geometry({ geometry }, framebuffer, camera)
```

Now, we've drawn the triangle to the framebuffer.

The reason we wrap `geometry` in a table like this is that the `render_geometry` function accepts a _list_ of geometry to draw, which offers slightly better performance when drawing lots of objects. We're only drawing one object, but we still need to give it a list.

## Presenting the framebuffer

The framebuffer has been drawn to, but now we need to show that on the screen. We can use `blit_subpixel` to do this.

```lua
framebuffer:blit_subpixel(term)
```

This is telling the framebuffer to draw its contents using `term`. You can also pass `window` objects here, if desired.

Note how we're calling `blit_subpixel` - this is because we created the framebuffer using `create_framebuffer_subpixel`.

# Conclusion

To summarise everything from this guide, we've...
* created the framebuffer, geometry, camera, and pipeline
* added a red triangle to the geometry
* cleared the framebuffer to light blue
* drawn the geometry to the framebuffer
* drawn the framebuffer to the screen

```lua
-- Import the library
local v3d = require '/v3d'

-- Create objects using default settings
local framebuffer = v3d.create_framebuffer_subpixel(term.getSize())
local geometry = v3d.create_geometry(v3d.GEOMETRY_COLOUR)
local camera = v3d.create_camera()
local pipeline = v3d.create_pipeline()

-- Add a red triangle
geometry:add_colour_triangle(0, 0.8, -2, -0.9, -0.8, -2, 0.9, -0.8, -2, colours.red)

-- Clear the framebuffer to light blue
framebuffer:clear(colours.lightBlue)

-- Draw the geometry to the framebuffer
pipeline:render_geometry({ geometry }, framebuffer, camera)

-- Draw the framebuffer to the screen
framebuffer:blit_subpixel(term)
```

So, what does this look like?

![Red triangle on a light blue background](https://user-images.githubusercontent.com/2530315/215269304-374d5727-1c68-49af-924e-903f9b1bd32f.png)

You can see the code for this guide in the [`examples/` folder](https://github.com/exerro/v3d/blob/main/examples/hello_triangle.lua)

# [Next steps: Cubes and Perspectives](https://github.com/exerro/v3d/wiki/Cubes-and-Perspectives)
