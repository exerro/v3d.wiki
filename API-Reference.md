
# Index

* [`v3d`](#v3d)
  * [`v3d.CULL_FRONT_FACE`](#v3dcull_front_face)
  * [`v3d.CULL_BACK_FACE`](#v3dcull_back_face)
  * [`v3d.DEFAULT_LAYOUT`](#v3ddefault_layout)
  * [`v3d.UV_LAYOUT`](#v3duv_layout)
  * [`v3d.DEBUG_CUBE_LAYOUT`](#v3ddebug_cube_layout)
  * [`v3d.create_framebuffer()`](#v3dcreate_framebuffer)
  * [`v3d.create_framebuffer_subpixel()`](#v3dcreate_framebuffer_subpixel)
  * [`v3d.create_layout()`](#v3dcreate_layout)
  * [`v3d.create_geometry_builder()`](#v3dcreate_geometry_builder)
  * [`v3d.create_debug_cube()`](#v3dcreate_debug_cube)
  * [`v3d.identity()`](#v3didentity)
  * [`v3d.translate()`](#v3dtranslate)
  * [`v3d.scale()`](#v3dscale)
  * [`v3d.rotate()`](#v3drotate)
  * [`v3d.camera()`](#v3dcamera)
  * [`v3d.create_pipeline()`](#v3dcreate_pipeline)
  * [`v3d.create_texture_sampler()`](#v3dcreate_texture_sampler)
* [`V3DFramebuffer`](#v3dframebuffer)
  * [`V3DFramebuffer.width`](#v3dframebufferwidth)
  * [`V3DFramebuffer.height`](#v3dframebufferheight)
  * [`V3DFramebuffer.colour`](#v3dframebuffercolour)
  * [`V3DFramebuffer.depth`](#v3dframebufferdepth)
  * [`V3DFramebuffer:clear()`](#v3dframebufferclear)
  * [`V3DFramebuffer:clear_depth()`](#v3dframebufferclear_depth)
  * [`V3DFramebuffer:blit_term_subpixel()`](#v3dframebufferblit_term_subpixel)
  * [`V3DFramebuffer:blit_term_subpixel_depth()`](#v3dframebufferblit_term_subpixel_depth)
  * [`V3DFramebuffer:blit_graphics()`](#v3dframebufferblit_graphics)
  * [`V3DFramebuffer:blit_graphics_depth()`](#v3dframebufferblit_graphics_depth)
* [`V3DLayout`](#v3dlayout)
  * [`V3DLayout.attributes`](#v3dlayoutattributes)
  * [`V3DLayout.private`](#v3dlayoutprivate)
  * [`V3DLayout.vertex_stride`](#v3dlayoutvertex_stride)
  * [`V3DLayout.face_stride`](#v3dlayoutface_stride)
  * [`V3DLayout:add_vertex_attribute()`](#v3dlayoutadd_vertex_attribute)
  * [`V3DLayout:add_face_attribute()`](#v3dlayoutadd_face_attribute)
  * [`V3DLayout:drop_attribute()`](#v3dlayoutdrop_attribute)
  * [`V3DLayout:has_attribute()`](#v3dlayouthas_attribute)
  * [`V3DLayout:get_attribute()`](#v3dlayoutget_attribute)
* [`V3DLayoutAttribute`](#v3dlayoutattribute)
  * [`V3DLayoutAttribute.name`](#v3dlayoutattributename)
  * [`V3DLayoutAttribute.size`](#v3dlayoutattributesize)
  * [`V3DLayoutAttribute.type`](#v3dlayoutattributetype)
  * [`V3DLayoutAttribute.is_numeric`](#v3dlayoutattributeis_numeric)
  * [`V3DLayoutAttribute.offset`](#v3dlayoutattributeoffset)
* [`V3DGeometry`](#v3dgeometry)
  * [`V3DGeometry.layout`](#v3dgeometrylayout)
  * [`V3DGeometry.vertices`](#v3dgeometryvertices)
  * [`V3DGeometry.faces`](#v3dgeometryfaces)
  * [`V3DGeometry.vertex_offset`](#v3dgeometryvertex_offset)
  * [`V3DGeometry:to_builder()`](#v3dgeometryto_builder)
* [`V3DGeometryBuilder`](#v3dgeometrybuilder)
  * [`V3DGeometryBuilder.layout`](#v3dgeometrybuilderlayout)
  * [`V3DGeometryBuilder.private`](#v3dgeometrybuilderprivate)
  * [`V3DGeometryBuilder:set_data()`](#v3dgeometrybuilderset_data)
  * [`V3DGeometryBuilder:append_data()`](#v3dgeometrybuilderappend_data)
  * [`V3DGeometryBuilder:map()`](#v3dgeometrybuildermap)
  * [`V3DGeometryBuilder:transform()`](#v3dgeometrybuildertransform)
  * [`V3DGeometryBuilder:insert()`](#v3dgeometrybuilderinsert)
  * [`V3DGeometryBuilder:cast()`](#v3dgeometrybuildercast)
  * [`V3DGeometryBuilder:build()`](#v3dgeometrybuilderbuild)
* [`V3DTransform`](#v3dtransform)
  * [`V3DTransform:combine()`](#v3dtransformcombine)
  * [`V3DTransform:transform()`](#v3dtransformtransform)
* [`V3DPipeline`](#v3dpipeline)
  * [`V3DPipeline.source`](#v3dpipelinesource)
  * [`V3DPipeline.source_error`](#v3dpipelinesource_error)
  * [`V3DPipeline:render_geometry()`](#v3dpipelinerender_geometry)
  * [`V3DPipeline:set_uniform()`](#v3dpipelineset_uniform)
  * [`V3DPipeline:get_uniform()`](#v3dpipelineget_uniform)
* [`V3DCullFace`](#v3dcullface)
* [`V3DUniforms`](#v3duniforms)
* [`V3DFragmentShader`](#v3dfragmentshader)
* [`V3DVertexShader`](#v3dvertexshader)
* [`V3DPipelineOptions`](#v3dpipelineoptions)
  * [`V3DPipelineOptions.layout`](#v3dpipelineoptionslayout)
  * [`V3DPipelineOptions.position_attribute`](#v3dpipelineoptionsposition_attribute)
  * [`V3DPipelineOptions.colour_attribute`](#v3dpipelineoptionscolour_attribute)
  * [`V3DPipelineOptions.attributes`](#v3dpipelineoptionsattributes)
  * [`V3DPipelineOptions.pack_attributes`](#v3dpipelineoptionspack_attributes)
  * [`V3DPipelineOptions.cull_face`](#v3dpipelineoptionscull_face)
  * [`V3DPipelineOptions.depth_store`](#v3dpipelineoptionsdepth_store)
  * [`V3DPipelineOptions.depth_test`](#v3dpipelineoptionsdepth_test)
  * [`V3DPipelineOptions.fragment_shader`](#v3dpipelineoptionsfragment_shader)
  * [`V3DPipelineOptions.pixel_aspect_ratio`](#v3dpipelineoptionspixel_aspect_ratio)

---

# `v3d`

V3D library instance. Used to create all objects for rendering, and refer to
enum values.

### `v3d.CULL_FRONT_FACE`

#### (type) [`V3DCullFace`](#v3dcullface)

Specify to cull (not draw) the front face (facing towards the camera).

### `v3d.CULL_BACK_FACE`

#### (type) [`V3DCullFace`](#v3dcullface)

Specify to cull (not draw) the back face (facing away from the camera).

### `v3d.DEFAULT_LAYOUT`

#### (type) [`V3DLayout`](#v3dlayout)

TODO

### `v3d.UV_LAYOUT`

#### (type) [`V3DLayout`](#v3dlayout)

TODO

### `v3d.DEBUG_CUBE_LAYOUT`

#### (type) [`V3DLayout`](#v3dlayout)

TODO

## `v3d.create_framebuffer()`

Create an empty [`V3DFramebuffer`](#v3dframebuffer) of exactly `width` x `height` pixels.

Note, for using subpixel rendering (you probably are), use
`create_framebuffer_subpixel` instead.

```lua
function v3d.create_framebuffer(width, height, label): V3DFramebuffer
```

#### (parameter) `width` :  `integer`

#### (parameter) `height` :  `integer`

#### (parameter) `label` :  `string` | `nil`

Optional label for debugging

#### (returns) [`V3DFramebuffer`](#v3dframebuffer)

## `v3d.create_framebuffer_subpixel()`

Create an empty [`V3DFramebuffer`](#v3dframebuffer) of exactly `width * 2` x `height * 3`
pixels, suitable for rendering subpixels.

```lua
function v3d.create_framebuffer_subpixel(width, height, label): V3DFramebuffer
```

#### (parameter) `width` :  `integer`

#### (parameter) `height` :  `integer`

#### (parameter) `label` :  `string` | `nil`

Optional label for debugging

#### (returns) [`V3DFramebuffer`](#v3dframebuffer)

## `v3d.create_layout()`

Create an empty [`V3DLayout`](#v3dlayout).

```lua
function v3d.create_layout(): V3DLayout
```

#### (returns) [`V3DLayout`](#v3dlayout)

## `v3d.create_geometry_builder()`

Create an empty [`V3DGeometryBuilder`](#v3dgeometrybuilder) with the given layout.

```lua
function v3d.create_geometry_builder(layout): V3DGeometryBuilder
```

#### (parameter) `layout` :  [`V3DLayout`](#v3dlayout)

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

## `v3d.create_debug_cube()`

Create a [`V3DGeometryBuilder`](#v3dgeometrybuilder) cube in the [`v3d.DEBUG_CUBE_LAYOUT`](#v3ddebug_cube_layout)
layout.

```lua
function v3d.create_debug_cube(cx, cy, cz, size): V3DGeometryBuilder
```

#### (parameter) `cx` :  `number` | `nil`

Centre X coordinate of the cube.

#### (parameter) `cy` :  `number` | `nil`

Centre Y coordinate of the cube.

#### (parameter) `cz` :  `number` | `nil`

Centre Z coordinate of the cube.

#### (parameter) `size` :  `number` | `nil`

Distance between opposide faces of the cube.

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

## `v3d.identity()`

Create a [`V3DTransform`](#v3dtransform) which has no effect.

```lua
function v3d.identity(): V3DTransform
```

#### (returns) [`V3DTransform`](#v3dtransform)

## `v3d.translate()`

Create a [`V3DTransform`](#v3dtransform) which translates points by `(dx, dy, dz)` units.
Note: the `translate` parameter of [`V3DTransform.transform`](#v3dtransformtransform) must be true
for this to have any effect.

```lua
function v3d.translate(dx, dy, dz): V3DTransform
```

#### (parameter) `dx` :  `number`

#### (parameter) `dy` :  `number`

#### (parameter) `dz` :  `number`

#### (returns) [`V3DTransform`](#v3dtransform)

## `v3d.scale()`

Create a [`V3DTransform`](#v3dtransform) which scales (multiplies) points by
`(sx, sy, sz)` units.

```lua
function v3d.scale(sx, sy, sz): V3DTransform
```

#### (parameter) `sx` :  `number`

#### (parameter) `sy` :  `number`

#### (parameter) `sz` :  `number`

#### (returns) [`V3DTransform`](#v3dtransform)

## `v3d.rotate()`

Create a [`V3DTransform`](#v3dtransform) which rotates points by `(tx, ty, tz)` radians
around `(0, 0, 0)`. The order of rotation is ZXY, that is it rotates Y
first, then X, then Z.

```lua
function v3d.rotate(tx, ty, tz): V3DTransform
```

#### (parameter) `tx` :  `number`

#### (parameter) `ty` :  `number`

#### (parameter) `tz` :  `number`

#### (returns) [`V3DTransform`](#v3dtransform)

## `v3d.camera()`

TODO

```lua
function v3d.camera(x, y, z, x_rotation, y_rotation, z_rotation, fov): V3DTransform
```

#### (parameter) `x` :  `number`

#### (parameter) `y` :  `number`

#### (parameter) `z` :  `number`

#### (parameter) `x_rotation` :  `number`

#### (parameter) `y_rotation` :  `number`

#### (parameter) `z_rotation` :  `number`

#### (parameter) `fov` :  `number` | `nil`

#### (returns) [`V3DTransform`](#v3dtransform)

## `v3d.create_pipeline()`

Create a [`V3DPipeline`](#v3dpipeline) with the given options. Options can be omitted to
use defaults, and any field within the options can also be omitted to use
defaults.

Example usage:
```lua
local pipeline = v3d.create_pipeline {
	layout = v3d.DEFAULT_LAYOUT,
	cull_face = false,
}
```

```lua
function v3d.create_pipeline(options, label): V3DPipeline
```

#### (parameter) `options` :  [`V3DPipelineOptions`](#v3dpipelineoptions)

#### (parameter) `label` :  `string` | `nil`

Optional label for debugging

#### (returns) [`V3DPipeline`](#v3dpipeline)

## `v3d.create_texture_sampler()`

TODO

```lua
function v3d.create_texture_sampler(texture_uniform, width_uniform, height_uniform): V3DFragmentShader
```

#### (parameter) `texture_uniform` :  `string` | `nil`

TODO

#### (parameter) `width_uniform` :  `string` | `nil`

TODO

#### (parameter) `height_uniform` :  `string` | `nil`

TODO

#### (returns) [`V3DFragmentShader`](#v3dfragmentshader)

---

# `V3DFramebuffer`

Stores the colour and depth of rendered triangles.

### `V3DFramebuffer.width`

#### (type) `integer`

Width of the framebuffer in pixels. Note, if you're using subpixel
rendering, this includes the subpixels, e.g. a 51x19 screen would have a
width of 102 pixels in its framebuffer.

### `V3DFramebuffer.height`

#### (type) `integer`

Height of the framebuffer in pixels. Note, if you're using subpixel
rendering, this includes the subpixels, e.g. a 51x19 screen would have a
height of 57 pixels in its framebuffer.

### `V3DFramebuffer.colour`

#### (type) `integer[]`

Stores the colour value of every pixel that's been drawn.

### `V3DFramebuffer.depth`

#### (type) `number[]`

Stores `1/Z` for every pixel drawn (when depth storing is enabled)

## `V3DFramebuffer:clear()`

Sets every pixel's colour to the provided colour value. If `clear_depth` is
not false, this resets the depth values to `0` as well.

```lua
function V3DFramebuffer:clear(colour, clear_depth): nil
```

#### (parameter) `colour` :  `integer` | `nil`

Defaults to 1 (colours.white)

#### (parameter) `clear_depth` :  `boolean` | `nil`

Whether to clear the depth values. Defaults to `true`.

#### (returns) `nil`

## `V3DFramebuffer:clear_depth()`

Sets every pixel's depth to the provided depth value. Note: the value
representing "infinite" depth when nothing has been drawn is 0. The value
stored in this buffer should be 1/depth, so something 2 units away will have
0.5 in the depth buffer.

```lua
function V3DFramebuffer:clear_depth(depth_reciprocal): nil
```

#### (parameter) `depth_reciprocal` :  `number`

#### (returns) `nil`

## `V3DFramebuffer:blit_term_subpixel()`

Render the framebuffer to the terminal, drawing a high resolution image
using subpixel conversion.

```lua
function V3DFramebuffer:blit_term_subpixel(term, dx, dy): nil
```

#### (parameter) `term` :  `table`

CC term API, e.g. 'term', or a window object you want to draw to.

#### (parameter) `dx` :  `integer` | `nil`

Horizontal integer pixel offset when drawing. 0 (default) means no offset.

#### (parameter) `dy` :  `integer` | `nil`

Vertical integer pixel offset when drawing. 0 (default) means no offset.

#### (returns) `nil`

## `V3DFramebuffer:blit_term_subpixel_depth()`

Similar to `blit_subpixel` but draws the depth instead of colour.

```lua
function V3DFramebuffer:blit_term_subpixel_depth(term, dx, dy, update_palette): nil
```

#### (parameter) `term` :  `table`

CC term API, e.g. 'term', or a window object you want to draw to.

#### (parameter) `dx` :  `integer` | `nil`

Horizontal integer pixel offset when drawing. 0 (default) means no offset.

#### (parameter) `dy` :  `integer` | `nil`

Vertical integer pixel offset when drawing. 0 (default) means no offset.

#### (parameter) `update_palette` :  `boolean` | `nil`

Whether to update the term palette to better show depth. Defaults to true.

#### (returns) `nil`

## `V3DFramebuffer:blit_graphics()`

TODO

```lua
function V3DFramebuffer:blit_graphics(term, dx, dy): nil
```

#### (parameter) `term` :  `table`

CC term API, e.g. 'term', or a window object you want to draw to.

#### (parameter) `dx` :  `integer` | `nil`

Horizontal integer pixel offset when drawing. 0 (default) means no offset.

#### (parameter) `dy` :  `integer` | `nil`

Vertical integer pixel offset when drawing. 0 (default) means no offset.

#### (returns) `nil`

## `V3DFramebuffer:blit_graphics_depth()`

TODO

```lua
function V3DFramebuffer:blit_graphics_depth(term, dx, dy, update_palette): nil
```

#### (parameter) `term` :  `table`

CC term API, e.g. 'term', or a window object you want to draw to.

#### (parameter) `dx` :  `integer` | `nil`

Horizontal integer pixel offset when drawing. 0 (default) means no offset.

#### (parameter) `dy` :  `integer` | `nil`

Vertical integer pixel offset when drawing. 0 (default) means no offset.

#### (parameter) `update_palette` :  `boolean` | `nil`

Whether to update the term palette to better show depth. Defaults to true.

#### (returns) `nil`

---

# `V3DLayout`

TODO

### `V3DLayout.attributes`

#### (type) `V3DLayoutAttribute[]`

TODO

### `V3DLayout.private`

#### (type) `attribute_lookup` { [`string]:` `integer` | `nil` }

TODO

### `V3DLayout.vertex_stride`

#### (type) `integer`

TODO

### `V3DLayout.face_stride`

#### (type) `integer`

TODO

## `V3DLayout:add_vertex_attribute()`

TODO

```lua
function V3DLayout:add_vertex_attribute(name, size, is_numeric): V3DLayout
```

#### (parameter) `name` :  `string`

#### (parameter) `size` :  `integer`

#### (parameter) `is_numeric` :  `true` | `false`

#### (returns) [`V3DLayout`](#v3dlayout)

## `V3DLayout:add_face_attribute()`

TODO

```lua
function V3DLayout:add_face_attribute(name, size): V3DLayout
```

#### (parameter) `name` :  `string`

#### (parameter) `size` :  `integer`

#### (returns) [`V3DLayout`](#v3dlayout)

## `V3DLayout:drop_attribute()`

TODO

```lua
function V3DLayout:drop_attribute(attribute): V3DLayout
```

#### (parameter) `attribute` :  `string` | [`V3DLayoutAttribute`](#v3dlayoutattribute)

#### (returns) [`V3DLayout`](#v3dlayout)

## `V3DLayout:has_attribute()`

TODO

```lua
function V3DLayout:has_attribute(attribute): boolean
```

#### (parameter) `attribute` :  `string` | [`V3DLayoutAttribute`](#v3dlayoutattribute)

#### (returns) `boolean`

## `V3DLayout:get_attribute()`

TODO

```lua
function V3DLayout:get_attribute(name): V3DLayoutAttribute | nil
```

#### (parameter) `name` :  `string`

#### (returns) [`V3DLayoutAttribute`](#v3dlayoutattribute) | `nil`

---

# `V3DLayoutAttribute`

TODO

### `V3DLayoutAttribute.name`

#### (type) `string`

TODO

### `V3DLayoutAttribute.size`

#### (type) `integer`

TODO

### `V3DLayoutAttribute.type`

#### (type) '`vertex'` | '`face'`

TODO

### `V3DLayoutAttribute.is_numeric`

#### (type) `boolean`

TODO

### `V3DLayoutAttribute.offset`

#### (type) `integer`

TODO

---

# `V3DGeometry`

## Extends `{ [integer]: any }`

TODO

### `V3DGeometry.layout`

#### (type) [`V3DLayout`](#v3dlayout)

TODO

### `V3DGeometry.vertices`

#### (type) `integer`

TODO

### `V3DGeometry.faces`

#### (type) `integer`

TODO

### `V3DGeometry.vertex_offset`

#### (type) `integer`

TODO

## `V3DGeometry:to_builder()`

TODO

```lua
function V3DGeometry:to_builder(): V3DGeometryBuilder
```

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

---

# `V3DGeometryBuilder`

TODO

### `V3DGeometryBuilder.layout`

#### (type) [`V3DLayout`](#v3dlayout)

TODO

### `V3DGeometryBuilder.private`

#### (type) `attribute_data` { [`string]:` `any[]` }

TODO

## `V3DGeometryBuilder:set_data()`

TODO

```lua
function V3DGeometryBuilder:set_data(attribute_name, data): V3DGeometryBuilder
```

#### (parameter) `attribute_name` :  `string`

#### (parameter) `data` :  `any[]`

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

## `V3DGeometryBuilder:append_data()`

TODO

```lua
function V3DGeometryBuilder:append_data(attribute_name, data): V3DGeometryBuilder
```

#### (parameter) `attribute_name` :  `string`

#### (parameter) `data` :  `any[]`

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

## `V3DGeometryBuilder:map()`

TODO

```lua
function V3DGeometryBuilder:map(attribute_name, fn): V3DGeometryBuilder
```

#### (parameter) `attribute_name` :  `string`

#### (parameter) `fn` :  `fun(data:`

any[]): any[]

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

## `V3DGeometryBuilder:transform()`

TODO

```lua
function V3DGeometryBuilder:transform(attribute_name, transform): V3DGeometryBuilder
```

#### (parameter) `attribute_name` :  `string`

#### (parameter) `transform` :  `nil`

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

## `V3DGeometryBuilder:insert()`

TODO

```lua
function V3DGeometryBuilder:insert(other): V3DGeometryBuilder
```

#### (parameter) `other` :  [`V3DGeometryBuilder`](#v3dgeometrybuilder)

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

## `V3DGeometryBuilder:cast()`

TODO

```lua
function V3DGeometryBuilder:cast(layout): V3DGeometryBuilder
```

#### (parameter) `layout` :  [`V3DLayout`](#v3dlayout)

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

## `V3DGeometryBuilder:build()`

TODO

```lua
function V3DGeometryBuilder:build(label): V3DGeometry
```

#### (parameter) `label` :  `string` | `nil`

#### (returns) [`V3DGeometry`](#v3dgeometry)

---

# `V3DTransform`

TODO

## `V3DTransform:combine()`

TODO

```lua
function V3DTransform:combine(transform): V3DTransform
```

#### (parameter) `transform` :  [`V3DTransform`](#v3dtransform)

#### (returns) [`V3DTransform`](#v3dtransform)

## `V3DTransform:transform()`

TODO

```lua
function V3DTransform:transform(data, translate): { [1]: number, [2]: number, [3]: number }
```

#### (parameter) `data` :  {

[1]: number, [2]: number, [3]: number }

#### (parameter) `translate` :  `boolean`

#### (returns) { [`1]:` `number,` [`2]:` `number,` [`3]:` `number` }

---

# `V3DPipeline`

A pipeline is an optimised object used to draw [`V3DGeometry`](#v3dgeometry) to a
[`V3DFramebuffer`](#v3dframebuffer) using a [`V3DCamera`](#v3dcamera). It is created using
[`V3DPipelineOptions`](#v3dpipelineoptions) which cannot change. To configure the pipeline after
creation, uniforms can be used alongside shaders. Alternatively, multiple
pipelines can be created or re-created at will according to the needs of the
application.

### `V3DPipeline.source`

#### (type) `string`

TODO

### `V3DPipeline.source_error`

#### (type) `string` | `nil`

TODO

## `V3DPipeline:render_geometry()`

Draw geometry to the framebuffer using the transforms given.

```lua
function V3DPipeline:render_geometry(geometry, fb, transform, model_transform): nil
```

#### (parameter) `geometry` :  [`V3DGeometry`](#v3dgeometry)

List of geometry to draw.

#### (parameter) `fb` :  [`V3DFramebuffer`](#v3dframebuffer)

Framebuffer to draw to.

#### (parameter) `transform` :  [`V3DTransform`](#v3dtransform)

TODO

#### (parameter) `model_transform` :  [`V3DTransform`](#v3dtransform) | `nil`

TODO

#### (returns) `nil`

## `V3DPipeline:set_uniform()`

Set a uniform value which can be accessed from shaders.

```lua
function V3DPipeline:set_uniform(name, value): nil
```

#### (parameter) `name` :  `string`

Name of the uniform. Shaders can access using `uniforms[name]`

#### (parameter) `value` :  `any`

Any value to pass to the shader.

#### (returns) `nil`

## `V3DPipeline:get_uniform()`

Get a uniform value that's been set with `set_uniform`.

```lua
function V3DPipeline:get_uniform(name): unknown
```

#### (parameter) `name` :  `string`

Name of the uniform.

#### (returns) `unknown`

---

# `V3DCullFace`

Specifies which face to cull, either the front or back face.

Aliases to:

```
1 | -1
```

See also: [`v3d.CULL_BACK_FACE`](#v3dcull_back_face), [`v3d.CULL_FRONT_FACE`](#v3dcull_front_face)

---

# `V3DUniforms`

## Extends `{ [string]: unknown }`

Pseudo-class listing the engine-provided uniform values for shaders.

---

# `V3DFragmentShader`

A fragment shader runs for every pixel being drawn, accepting the
interpolated UV coordinates of that pixel if UV interpolation is enabled in
the pipeline settings.
The shader should return a value to be written directly to the framebuffer.
Note: if `nil` is returned, no pixel is written, and the depth value is not
updated for that pixel.

`uniforms` is a table containing the values for all user-set uniforms, plus
certain special values listed under [`V3DUniforms`](#v3duniforms).

Aliases to:

```
fun(uniforms: V3DUniforms, ...: unknown): integer | nil
```

---

# `V3DVertexShader`

TODO: Currently unused.

Aliases to:

```
function
```

---

# `V3DPipelineOptions`

Pipeline options describe the settings used to create a pipeline. Most
fields are optional and have a sensible default. Not using or disabling
features may lead to a performance gain, for example disabling depth testing
or not using shaders.

### `V3DPipelineOptions.layout`

#### (type) [`V3DLayout`](#v3dlayout)

TODO

### `V3DPipelineOptions.position_attribute`

#### (type) `string` | `nil`

TODO

### `V3DPipelineOptions.colour_attribute`

#### (type) `string` | `nil`

TODO

### `V3DPipelineOptions.attributes`

#### (type) `string[]` | `nil`

Names of the attributes to interpolate values across polygons being drawn.
Only useful when using fragment shaders, and has a slight performance loss
when used. Defaults to `nil`.

### `V3DPipelineOptions.pack_attributes`

#### (type) `boolean` | `nil`

TODO

### `V3DPipelineOptions.cull_face`

#### (type) [`V3DCullFace`](#v3dcullface) | `false` | `nil`

Specify a face to cull (not draw), or false to disable face culling.
Defaults to [`v3d.CULL_BACK_FACE`](#v3dcull_back_face). This is a technique to improve
performance and should only be changed from the default when doing something
weird. For example, to not draw faces facing towards the camera, use
`cull_face = v3d.CULL_FRONT_FACE`.

### `V3DPipelineOptions.depth_store`

#### (type) `boolean` | `nil`

Whether to write the depth of drawn pixels to the depth buffer. Defaults to
true.
Slight performance gain if both this and `depth_test` are disabled.
Defaults to `true`.

### `V3DPipelineOptions.depth_test`

#### (type) `boolean` | `nil`

Whether to test the depth of candidate pixels, and only draw ones that are
closer to the camera than what's been drawn already.
Slight performance gain if both this and `depth_store` are disabled.
Defaults to `true`.

### `V3DPipelineOptions.fragment_shader`

#### (type) [`V3DFragmentShader`](#v3dfragmentshader) | `nil`

Function to run for every pixel being drawn that determines the colour of
the pixel.
Note: for the UV values passed to the fragment shader to be correct, you
need to enable UV interpolation using the `interpolate_uvs` setting.
Slight performance loss when using fragment shaders.

### `V3DPipelineOptions.pixel_aspect_ratio`

#### (type) `number` | `nil`

Aspect ratio of the pixels being drawn. For square pixels, this should be 1.
For non-square pixels, like the ComputerCraft non-subpixel characters, this
should be their width/height, for example 2/3 for non-subpixel characters.
Defaults to `1`.

