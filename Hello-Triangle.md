
This guide covers using the library to draw a simple triangle.

A simple triangle might not sound like it deserves a whole tutorial, but it's a good introduction to the concepts behind V3D.

# Import the library

> If you've not downloaded the library yet, check out [[Installation]].

> If you're completely new to 3D graphics, check out [[General 3D rendering]].

To import the library, you just need to require it. Assuming it's at the root of your filesystem, use the following.

```lua
local v3d = require '/v3d'
```

Using a language server or IDE plugin like [Sumneko's VSCode extension](https://github.com/sumneko/vscode-lua) is strongly recommended. The library uses annotations for that extension to provide type information and inline documentation.

# Object creation

## Framebuffers

The first object we'll create is the "framebuffer". Framebuffers in V3D store colour and depth information for your screen. Whenever you draw a triangle, you draw it to a framebuffer, rather than directly to the screen. You can then draw the framebuffer to the screen later.

To create a framebuffer, we'll use the [`create_framebuffer_subpixel`](https://github.com/exerro/v3d/wiki/API-Reference#v3dcreate_framebuffer_subpixel) function.

```lua
local framebuffer = v3d.create_framebuffer_subpixel(term.getSize())
```

This will create a full-screen framebuffer that's ready for "subpixel rendering" - a technique that lets us get higher resolution by utilising ComputerCraft's subpixel characters.

## Geometry

The next object we'll create is some geometry. This is V3D's primitive type that contains triangles to draw. To do this, we need to create a geometry builder, add some data to it, and then build it.

To create the geometry builder, we'll use the [`create_geometry_builder`](https://github.com/exerro/v3d/wiki/API-Reference#v3dcreate_geometry_builder) function.

```lua
local geometry = v3d.create_geometry_builder(v3d.DEFAULT_LAYOUT)
    :set_data('position', { 0, 1, -1, -1.1, -1, -1, 1.1, -1, -1 }) -- triangle vertex position information
    :set_data('colour', { colours.red })                           -- face colour information
    :build()
```

The data we pass for the position is `{ x1, y1, z1, x2, y2, z2, x3, y3, z3 }`, which in this case corresponds to a triangle. We specify a single colour for the whole triangle by setting the data for colour. Note, we've made sure to specify the corners of the triangle in counter-clockwise order. By default, V3D won't draw the triangle if it's clockwise.

Once we're done adding data, we use [`build()`](https://github.com/exerro/v3d/wiki/API-Reference#v3dgeometrybuilderbuild) to get a [`V3DGeometry`](https://github.com/exerro/v3d/wiki/API-Reference#v3dgeometry) instance which contains our data in an optimised format used for drawing.

The first parameter to [`create_geometry_builder`](https://github.com/exerro/v3d/wiki/API-Reference#v3dcreate_geometry_builder) is [`v3d.DEFAULT_LAYOUT`](https://github.com/exerro/v3d/wiki/API-Reference#v3ddefaultlayout). We'll cover layouts in a later guide, but this tells V3D that our geometry should have a position and colour.

## Transforms

V3D lets us transform our geometry as we draw it, which lets us move around in the world and move objects without changing their underlying geometry. We could move the triangle round by rotating it, flipping it, making it grow and shrink, etc. However, we don't need to use this feature yet because the positions we specified in the previous step will work fine for this guide. Despite this, we still need to provide a transform when we draw the triangle, so we'll use one that does nothing: [`v3d.identity()`](https://github.com/exerro/v3d/wiki/API-Reference#v3didentity).

```lua
local transform = v3d.identity()
```

## Pipelines

The final object to create is a "pipeline", which is the least intuitive of them all. A pipeline is an object which lets you actually draw triangles to a framebuffer. It's given some settings upon creation which control how it draws those triangles, including which features you want to use, and what kinds of geometry it's compatible with.

The pipeline we'll use here doesn't do anything fancy. We can create a simple pipeline using the [`create_pipeline`](https://github.com/exerro/v3d/wiki/API-Reference#v3dcreate_pipeline) function.

```lua
local pipeline = v3d.create_pipeline {
    layout = v3d.DEFAULT_LAYOUT,
    colour_attribute = 'colour',
}
```

There are lots of settings you can provide when creating a pipeline which we'll cover in later guides. The ones we've used here are `layout` and `colour_attribute`.

`layout` tells V3D what kinds of geometry the pipeline will be drawing. This needs to match the layout of your geometry. We specified [`v3d.DEFAULT_LAYOUT`](https://github.com/exerro/v3d/wiki/API-Reference#v3ddefault_layout) when we created the geometry builder in a previous step, so the pipeline must have that layout. If changed the layout of our geometry, we'd need to change the pipeline's layout too.

`colour_attribute` tells V3D that we want to draw a single colour per face, and that it should use the `'colour'` attribute to get that colour. This matches up with the 'colour' data we set when creating our geometry. We'll cover attributes in more detail in a later guide.

## Summary

To summarise what we've got so far, there's...
* a framebuffer to draw pixels to
* a geometry object containing the triangle we want to draw
* a transform which _doesn't_ modify our geometry
* a pipeline with settings controlling how we'll draw triangles

```lua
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
```

# Rendering

Now we have all the objects set up, it's time to actually draw things.

## Clearing the framebuffer

Before rendering a frame, it's good practice to clear the framebuffer to get rid of any pixels that have been drawn previously. When doing this, we can give it a colour to clear to. We're going to clear the framebuffer to light blue to illustrate that.

```lua
framebuffer:clear(colours.lightBlue)
```

## Drawing the geometry

With a clear framebuffer, we're ready to draw our geometry. We use the pipeline to do this.

```lua
pipeline:render_geometry(geometry, framebuffer, transform)
```

## Presenting the framebuffer

Now, we've drawn the triangle to the framebuffer, but we still need to show that on the screen. We can use `blit_term_subpixel` to do this.

```lua
framebuffer:blit_term_subpixel(term.current())
```

This is telling the framebuffer to draw its contents using `term`. You can also pass `window` objects here, if desired.

Note how we're calling `blit_term_subpixel` - this is because we created the framebuffer using `create_framebuffer_subpixel`.

# Conclusion

To summarise everything from this guide, we've...
* created the framebuffer, geometry, transform, and pipeline
* cleared the framebuffer to light blue
* drawn the geometry to the framebuffer
* drawn the framebuffer to the screen

```lua
-- Import the library
local v3d = require '/v3d'

-- Create objects using default settings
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

-- Clear the framebuffer to light blue
framebuffer:clear(colours.lightBlue)

-- Draw the geometry to the framebuffer
pipeline:render_geometry(geometry, framebuffer, transform)

-- Draw the framebuffer to the screen
framebuffer:blit_term_subpixel(term)
```

So, what does this look like?

![Red triangle on a light blue background](https://user-images.githubusercontent.com/2530315/218593503-db54dedf-7e2f-41bf-905a-94d55845f1e3.png)

Bit anticlimactic huh? All that for a triangle that doesn't even look 3D?!

The next guide will create some spinning cubes that look a bit more 3Dish...

# Exercises

* Try changing the triangle vertex positions and see what happens.
* If you're feeling brave, try adding a whole other triangle. This will require you to add 9 new numbers to the position data, and 1 new colour to the colour data.

# [Next steps: Cubes and Transforms](https://github.com/exerro/v3d/wiki/Cubes-and-Transforms)
