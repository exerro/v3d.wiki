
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
* [`V3DCullFace`](#v3dcullface)
* [`V3DFragmentShader`](#v3dfragmentshader)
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
* [`V3DGeometry`](#v3dgeometry)
  * [`V3DGeometry.layout`](#v3dgeometrylayout)
  * [`V3DGeometry.vertices`](#v3dgeometryvertices)
  * [`V3DGeometry.faces`](#v3dgeometryfaces)
  * [`V3DGeometry.vertex_offset`](#v3dgeometryvertex_offset)
  * [`V3DGeometry:to_builder()`](#v3dgeometryto_builder)
* [`V3DGeometryBuilder`](#v3dgeometrybuilder)
  * [`V3DGeometryBuilder.layout`](#v3dgeometrybuilderlayout)
  * [`V3DGeometryBuilder:set_data()`](#v3dgeometrybuilderset_data)
  * [`V3DGeometryBuilder:append_data()`](#v3dgeometrybuilderappend_data)
  * [`V3DGeometryBuilder:map()`](#v3dgeometrybuildermap)
  * [`V3DGeometryBuilder:transform()`](#v3dgeometrybuildertransform)
  * [`V3DGeometryBuilder:insert()`](#v3dgeometrybuilderinsert)
  * [`V3DGeometryBuilder:cast()`](#v3dgeometrybuildercast)
  * [`V3DGeometryBuilder:build()`](#v3dgeometrybuilderbuild)
* [`V3DLayout`](#v3dlayout)
  * [`V3DLayout.attributes`](#v3dlayoutattributes)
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
* [`V3DPipeline`](#v3dpipeline)
  * [`V3DPipeline.options`](#v3dpipelineoptions)
  * [`V3DPipeline.source`](#v3dpipelinesource)
  * [`V3DPipeline.source_error`](#v3dpipelinesource_error)
  * [`V3DPipeline:render_geometry()`](#v3dpipelinerender_geometry)
  * [`V3DPipeline:set_uniform()`](#v3dpipelineset_uniform)
  * [`V3DPipeline:get_uniform()`](#v3dpipelineget_uniform)
  * [`V3DPipeline:list_uniforms()`](#v3dpipelinelist_uniforms)
* [`V3DPipelineOptions`](#v3dpipelineoptions)
  * [`V3DPipelineOptions.layout`](#v3dpipelineoptionslayout)
  * [`V3DPipelineOptions.attributes`](#v3dpipelineoptionsattributes)
  * [`V3DPipelineOptions.position_attribute`](#v3dpipelineoptionsposition_attribute)
  * [`V3DPipelineOptions.colour_attribute`](#v3dpipelineoptionscolour_attribute)
  * [`V3DPipelineOptions.pack_attributes`](#v3dpipelineoptionspack_attributes)
  * [`V3DPipelineOptions.cull_face`](#v3dpipelineoptionscull_face)
  * [`V3DPipelineOptions.depth_store`](#v3dpipelineoptionsdepth_store)
  * [`V3DPipelineOptions.depth_test`](#v3dpipelineoptionsdepth_test)
  * [`V3DPipelineOptions.fragment_shader`](#v3dpipelineoptionsfragment_shader)
  * [`V3DPipelineOptions.pixel_aspect_ratio`](#v3dpipelineoptionspixel_aspect_ratio)
* [`V3DTransform`](#v3dtransform)
  * [`V3DTransform:combine()`](#v3dtransformcombine)
  * [`V3DTransform:transform()`](#v3dtransformtransform)
* [`V3DUniforms`](#v3duniforms)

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

A default layout containing just position and colour attributes.

### `v3d.UV_LAYOUT`

#### (type) [`V3DLayout`](#v3dlayout)

A layout containing just position and UV attributes, useful for textures or
other UV based rendering.

### `v3d.DEBUG_CUBE_LAYOUT`

#### (type) [`V3DLayout`](#v3dlayout)

The layout used by [`v3d.create_debug_cube`](#v3dcreate_debug_cube), containing the following
attributes:
Attribute | Type | # Components
-|-|-
`position` | numeric vertex attribute | 3
`uv` | numeric vertex attribute | 2
`colour` | face attribute | 1
`face_normal` | face attribute | 3
`face_index` | face attribute | 1
`side_index` | face attribute | 1
`side_name` | face attribute | 1

## `v3d.create_framebuffer()`

Create an empty [`V3DFramebuffer`](#v3dframebuffer) of exactly `width` x `height` pixels.

Note, for using subpixel rendering (you probably are), use
`create_framebuffer_subpixel` instead.

```lua
function v3d.create_framebuffer(width, height, label): V3DFramebuffer
```

#### (parameter) `width` :  `integer`

Width of the framebuffer in pixels

#### (parameter) `height` :  `integer`

Height of the framebuffer in pixels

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

Width of the framebuffer in full screen pixels

#### (parameter) `height` :  `integer`

Height of the framebuffer in full screen pixels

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

Initial layout, which can be changed with [`V3DGeometryBuilder.cast`](#v3dgeometrybuildercast).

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

Delta X.

#### (parameter) `dy` :  `number`

Delta Y.

#### (parameter) `dz` :  `number`

Delta Z.

#### (returns) [`V3DTransform`](#v3dtransform)

## `v3d.scale()`

Create a [`V3DTransform`](#v3dtransform) which scales (multiplies) points by
`(sx, sy, sz)` units.

```lua
function v3d.scale(sx, sy, sz): V3DTransform
```

#### (parameter) `sx` :  `number`

Scale X.

#### (parameter) `sy` :  `number`

Scale Y.

#### (parameter) `sz` :  `number`

Scale Z.

#### (returns) [`V3DTransform`](#v3dtransform)

```lua
function v3d.scale(scale): V3DTransform
```

#### (parameter) `scale` :  `number`

#### (returns) [`V3DTransform`](#v3dtransform)

## `v3d.rotate()`

Create a [`V3DTransform`](#v3dtransform) which rotates points by `(tx, ty, tz)` radians
around `(0, 0, 0)`. The order of rotation is ZXY, that is it rotates Y
first, then X, then Z.

```lua
function v3d.rotate(tx, ty, tz): V3DTransform
```

#### (parameter) `tx` :  `number`

Amount to rotate around the X axis, in radians.

#### (parameter) `ty` :  `number`

Amount to rotate around the Y axis, in radians.

#### (parameter) `tz` :  `number`

Amount to rotate around the Z axis, in radians.

#### (returns) [`V3DTransform`](#v3dtransform)

## `v3d.camera()`

Create a [`V3DTransform`](#v3dtransform) which simulates a camera. The various overloads
of this function allow you to specify the position, rotation, and FOV of the
camera. The resultant transform will apply the inverse translation and
rotation before scaling to apply the FOV.

Rotation is ZXY ordered, i.e. the inverse Y is applied first, then X, then
Z. This corresponds to pan, tilt, and roll.

```lua
function v3d.camera(x, y, z, x_rotation, y_rotation, z_rotation, fov): V3DTransform
```

#### (parameter) `x` :  `number`

X coordinate of the origin of the viewing frustum.

#### (parameter) `y` :  `number`

Y coordinate of the origin of the viewing frustum.

#### (parameter) `z` :  `number`

Z coordinate of the origin of the viewing frustum.

#### (parameter) `x_rotation` :  `number`

Rotation of the viewing frustum about the X axis.

#### (parameter) `y_rotation` :  `number`

Rotation of the viewing frustum about the Y axis.

#### (parameter) `z_rotation` :  `number`

Rotation of the viewing frustum about the Z axis.

#### (parameter) `fov` :  `number` | `nil`

Vertical field of view, i.e. the angle between the top and bottom planes of the viewing frustum. Defaults to PI / 3 (60 degrees).

#### (returns) [`V3DTransform`](#v3dtransform)

```lua
function v3d.camera(x, y, z, y_rotation, fov): V3DTransform
```

#### (parameter) `x` :  `number`

X coordinate of the origin of the viewing frustum.

#### (parameter) `y` :  `number`

Y coordinate of the origin of the viewing frustum.

#### (parameter) `z` :  `number`

Z coordinate of the origin of the viewing frustum.

#### (parameter) `y_rotation` :  `number`

Rotation of the viewing frustum about the Y axis.

#### (parameter) `fov` :  `number` | `nil`

Vertical field of view, i.e. the angle between the top and bottom planes of the viewing frustum. Defaults to PI / 3 (60 degrees).

#### (returns) [`V3DTransform`](#v3dtransform)

```lua
function v3d.camera(x, y, z): V3DTransform
```

#### (parameter) `x` :  `number`

X coordinate of the origin of the viewing frustum.

#### (parameter) `y` :  `number`

Y coordinate of the origin of the viewing frustum.

#### (parameter) `z` :  `number`

Z coordinate of the origin of the viewing frustum.

#### (returns) [`V3DTransform`](#v3dtransform)

```lua
function v3d.camera(fov): V3DTransform
```

#### (parameter) `fov` :  `number` | `nil`

Vertical field of view, i.e. the angle between the top and bottom planes of the viewing frustum. Defaults to PI / 3 (60 degrees).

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

Immutable options for the pipeline.

#### (parameter) `label` :  `string` | `nil`

Optional label for debugging

#### (returns) [`V3DPipeline`](#v3dpipeline)

## `v3d.create_texture_sampler()`

Missing documentation.

```lua
function v3d.create_texture_sampler(texture_uniform, width_uniform, height_uniform): V3DFragmentShader
```

#### (parameter) `texture_uniform` :  `string` | `nil`

Missing documentation.

#### (parameter) `width_uniform` :  `string` | `nil`

Missing documentation.

#### (parameter) `height_uniform` :  `string` | `nil`

Missing documentation.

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

Missing documentation.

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

Missing documentation.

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

Missing documentation.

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

Missing documentation.

### `V3DLayout.attributes`

#### (type) `V3DLayoutAttribute[]`

Missing documentation.

### `V3DLayout.vertex_stride`

#### (type) `integer`

Missing documentation.

### `V3DLayout.face_stride`

#### (type) `integer`

Missing documentation.

## `V3DLayout:add_vertex_attribute()`

Missing documentation.

```lua
function V3DLayout:add_vertex_attribute(name, size, is_numeric): V3DLayout
```

#### (parameter) `name` :  `string`

Missing documentation.

#### (parameter) `size` :  `integer`

Missing documentation.

#### (parameter) `is_numeric` :  `true` | `false`

Missing documentation.

#### (returns) [`V3DLayout`](#v3dlayout)

## `V3DLayout:add_face_attribute()`

Missing documentation.

```lua
function V3DLayout:add_face_attribute(name, size): V3DLayout
```

#### (parameter) `name` :  `string`

Missing documentation.

#### (parameter) `size` :  `integer`

Missing documentation.

#### (returns) [`V3DLayout`](#v3dlayout)

## `V3DLayout:drop_attribute()`

Missing documentation.

```lua
function V3DLayout:drop_attribute(attribute): V3DLayout
```

#### (parameter) `attribute` :  `string` | [`V3DLayoutAttribute`](#v3dlayoutattribute)

Missing documentation.

#### (returns) [`V3DLayout`](#v3dlayout)

## `V3DLayout:has_attribute()`

Missing documentation.

```lua
function V3DLayout:has_attribute(attribute): boolean
```

#### (parameter) `attribute` :  `string` | [`V3DLayoutAttribute`](#v3dlayoutattribute)

Missing documentation.

#### (returns) `boolean`

## `V3DLayout:get_attribute()`

Missing documentation.

```lua
function V3DLayout:get_attribute(name): V3DLayoutAttribute | nil
```

#### (parameter) `name` :  `string`

Missing documentation.

#### (returns) [`V3DLayoutAttribute`](#v3dlayoutattribute) | `nil`

---

# `V3DLayoutAttribute`

An attribute in a layout. Attributes represent a unit of data that can form
vertices or faces of geometry. For example, "position" might be an
attribute, as well as "colour" or "uv". Attributes have a number of fields
that describe how much information is stored, and how it may be used.

### `V3DLayoutAttribute.name`

#### (type) `string`

Name of the attribute.

### `V3DLayoutAttribute.size`

#### (type) `integer`

Number of components in this attribute, e.g. 3D position would have a size
of `3`.

### `V3DLayoutAttribute.type`

#### (type) '`vertex`' | '`face`'

Whether this attribute has data stored per-vertex or per-face. Per-vertex
attributes can have a unique for each vertex of every triangle in geometry.
Per-face attributes have a single value for each triangle in geometry.

### `V3DLayoutAttribute.is_numeric`

#### (type) `boolean`

Applies only to vertex attributes. Numeric vertex attributes can be
transformed and interpolated by the library.

Note, this isn't enforced by the library, i.e. there is no explicit type
checking or validation applied by default. This is a flag that can be used
by debuggers and validators.

### `V3DLayoutAttribute.offset`

#### (type) `integer`

Sum of the sizes of previous attributes of the same type.

---

# `V3DGeometry`

## Extends `{ [integer]: any }`

[`V3DGeometry`](#v3dgeometry) stores the data for shapes and triangles in an optimised
format determined by its `layout`. Data is stored as a contiguous array of
unpacked attribute components. [`V3DPipeline`](#v3dpipeline)s are then specifically
compiled to draw geometry of a specific layout as quickly as possible.

Use [`V3DGeometryBuilder.build`](#v3dgeometrybuilderbuild) to create a geometry instance.

### `V3DGeometry.layout`

#### (type) [`V3DLayout`](#v3dlayout)

[`V3DLayout`](#v3dlayout) of this geometry, which defines the format data is stored in.

### `V3DGeometry.vertices`

#### (type) `integer`

Number of vertices contained within this geometry.

### `V3DGeometry.faces`

#### (type) `integer`

Number of faces contained within this geometry.

### `V3DGeometry.vertex_offset`

#### (type) `integer`

Offset of the first vertex data. An offset of `0` would mean the first
vertex starts from index `1`.

## `V3DGeometry:to_builder()`

Convert this geometry back into a builder so it can be modified or
transformed.

```lua
function V3DGeometry:to_builder(): V3DGeometryBuilder
```

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

---

# `V3DGeometryBuilder`

Object used to build [`V3DGeometry`](#v3dgeometry) instances. [`V3DGeometry`](#v3dgeometry) is stored
in an optimised format which depends on its layout and is an implementation
detail of the library. As a result, we use geometry builders to pass data
for our geometry with a well-defined interface, and then build that to bake
it into the optimised format.

Geometry builders let us set data for individual attributes, or append
vertices and faces in one go.

See [`V3DGeometryBuilder.set_data`](#v3dgeometrybuilderset_data), [`V3DGeometryBuilder.cast`](#v3dgeometrybuildercast),
[`V3DGeometryBuilder.build`](#v3dgeometrybuilderbuild).

### `V3DGeometryBuilder.layout`

#### (type) [`V3DLayout`](#v3dlayout)

Layout of this geometry builder, used when building the geometry using
[`V3DGeometryBuilder.build`](#v3dgeometrybuilderbuild). Can be changed with
[`V3DGeometryBuilder.cast`](#v3dgeometrybuildercast).

## `V3DGeometryBuilder:set_data()`

Set the data for an attribute, replacing any existing data.

See also: [`V3DGeometryBuilder.append_data`](#v3dgeometrybuilderappend_data)

```lua
function V3DGeometryBuilder:set_data(attribute_name, data): V3DGeometryBuilder
```

#### (parameter) `attribute_name` :  `string`

Name of the attribute to set the data for.

#### (parameter) `data` :  `any[]`

New data, which replaces any existing data.

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

## `V3DGeometryBuilder:append_data()`

Append data to the end of the existing data for an attribute.

See also: [`V3DGeometryBuilder.set_data`](#v3dgeometrybuilderset_data)

```lua
function V3DGeometryBuilder:append_data(attribute_name, data): V3DGeometryBuilder
```

#### (parameter) `attribute_name` :  `string`

Name of the attribute to append data to.

#### (parameter) `data` :  `any[]`

New data to append.

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

## `V3DGeometryBuilder:map()`

Map a function to the data for an attribute. The table returned replaces the
existing data for the attribute.

Note, it's fine to return the same table and mutate it (and arguably more
performant if you do that).

```lua
function V3DGeometryBuilder:map(attribute_name, fn): V3DGeometryBuilder
```

#### (parameter) `attribute_name` :  `string`

Name of the attribute to apply `fn` to.

#### (parameter) `fn` :  `fun`(`data`: `any[]`): `any[]`

Function called with the data for this attribute, which should return the new data.

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

## `V3DGeometryBuilder:transform()`

Transform the data for `attribute_name` using the transform provided.

```lua
function V3DGeometryBuilder:transform(attribute_name, transform, translate): V3DGeometryBuilder
```

#### (parameter) `attribute_name` :  `string`

Name of the numeric, 3 component vertex attribute to transform.

#### (parameter) `transform` :  [`V3DTransform`](#v3dtransform)

Transformation to apply.

#### (parameter) `translate` :  `boolean`

Whether vertices should be translated.

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

## `V3DGeometryBuilder:insert()`

Copy the data from `other` into this geometry builder. The layout of the
other builder and this must be identical, and only data that is part of the
layout will be copied.

```lua
function V3DGeometryBuilder:insert(other): V3DGeometryBuilder
```

#### (parameter) `other` :  [`V3DGeometryBuilder`](#v3dgeometrybuilder)

Geometry builder to copy data from.

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

## `V3DGeometryBuilder:cast()`

Change the layout of this geometry builder to `layout`. There are no
requirements on the `layout` provided, and this function can be called as
many times as necessary.

Note, the layout of a geometry builder affects how geometry is constructed
when using [`V3DGeometryBuilder.build`](#v3dgeometrybuilderbuild), as well as other functions.

```lua
function V3DGeometryBuilder:cast(layout): V3DGeometryBuilder
```

#### (parameter) `layout` :  [`V3DLayout`](#v3dlayout)

Any layout to change to.

#### (returns) [`V3DGeometryBuilder`](#v3dgeometrybuilder)

## `V3DGeometryBuilder:build()`

Construct a [`V3DGeometry`](#v3dgeometry) instance using the data set in this builder.
The resultant [`V3DGeometry`](#v3dgeometry) will have the same layout as this builder;
consider using [`V3DGeometryBuilder.cast`](#v3dgeometrybuildercast) to change layouts if necessary.

```lua
function V3DGeometryBuilder:build(label): V3DGeometry
```

#### (parameter) `label` :  `string` | `nil`

Optional label for the constructed [`V3DGeometry`](#v3dgeometry) instance.

#### (returns) [`V3DGeometry`](#v3dgeometry)

---

# `V3DTransform`

A transform is an object representing a transformation which can be applied
to 3D positions and directions. Transforms are capable of things like
translation, rotation, and scaling. Internally, they represent the first 3
rows of a row-major 4x4 matrix. The last row is dropped for performance
reasons, but is assumed to equal `[0, 0, 0, 1]` at all times.

Note, there are numerous constructors for [`V3DTransform`](#v3dtransform):
* [`v3d.identity`](#v3didentity)
* [`v3d.translate`](#v3dtranslate)
* [`v3d.scale`](#v3dscale)
* [`v3d.rotate`](#v3drotate)
* [`v3d.camera`](#v3dcamera)

## `V3DTransform:combine()`

Combine this transform with another, returning a transform which first
applies the 2nd transform, and then this one.

```lua
local result = transform_a:combine(transform_b)
-- result is a transform which will first apply transform_b, then
-- transform_a
```

Note: you can also use the `*` operator to combine transforms:

```lua
local result = transform_a * transform_b
```

```lua
function V3DTransform:combine(transform): V3DTransform
```

#### (parameter) `transform` :  [`V3DTransform`](#v3dtransform)

Other transform which will be applied first.

#### (returns) [`V3DTransform`](#v3dtransform)

## `V3DTransform:transform()`

Apply this transformation to the data provided, returning a new table with
the modified X, Y, and Z position components.

```lua
function V3DTransform:transform(data, translate): { [1]: number, [2]: number, [3]: number }
```

#### (parameter) `data` :  { [1]: `number`, [2]: `number`, [3]: `number` }

Data to be transformed.

#### (parameter) `translate` :  `boolean`

Whether to apply translation. If false, only linear transformations like scaling and rotation will be applied.

#### (returns) { [1]: `number`, [2]: `number`, [3]: `number` }

---

# `V3DPipeline`

A pipeline is an optimised object used to draw [`V3DGeometry`](#v3dgeometry) to a
[`V3DFramebuffer`](#v3dframebuffer) using a [`V3DTransform`](#v3dtransform). It is created using
[`V3DPipelineOptions`](#v3dpipelineoptions) which cannot change. To configure the pipeline after
creation, uniforms can be used alongside shaders. Alternatively, multiple
pipelines can be created or re-created at will according to the needs of the
application.

### `V3DPipeline.options`

#### (type) [`V3DPipelineOptions`](#v3dpipelineoptions)

Options that the pipeline is using. Note that this differs to the ones it
was created with, as these options will have defaults applied etc.

### `V3DPipeline.source`

#### (type) `string`

Source code used to load the pipeline's `render_geometry` function.

### `V3DPipeline.source_error`

#### (type) `string` | `nil`

The syntax error in this pipeline's source code, if present. Note: if this
field is not `nil`, the pipeline will not be usable. However, this need not
be explicitly handled by the application as such an error would indicate a
bug in v3d. This field exists so that debuggers can access the error
message.

## `V3DPipeline:render_geometry()`

Draw geometry to the framebuffer using the transforms given.

```lua
function V3DPipeline:render_geometry(geometry, framebuffer, transform, model_transform): nil
```

#### (parameter) `geometry` :  [`V3DGeometry`](#v3dgeometry)

List of geometry to draw.

#### (parameter) `framebuffer` :  [`V3DFramebuffer`](#v3dframebuffer)

Framebuffer to draw to.

#### (parameter) `transform` :  [`V3DTransform`](#v3dtransform)

Transform applied to all vertices.

#### (parameter) `model_transform` :  [`V3DTransform`](#v3dtransform) | `nil`

Transform applied to all vertices before `transform`, if specified.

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

## `V3DPipeline:list_uniforms()`

Get a list of uniform names that have been set with `set_uniform`.

```lua
function V3DPipeline:list_uniforms(): string[]
```

#### (returns) `string[]`

---

# `V3DCullFace`

## Extends `1 | -1`

Specifies which face to cull, either the front or back face.

See also: [`v3d.CULL_FRONT_FACE`](#v3dcull_front_face), [`v3d.CULL_BACK_FACE`](#v3dcull_back_face)

---

# `V3DUniforms`

## Extends `{ [string]: unknown }`

Pseudo-class listing the engine-provided uniform values for shaders.

---

# `V3DFragmentShader`

## Extends `fun(uniforms: V3DUniforms, ...: unknown): integer | nil`

A fragment shader runs for every pixel being drawn, accepting the
interpolated UV coordinates of that pixel if UV interpolation is enabled in
the pipeline settings.
The shader should return a value to be written directly to the framebuffer.
Note: if `nil` is returned, no pixel is written, and the depth value is not
updated for that pixel.

`uniforms` is a table containing the values for all user-set uniforms, plus
certain special values listed under [`V3DUniforms`](#v3duniforms).

---

# `V3DPipelineOptions`

Pipeline options describe the settings used to create a pipeline. Most
fields are optional and have a sensible default. Not using or disabling
features may lead to a performance gain, for example disabling depth testing
or not using shaders.

### `V3DPipelineOptions.layout`

#### (type) [`V3DLayout`](#v3dlayout)

Layout of the [`V3DGeometry`](#v3dgeometry) that this pipeline is compatible with. A
pipeline cannot draw geometry of other layouts, and cannot change its
layout. This parameter is not optional.

### `V3DPipelineOptions.attributes`

#### (type) `string[]` | `nil`

Names of the attributes to interpolate values across polygons being drawn.
Only useful when using fragment shaders, and has a slight performance loss
when used. Defaults to `nil`.

### `V3DPipelineOptions.position_attribute`

#### (type) `string` | `nil`

Optional attribute to specify which attribute vertex positions are stored
in. Must be a numeric, 3 component vertex attribute. Defaults to
`'position'`.

### `V3DPipelineOptions.colour_attribute`

#### (type) `string` | `nil`

If specified, this option tells v3d to use the given attribute as a "colour"
attribute to draw a fixed colour per polygon. Note: this should not be used
with fragment shaders, as it will do nothing.

Defaults to `nil`, meaning the fragment shader or 'white' is used to draw
pixels.

### `V3DPipelineOptions.pack_attributes`

#### (type) `boolean` | `nil`

Whether the fragment shader should receive attributes packed in a table.
Defaults to `true`.

When packed, the 2nd parameter to the fragment shader is a table where the
attribute name is the key to a list of attribute component values. For
example, to access UVs, you might use `attr.uv[1]` and `attr.uv[2]`.

When unpacked, each component of each attribute is passed as an individual
parameter, based on the order the attributes are specified in `attributes`.
For example, to access UVs and colour with `attributes = { 'colour', 'uv' }`
you would have the parameters `(uniforms, colour1, uv1, uv2)` for your
fragment shader.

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

