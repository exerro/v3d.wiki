
# Index

* [`v3d`](#v3d)
  * [`v3d.create_debug_cube()`](#v3dcreate_debug_cube)
  * [`v3d.create_texture_sampler()`](#v3dcreate_texture_sampler)
  * [`v3d.create_format()`](#v3dcreate_format)
  * [`v3d.create_framebuffer()`](#v3dcreate_framebuffer)
  * [`v3d.create_framebuffer_subpixel()`](#v3dcreate_framebuffer_subpixel)
  * [`v3d.create_layout()`](#v3dcreate_layout)
  * [`v3d.create_geometry_builder()`](#v3dcreate_geometry_builder)
  * [`v3d.identity()`](#v3didentity)
  * [`v3d.translate()`](#v3dtranslate)
  * [`v3d.scale()`](#v3dscale)
  * [`v3d.rotate()`](#v3drotate)
  * [`v3d.camera()`](#v3dcamera)
  * [`v3d.create_pipeline()`](#v3dcreate_pipeline)
  * [`v3d.create_shaded_pipeline()`](#v3dcreate_shaded_pipeline)
  * [`v3d.create_flat_pipeline()`](#v3dcreate_flat_pipeline)
* [`CCTermAPI`](#cctermapi)
* [`V3DAttachment`](#v3dattachment)
* [`V3DAttachmentName`](#v3dattachmentname)
* [`V3DAttachmentType`](#v3dattachmenttype)
* [`V3DAttribute`](#v3dattribute)
* [`V3DAttributeName`](#v3dattributename)
* [`V3DCommonPipelineOptions`](#v3dcommonpipelineoptions)
* [`V3DCullFace`](#v3dcullface)
* [`V3DFlatPipelineOptions`](#v3dflatpipelineoptions)
* [`V3DFormat`](#v3dformat)
  * [`V3DFormat:add_attachment()`](#v3dformatadd_attachment)
  * [`V3DFormat:drop_attachment()`](#v3dformatdrop_attachment)
  * [`V3DFormat:has_attachment()`](#v3dformathas_attachment)
  * [`V3DFormat:get_attachment()`](#v3dformatget_attachment)
* [`V3DFragmentShader`](#v3dfragmentshader)
* [`V3DFramebuffer`](#v3dframebuffer)
  * [`V3DFramebuffer:get_buffer()`](#v3dframebufferget_buffer)
  * [`V3DFramebuffer:clear()`](#v3dframebufferclear)
  * [`V3DFramebuffer:blit_term_subpixel()`](#v3dframebufferblit_term_subpixel)
  * [`V3DFramebuffer:blit_term_subpixel_depth()`](#v3dframebufferblit_term_subpixel_depth)
  * [`V3DFramebuffer:blit_graphics()`](#v3dframebufferblit_graphics)
  * [`V3DFramebuffer:blit_graphics_depth()`](#v3dframebufferblit_graphics_depth)
* [`V3DGeometry`](#v3dgeometry)
  * [`V3DGeometry:to_builder()`](#v3dgeometryto_builder)
* [`V3DGeometryBuilder`](#v3dgeometrybuilder)
  * [`V3DGeometryBuilder:set_data()`](#v3dgeometrybuilderset_data)
  * [`V3DGeometryBuilder:append_data()`](#v3dgeometrybuilderappend_data)
  * [`V3DGeometryBuilder:map()`](#v3dgeometrybuildermap)
  * [`V3DGeometryBuilder:transform()`](#v3dgeometrybuildertransform)
  * [`V3DGeometryBuilder:insert()`](#v3dgeometrybuilderinsert)
  * [`V3DGeometryBuilder:cast()`](#v3dgeometrybuildercast)
  * [`V3DGeometryBuilder:build()`](#v3dgeometrybuilderbuild)
* [`V3DLayout`](#v3dlayout)
  * [`V3DLayout:add_vertex_attribute()`](#v3dlayoutadd_vertex_attribute)
  * [`V3DLayout:add_face_attribute()`](#v3dlayoutadd_face_attribute)
  * [`V3DLayout:drop_attribute()`](#v3dlayoutdrop_attribute)
  * [`V3DLayout:has_attribute()`](#v3dlayouthas_attribute)
  * [`V3DLayout:get_attribute()`](#v3dlayoutget_attribute)
* [`V3DPackedFragmentShader`](#v3dpackedfragmentshader)
* [`V3DPipeline`](#v3dpipeline)
  * [`V3DPipeline:render_geometry()`](#v3dpipelinerender_geometry)
  * [`V3DPipeline:set_uniform()`](#v3dpipelineset_uniform)
  * [`V3DPipeline:get_uniform()`](#v3dpipelineget_uniform)
  * [`V3DPipeline:list_uniforms()`](#v3dpipelinelist_uniforms)
* [`V3DPipelineOptions`](#v3dpipelineoptions)
* [`V3DShadedPipelineOptions`](#v3dshadedpipelineoptions)
* [`V3DStatistics`](#v3dstatistics)
* [`V3DStatisticsOptions`](#v3dstatisticsoptions)
* [`V3DTransform`](#v3dtransform)
  * [`V3DTransform:combine()`](#v3dtransformcombine)
  * [`V3DTransform:transform()`](#v3dtransformtransform)
  * [`V3DTransform:inverse()`](#v3dtransforminverse)
* [`V3DUniforms`](#v3duniforms)
* [`V3DUnpackedFragmentShader`](#v3dunpackedfragmentshader)

---

# `v3d`

V3D library instance. Used to create all objects for rendering, and refer to
enum values.

## Fields

Name | Type | Description
-|-|-
`CULL_FRONT_FACE` | [`V3DCullFace`](#v3dcullface) | Specify to cull (not draw) the front face (facing towards the camera).
`CULL_BACK_FACE` | [`V3DCullFace`](#v3dcullface) | Specify to cull (not draw) the back face (facing away from the camera).
`COLOUR_FORMAT` | [`V3DFormat`](#v3dformat) | Framebuffer format with just a colour attachment.
`COLOUR_DEPTH_FORMAT` | [`V3DFormat`](#v3dformat) | Framebuffer format with colour and depth attachments.
`DEFAULT_LAYOUT` | [`V3DLayout`](#v3dlayout) | A default layout containing just position and colour attributes.
`UV_LAYOUT` | [`V3DLayout`](#v3dlayout) | A layout containing just position and UV attributes, useful for textures or other UV based rendering.
`DEBUG_CUBE_LAYOUT` | [`V3DLayout`](#v3dlayout) | The layout used by [`v3d.create_debug_cube`](#v3dcreate_debug_cube), containing the following attributes:<br> `position` - numeric vertex attribute - 3 components<br> `uv` - numeric vertex attribute - 2 components<br> `colour` - face attribute - 1 components<br> `face_normal` - face attribute - 3 components<br> `face_index` - face attribute - 1 components<br> `side_index` - face attribute - 1 components<br> `side_name` - face attribute - 1 components

## Functions

### `v3d.create_debug_cube()`

Create a [`V3DGeometryBuilder`](#v3dgeometrybuilder) cube in the [`v3d.DEBUG_CUBE_LAYOUT`](#v3ddebug_cube_layout)
layout.

#### Signature

```lua
function v3d.create_debug_cube(cx, cy, cz, size): V3DGeometryBuilder
```

#### Parameters

Name | Type | Description
-|-|-
`cx` | `number`  \| `nil`  | Centre X coordinate of the cube.
`cy` | `number`  \| `nil`  | Centre Y coordinate of the cube.
`cz` | `number`  \| `nil`  | Centre Z coordinate of the cube.
`size` | `number`  \| `nil`  | Distance between opposide faces of the cube.

#### Returns [`V3DGeometryBuilder`](#v3dgeometrybuilder)

### `v3d.create_texture_sampler()`

Missing documentation.

#### Signature

```lua
function v3d.create_texture_sampler(texture_uniform, width_uniform, height_uniform): V3DFragmentShader
```

#### Parameters

Name | Type | Description
-|-|-
`texture_uniform` | `string`  \| `nil`  | Missing documentation.
`width_uniform` | `string`  \| `nil`  | Missing documentation.
`height_uniform` | `string`  \| `nil`  | Missing documentation.

#### Returns [`V3DFragmentShader`](#v3dfragmentshader)

### `v3d.create_format()`

Create an empty [`V3DFormat`](#v3dformat).
See also: [`v3d.COLOUR`](#v3dcolour), [`v3d.COLOUR_DEPTH_FORMAT`](#v3dcolour_depth_format)

#### Signature

```lua
function v3d.create_format(): V3DFormat
```

#### Parameters

This function has no parameters.

#### Returns [`V3DFormat`](#v3dformat)

### `v3d.create_framebuffer()`

Create an empty [`V3DFramebuffer`](#v3dframebuffer) of exactly `width` x `height` pixels.

Note, for using subpixel rendering (you probably are), use
`create_framebuffer_subpixel` instead.

#### Signature

```lua
function v3d.create_framebuffer(format, width, height, label): V3DFramebuffer
```

#### Parameters

Name | Type | Description
-|-|-
`format` | [`V3DFormat`](#v3dformat) | Format of the framebuffer, i.e. what data it contains.
`width` | `integer`  | Width of the framebuffer in pixels
`height` | `integer`  | Height of the framebuffer in pixels
`label` | `string`  \| `nil`  | Optional label for debugging

#### Returns [`V3DFramebuffer`](#v3dframebuffer)

### `v3d.create_framebuffer_subpixel()`

Create an empty [`V3DFramebuffer`](#v3dframebuffer) of exactly `width * 2` x `height * 3`
pixels, suitable for rendering subpixels.

#### Signature

```lua
function v3d.create_framebuffer_subpixel(format, width, height, label): V3DFramebuffer
```

#### Parameters

Name | Type | Description
-|-|-
`format` | [`V3DFormat`](#v3dformat) | Format of the framebuffer, i.e. what data it contains.
`width` | `integer`  | Width of the framebuffer in full screen pixels
`height` | `integer`  | Height of the framebuffer in full screen pixels
`label` | `string`  \| `nil`  | Optional label for debugging

#### Returns [`V3DFramebuffer`](#v3dframebuffer)

### `v3d.create_layout()`

Create an empty [`V3DLayout`](#v3dlayout).

#### Signature

```lua
function v3d.create_layout(): V3DLayout
```

#### Parameters

This function has no parameters.

#### Returns [`V3DLayout`](#v3dlayout)

### `v3d.create_geometry_builder()`

Create an empty [`V3DGeometryBuilder`](#v3dgeometrybuilder) with the given layout.

#### Signature

```lua
function v3d.create_geometry_builder(layout): V3DGeometryBuilder
```

#### Parameters

Name | Type | Description
-|-|-
`layout` | [`V3DLayout`](#v3dlayout) | Initial layout, which can be changed with [`V3DGeometryBuilder.cast`](#v3dgeometrybuildercast).

#### Returns [`V3DGeometryBuilder`](#v3dgeometrybuilder)

### `v3d.identity()`

Create a [`V3DTransform`](#v3dtransform) which has no effect.

#### Signature

```lua
function v3d.identity(): V3DTransform
```

#### Parameters

This function has no parameters.

#### Returns [`V3DTransform`](#v3dtransform)

### `v3d.translate()`

Create a [`V3DTransform`](#v3dtransform) which translates points by `(dx, dy, dz)` units.
Note: the `translate` parameter of [`V3DTransform.transform`](#v3dtransformtransform) must be true
for this to have any effect.

#### Signature

```lua
function v3d.translate(dx, dy, dz): V3DTransform
```

#### Parameters

Name | Type | Description
-|-|-
`dx` | `number`  | Delta X.
`dy` | `number`  | Delta Y.
`dz` | `number`  | Delta Z.

#### Returns [`V3DTransform`](#v3dtransform)

### `v3d.scale()`

Create a [`V3DTransform`](#v3dtransform) which scales (multiplies) points by
`(sx, sy, sz)` units.

#### Signature

```lua
function v3d.scale(sx, sy, sz): V3DTransform
```

#### Parameters

Name | Type | Description
-|-|-
`sx` | `number`  | Scale X.
`sy` | `number`  | Scale Y.
`sz` | `number`  | Scale Z.

#### Returns [`V3DTransform`](#v3dtransform)

#### Signature

```lua
function v3d.scale(scale): V3DTransform
```

#### Parameters

Name | Type | Description
-|-|-
`scale` | `number`  | 

#### Returns [`V3DTransform`](#v3dtransform)

### `v3d.rotate()`

Create a [`V3DTransform`](#v3dtransform) which rotates points by `(tx, ty, tz)` radians
around `(0, 0, 0)`. The order of rotation is ZXY, that is it rotates Y
first, then X, then Z.

#### Signature

```lua
function v3d.rotate(tx, ty, tz): V3DTransform
```

#### Parameters

Name | Type | Description
-|-|-
`tx` | `number`  | Amount to rotate around the X axis, in radians.
`ty` | `number`  | Amount to rotate around the Y axis, in radians.
`tz` | `number`  | Amount to rotate around the Z axis, in radians.

#### Returns [`V3DTransform`](#v3dtransform)

### `v3d.camera()`

Create a [`V3DTransform`](#v3dtransform) which simulates a camera. The various overloads
of this function allow you to specify the position, rotation, and FOV of the
camera. The resultant transform will apply the inverse translation and
rotation before scaling to apply the FOV.

Rotation is ZXY ordered, i.e. the inverse Y is applied first, then X, then
Z. This corresponds to pan, tilt, and roll.

#### Signature

```lua
function v3d.camera(x, y, z, x_rotation, y_rotation, z_rotation, fov): V3DTransform
```

#### Parameters

Name | Type | Description
-|-|-
`x` | `number`  | X coordinate of the origin of the viewing frustum.
`y` | `number`  | Y coordinate of the origin of the viewing frustum.
`z` | `number`  | Z coordinate of the origin of the viewing frustum.
`x_rotation` | `number`  | Rotation of the viewing frustum about the X axis.
`y_rotation` | `number`  | Rotation of the viewing frustum about the Y axis.
`z_rotation` | `number`  | Rotation of the viewing frustum about the Z axis.
`fov` | `number`  \| `nil`  | Vertical field of view, i.e. the angle between the top and bottom planes of the viewing frustum. Defaults to PI / 3 (60 degrees).

#### Returns [`V3DTransform`](#v3dtransform)

#### Signature

```lua
function v3d.camera(x, y, z, y_rotation, fov): V3DTransform
```

#### Parameters

Name | Type | Description
-|-|-
`x` | `number`  | X coordinate of the origin of the viewing frustum.
`y` | `number`  | Y coordinate of the origin of the viewing frustum.
`z` | `number`  | Z coordinate of the origin of the viewing frustum.
`y_rotation` | `number`  | Rotation of the viewing frustum about the Y axis.
`fov` | `number`  \| `nil`  | Vertical field of view, i.e. the angle between the top and bottom planes of the viewing frustum. Defaults to PI / 3 (60 degrees).

#### Returns [`V3DTransform`](#v3dtransform)

#### Signature

```lua
function v3d.camera(x, y, z): V3DTransform
```

#### Parameters

Name | Type | Description
-|-|-
`x` | `number`  | X coordinate of the origin of the viewing frustum.
`y` | `number`  | Y coordinate of the origin of the viewing frustum.
`z` | `number`  | Z coordinate of the origin of the viewing frustum.

#### Returns [`V3DTransform`](#v3dtransform)

#### Signature

```lua
function v3d.camera(fov): V3DTransform
```

#### Parameters

Name | Type | Description
-|-|-
`fov` | `number`  \| `nil`  | Vertical field of view, i.e. the angle between the top and bottom planes of the viewing frustum. Defaults to PI / 3 (60 degrees).

#### Returns [`V3DTransform`](#v3dtransform)

### `v3d.create_pipeline()`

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

#### Signature

```lua
function v3d.create_pipeline(options, label): V3DPipeline
```

#### Parameters

Name | Type | Description
-|-|-
`options` | [`V3DPipelineOptions`](#v3dpipelineoptions) | Immutable options for the pipeline.
`label` | `string`  \| `nil`  | Optional label for debugging

#### Returns [`V3DPipeline`](#v3dpipeline)

### `v3d.create_shaded_pipeline()`

Create a [`V3DPipeline`](#v3dpipeline) with the given options. Options can be omitted to
use defaults, and any field within the options can also be omitted to use
defaults.

Example usage:
```lua
TODO
```

#### Signature

```lua
function v3d.create_shaded_pipeline(options, label): V3DPipeline
```

#### Parameters

Name | Type | Description
-|-|-
`options` | [`V3DShadedPipelineOptions`](#v3dshadedpipelineoptions) | Immutable options for the pipeline.
`label` | `string`  \| `nil`  | Optional label for debugging

#### Returns [`V3DPipeline`](#v3dpipeline)

### `v3d.create_flat_pipeline()`

Create a [`V3DPipeline`](#v3dpipeline) with the given options. Options can be omitted to
use defaults, and any field within the options can also be omitted to use
defaults.

Example usage:
```lua
TODO
```

#### Signature

```lua
function v3d.create_flat_pipeline(options, label): V3DPipeline
```

#### Parameters

Name | Type | Description
-|-|-
`options` | [`V3DFlatPipelineOptions`](#v3dflatpipelineoptions) | Immutable options for the pipeline.
`label` | `string`  \| `nil`  | Optional label for debugging

#### Returns [`V3DPipeline`](#v3dpipeline)

---

# `V3DAttachmentName`

## Alias of `string` 

Name of an attachment. Should be a string matching the following Lua
pattern: `[a-zA-Z][a-zA-Z0-9_]*`.

---

# `V3DAttachmentType`

## Alias of `'palette-index'` | `'exp-palette-index'` | `'depth-reciprocal'` | `'any-numeric'` | `'any'`

Missing documentation.

---

# `V3DAttachment`

Missing documentation.

## Fields

Name | Type | Description
-|-|-
`name` | [`V3DAttachmentName`](#v3dattachmentname) | Missing documentation.
`type` | [`V3DAttachmentType`](#v3dattachmenttype) | Missing documentation.
`components` | `integer`  | Missing documentation.

## Functions

This type has no functions.

---

# `V3DFormat`

Missing documentation.

## Fields

Name | Type | Description
-|-|-
`attachments` | [`V3DAttachment`](#v3dattachment)`[]` | Missing documentation.

## Functions

### `V3DFormat:add_attachment()`

Missing documentation.

#### Signature

```lua
function V3DFormat:add_attachment(name, type, components): V3DFormat
```

#### Parameters

Name | Type | Description
-|-|-
`name` | [`V3DAttachmentName`](#v3dattachmentname) | Missing documentation.
`type` | [`V3DAttachmentType`](#v3dattachmenttype) | Missing documentation.
`components` | `integer`  | Missing documentation.

#### Returns [`V3DFormat`](#v3dformat)

### `V3DFormat:drop_attachment()`

Missing documentation.

#### Signature

```lua
function V3DFormat:drop_attachment(attachment): V3DFormat
```

#### Parameters

Name | Type | Description
-|-|-
`attachment` | [`V3DAttachmentName`](#v3dattachmentname) \| [`V3DAttachment`](#v3dattachment) | Missing documentation.

#### Returns [`V3DFormat`](#v3dformat)

### `V3DFormat:has_attachment()`

Missing documentation.

#### Signature

```lua
function V3DFormat:has_attachment(attachment): boolean
```

#### Parameters

Name | Type | Description
-|-|-
`attachment` | [`V3DAttachmentName`](#v3dattachmentname) \| [`V3DAttachment`](#v3dattachment) | Missing documentation.

#### Returns `boolean` 

### `V3DFormat:get_attachment()`

Missing documentation.

#### Signature

```lua
function V3DFormat:get_attachment(name): V3DAttachment | nil
```

#### Parameters

Name | Type | Description
-|-|-
`name` | [`V3DAttachmentName`](#v3dattachmentname) | Missing documentation.

#### Returns [`V3DAttachment`](#v3dattachment) | `nil` 

---

# `CCTermAPI`

## Alias of {}

ComputerCraft native terminal objects, for example `term` or `window`
objects.

---

# `V3DFramebuffer`

Stores the per-pixel data for rendered triangles.

## Fields

Name | Type | Description
-|-|-
`format` | [`V3DFormat`](#v3dformat) | Format of the framebuffer which determines which data the framebuffer stores.
`width` | `integer`  | Width of the framebuffer in pixels. Note, if you're using subpixel rendering, this includes the subpixels, e.g. a 51x19 screen would have a width of 102 pixels in its framebuffer.
`height` | `integer`  | Height of the framebuffer in pixels. Note, if you're using subpixel rendering, this includes the subpixels, e.g. a 51x19 screen would have a height of 57 pixels in its framebuffer.

## Functions

### `V3DFramebuffer:get_buffer()`

Get the data for a given attachment

#### Signature

```lua
function V3DFramebuffer:get_buffer(attachment): unknown[]
```

#### Parameters

Name | Type | Description
-|-|-
`attachment` | [`V3DAttachmentName`](#v3dattachmentname) | Missing documentation.

#### Returns `unknown` `[]`

### `V3DFramebuffer:clear()`

Sets the data for the entire attachment to a particular value. If `value` is
nil, a default value based on the attachment's type will be used, as
follows:
Type | Default
-|-
`palette-index` | `0`
`exp-palette-index` | `1`
`depth-reciprocal` | `0`
`any-numeric` | `0`
`any` | `false`

#### Signature

```lua
function V3DFramebuffer:clear(attachment, value): nil
```

#### Parameters

Name | Type | Description
-|-|-
`attachment` | [`V3DAttachmentName`](#v3dattachmentname) | Missing documentation.
`value` | `any`  \| `nil`  | Missing documentation.

#### Returns `nil` 

### `V3DFramebuffer:blit_term_subpixel()`

Render the framebuffer to the terminal, drawing a high resolution image
using subpixel conversion.

#### Signature

```lua
function V3DFramebuffer:blit_term_subpixel(term, attachment, dx, dy): nil
```

#### Parameters

Name | Type | Description
-|-|-
`term` | [`CCTermAPI`](#cctermapi) | CC term API, e.g. 'term', or a window object you want to draw to.
`attachment` | [`V3DAttachmentName`](#v3dattachmentname) | Missing documentation.
`dx` | `integer`  \| `nil`  | Horizontal integer pixel offset when drawing. 0 (default) means no offset.
`dy` | `integer`  \| `nil`  | Vertical integer pixel offset when drawing. 0 (default) means no offset.

#### Returns `nil` 

### `V3DFramebuffer:blit_term_subpixel_depth()`

Similar to `blit_subpixel` but draws the depth instead of colour.

#### Signature

```lua
function V3DFramebuffer:blit_term_subpixel_depth(term, dx, dy, update_palette): nil
```

#### Parameters

Name | Type | Description
-|-|-
`term` | [`CCTermAPI`](#cctermapi) | CC term API, e.g. 'term', or a window object you want to draw to.
`dx` | `integer`  \| `nil`  | Horizontal integer pixel offset when drawing. 0 (default) means no offset.
`dy` | `integer`  \| `nil`  | Vertical integer pixel offset when drawing. 0 (default) means no offset.
`update_palette` | `boolean`  \| `nil`  | Whether to update the term palette to better show depth. Defaults to true.

#### Returns `nil` 

### `V3DFramebuffer:blit_graphics()`

Missing documentation.

#### Signature

```lua
function V3DFramebuffer:blit_graphics(term, attachment, dx, dy): nil
```

#### Parameters

Name | Type | Description
-|-|-
`term` | [`CCTermAPI`](#cctermapi) | CC term API, e.g. 'term', or a window object you want to draw to.
`attachment` | [`V3DAttachmentName`](#v3dattachmentname) | Missing documentation.
`dx` | `integer`  \| `nil`  | Horizontal integer pixel offset when drawing. 0 (default) means no offset.
`dy` | `integer`  \| `nil`  | Vertical integer pixel offset when drawing. 0 (default) means no offset.

#### Returns `nil` 

### `V3DFramebuffer:blit_graphics_depth()`

Missing documentation.

#### Signature

```lua
function V3DFramebuffer:blit_graphics_depth(term, dx, dy, update_palette): nil
```

#### Parameters

Name | Type | Description
-|-|-
`term` | [`CCTermAPI`](#cctermapi) | CC term API, e.g. 'term', or a window object you want to draw to.
`dx` | `integer`  \| `nil`  | Horizontal integer pixel offset when drawing. 0 (default) means no offset.
`dy` | `integer`  \| `nil`  | Vertical integer pixel offset when drawing. 0 (default) means no offset.
`update_palette` | `boolean`  \| `nil`  | Whether to update the term palette to better show depth. Defaults to true.

#### Returns `nil` 

---

# `V3DAttributeName`

## Alias of `string` 

Name of an attribute. Should be a string matching the following Lua pattern:
`[a-zA-Z][a-zA-Z0-9_]*`.

---

# `V3DAttribute`

An attribute in a layout. Attributes represent a unit of data that can form
vertices or faces of geometry. For example, "position" might be an
attribute, as well as "colour" or "uv". Attributes have a number of fields
that describe how much information is stored, and how it may be used.

## Fields

Name | Type | Description
-|-|-
`name` | [`V3DAttributeName`](#v3dattributename) | Name of the attribute.
`size` | `integer`  | Number of components in this attribute, e.g. 3D position would have a size of `3`.
`type` | `'vertex'` \| `'face'` | Whether this attribute has data stored per-vertex or per-face. Per-vertex attributes can have a unique for each vertex of every triangle in geometry. Per-face attributes have a single value for each triangle in geometry.
`is_numeric` | `boolean`  | Applies only to vertex attributes. Numeric vertex attributes can be transformed and interpolated by the library.<br><br>Note, this isn't enforced by the library, i.e. there is no explicit type checking or validation applied by default. This is a flag that can be used by debuggers and validators.
`offset` | `integer`  | Sum of the sizes of previous attributes of the same type.

## Functions

This type has no functions.

---

# `V3DLayout`

Missing documentation.

## Fields

Name | Type | Description
-|-|-
`attributes` | [`V3DAttribute`](#v3dattribute)`[]` | Missing documentation.
`vertex_stride` | `integer`  | Missing documentation.
`face_stride` | `integer`  | Missing documentation.

## Functions

### `V3DLayout:add_vertex_attribute()`

Missing documentation.

#### Signature

```lua
function V3DLayout:add_vertex_attribute(name, size, is_numeric): V3DLayout
```

#### Parameters

Name | Type | Description
-|-|-
`name` | [`V3DAttributeName`](#v3dattributename) | Missing documentation.
`size` | `integer`  | Missing documentation.
`is_numeric` | `true`  \| `false`  | Missing documentation.

#### Returns [`V3DLayout`](#v3dlayout)

### `V3DLayout:add_face_attribute()`

Missing documentation.

#### Signature

```lua
function V3DLayout:add_face_attribute(name, size): V3DLayout
```

#### Parameters

Name | Type | Description
-|-|-
`name` | [`V3DAttributeName`](#v3dattributename) | Missing documentation.
`size` | `integer`  | Missing documentation.

#### Returns [`V3DLayout`](#v3dlayout)

### `V3DLayout:drop_attribute()`

Missing documentation.

#### Signature

```lua
function V3DLayout:drop_attribute(attribute): V3DLayout
```

#### Parameters

Name | Type | Description
-|-|-
`attribute` | [`V3DAttributeName`](#v3dattributename) \| [`V3DAttribute`](#v3dattribute) | Missing documentation.

#### Returns [`V3DLayout`](#v3dlayout)

### `V3DLayout:has_attribute()`

Missing documentation.

#### Signature

```lua
function V3DLayout:has_attribute(attribute): boolean
```

#### Parameters

Name | Type | Description
-|-|-
`attribute` | [`V3DAttributeName`](#v3dattributename) \| [`V3DAttribute`](#v3dattribute) | Missing documentation.

#### Returns `boolean` 

### `V3DLayout:get_attribute()`

Missing documentation.

#### Signature

```lua
function V3DLayout:get_attribute(name): V3DAttribute | nil
```

#### Parameters

Name | Type | Description
-|-|-
`name` | [`V3DAttributeName`](#v3dattributename) | Missing documentation.

#### Returns [`V3DAttribute`](#v3dattribute) | `nil` 

---

# `V3DGeometry`

[`V3DGeometry`](#v3dgeometry) stores the data for shapes and triangles in an optimised
format determined by its `layout`. Data is stored as a contiguous array of
unpacked attribute components. [`V3DPipeline`](#v3dpipeline)s are then specifically
compiled to draw geometry of a specific layout as quickly as possible.

Use [`V3DGeometryBuilder.build`](#v3dgeometrybuilderbuild) to create a geometry instance.

## Fields

Name | Type | Description
-|-|-
`layout` | [`V3DLayout`](#v3dlayout) | [`V3DLayout`](#v3dlayout) of this geometry, which defines the format data is stored in.
`vertices` | `integer`  | Number of vertices contained within this geometry.
`faces` | `integer`  | Number of faces contained within this geometry.
`vertex_offset` | `integer`  | Offset of the first vertex data. An offset of `0` would mean the first vertex starts from index `1`.

## Functions

### `V3DGeometry:to_builder()`

Convert this geometry back into a builder so it can be modified or
transformed.

#### Signature

```lua
function V3DGeometry:to_builder(): V3DGeometryBuilder
```

#### Parameters

This function has no parameters.

#### Returns [`V3DGeometryBuilder`](#v3dgeometrybuilder)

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

## Fields

Name | Type | Description
-|-|-
`layout` | [`V3DLayout`](#v3dlayout) | Layout of this geometry builder, used when building the geometry using [`V3DGeometryBuilder.build`](#v3dgeometrybuilderbuild). Can be changed with [`V3DGeometryBuilder.cast`](#v3dgeometrybuildercast).

## Functions

### `V3DGeometryBuilder:set_data()`

Set the data for an attribute, replacing any existing data.

See also: [`V3DGeometryBuilder.append_data`](#v3dgeometrybuilderappend_data)

#### Signature

```lua
function V3DGeometryBuilder:set_data(attribute_name, data): V3DGeometryBuilder
```

#### Parameters

Name | Type | Description
-|-|-
`attribute_name` | [`V3DAttributeName`](#v3dattributename) | Name of the attribute to set the data for.
`data` | `any` `[]` | New data, which replaces any existing data.

#### Returns [`V3DGeometryBuilder`](#v3dgeometrybuilder)

### `V3DGeometryBuilder:append_data()`

Append data to the end of the existing data for an attribute.

See also: [`V3DGeometryBuilder.set_data`](#v3dgeometrybuilderset_data)

#### Signature

```lua
function V3DGeometryBuilder:append_data(attribute_name, data): V3DGeometryBuilder
```

#### Parameters

Name | Type | Description
-|-|-
`attribute_name` | [`V3DAttributeName`](#v3dattributename) | Name of the attribute to append data to.
`data` | `any` `[]` | New data to append.

#### Returns [`V3DGeometryBuilder`](#v3dgeometrybuilder)

### `V3DGeometryBuilder:map()`

Map a function to the data for an attribute. The table returned replaces the
existing data for the attribute.

Note, it's fine to return the same table and mutate it (and arguably more
performant if you do that).

#### Signature

```lua
function V3DGeometryBuilder:map(attribute_name, fn): V3DGeometryBuilder
```

#### Parameters

Name | Type | Description
-|-|-
`attribute_name` | [`V3DAttributeName`](#v3dattributename) | Name of the attribute to apply `fn` to.
`fn` | `fun` (`data` : `any` `[]`): `any` `[]` | Function called with the data for this attribute, which should return the new data.

#### Returns [`V3DGeometryBuilder`](#v3dgeometrybuilder)

### `V3DGeometryBuilder:transform()`

Transform the data for `attribute_name` using the transform provided.

#### Signature

```lua
function V3DGeometryBuilder:transform(attribute_name, transform, translate): V3DGeometryBuilder
```

#### Parameters

Name | Type | Description
-|-|-
`attribute_name` | [`V3DAttributeName`](#v3dattributename) | Name of the numeric, 3 component vertex attribute to transform.
`transform` | [`V3DTransform`](#v3dtransform) | Transformation to apply.
`translate` | `boolean`  \| `nil`  | Whether vertices should be translated. Defaults to true unless a 4-component attribute is given, in which case vertices are translated if the 4th component is equal to 1.

#### Returns [`V3DGeometryBuilder`](#v3dgeometrybuilder)

### `V3DGeometryBuilder:insert()`

Copy the data from `other` into this geometry builder. The layout of the
other builder and this must be identical, and only data that is part of the
layout will be copied.

#### Signature

```lua
function V3DGeometryBuilder:insert(other): V3DGeometryBuilder
```

#### Parameters

Name | Type | Description
-|-|-
`other` | [`V3DGeometryBuilder`](#v3dgeometrybuilder) | Geometry builder to copy data from.

#### Returns [`V3DGeometryBuilder`](#v3dgeometrybuilder)

### `V3DGeometryBuilder:cast()`

Change the layout of this geometry builder to `layout`. There are no
requirements on the `layout` provided, and this function can be called as
many times as necessary.

Note, the layout of a geometry builder affects how geometry is constructed
when using [`V3DGeometryBuilder.build`](#v3dgeometrybuilderbuild), as well as other functions.

#### Signature

```lua
function V3DGeometryBuilder:cast(layout): V3DGeometryBuilder
```

#### Parameters

Name | Type | Description
-|-|-
`layout` | [`V3DLayout`](#v3dlayout) | Any layout to change to.

#### Returns [`V3DGeometryBuilder`](#v3dgeometrybuilder)

### `V3DGeometryBuilder:build()`

Construct a [`V3DGeometry`](#v3dgeometry) instance using the data set in this builder.
The resultant [`V3DGeometry`](#v3dgeometry) will have the same layout as this builder;
consider using [`V3DGeometryBuilder.cast`](#v3dgeometrybuildercast) to change layouts if necessary.

#### Signature

```lua
function V3DGeometryBuilder:build(label): V3DGeometry
```

#### Parameters

Name | Type | Description
-|-|-
`label` | `string`  \| `nil`  | Optional label for the constructed [`V3DGeometry`](#v3dgeometry) instance.

#### Returns [`V3DGeometry`](#v3dgeometry)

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

## Fields

This type has no fields.

## Functions

### `V3DTransform:combine()`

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

#### Signature

```lua
function V3DTransform:combine(transform): V3DTransform
```

#### Parameters

Name | Type | Description
-|-|-
`transform` | [`V3DTransform`](#v3dtransform) | Other transform which will be applied first.

#### Returns [`V3DTransform`](#v3dtransform)

### `V3DTransform:transform()`

Apply this transformation to the data provided, returning a new table with
the modified X, Y, and Z position components.

#### Signature

```lua
function V3DTransform:transform(data, translate): { [1]: number, [2]: number, [3]: number }
```

#### Parameters

Name | Type | Description
-|-|-
`data` | { [1]: `number` , [2]: `number` , [3]: `number`  } | Data to be transformed.
`translate` | `boolean`  | Whether to apply translation. If false, only linear transformations like scaling and rotation will be applied.

#### Returns { [1]: `number` , [2]: `number` , [3]: `number`  }

### `V3DTransform:inverse()`

Missing documentation.

#### Signature

```lua
function V3DTransform:inverse(): V3DTransform
```

#### Parameters

This function has no parameters.

#### Returns [`V3DTransform`](#v3dtransform)

---

# `V3DCullFace`

## Alias of 1 | -1

Specifies which face to cull, either the front or back face.

See also: [`v3d.CULL_FRONT_FACE`](#v3dcull_front_face), [`v3d.CULL_BACK_FACE`](#v3dcull_back_face)

---

# `V3DUniforms`

## Alias of { [`string` ]: `unknown`  }

Pseudo-class listing the engine-provided uniform values for shaders.

---

# `V3DPackedFragmentShader`

## Alias of `fun` (`uniforms` : [`V3DUniforms`](#v3duniforms), ...: `unknown` ): `integer`  | `nil` 

Variant of [`V3DFragmentShader`](#v3dfragmentshader) which accepts geometry attributes as an
unpacked list of parameters.

---

# `V3DUnpackedFragmentShader`

## Alias of `fun` (`uniforms` : [`V3DUniforms`](#v3duniforms), `attr_values` : { [`string` ]: `unknown` `[]` }): `integer`  | `nil` 

Variant of [`V3DFragmentShader`](#v3dfragmentshader) which accepts geometry attributes as a
packed string-keyed table of parameters.

---

# `V3DFragmentShader`

## Alias of [`V3DPackedFragmentShader`](#v3dpackedfragmentshader) | [`V3DUnpackedFragmentShader`](#v3dunpackedfragmentshader)

A fragment shader runs for every pixel being drawn, accepting the
interpolated attributes for that pixel. See
[`V3DPipelineOptions.attributes`](#v3dpipelineoptionsattributes) and
[`V3DPipelineOptions.pack_attributes`](#v3dpipelineoptionspack_attributes).
The shader should return a value to be written directly to the framebuffer.
Note: if `nil` is returned, no pixel is written, and the depth value is not
updated for that pixel.

`uniforms` is a table containing the values for all user-set uniforms, plus
certain special values listed under [`V3DUniforms`](#v3duniforms).

See: [`V3DPackedFragmentShader`](#v3dpackedfragmentshader), [`V3DUnpackedFragmentShader`](#v3dunpackedfragmentshader)

---

# `V3DStatisticsOptions`

Missing documentation.

## Fields

Name | Type | Description
-|-|-
`measure_total_time` | `boolean`  \| `nil`  | Missing documentation.
`measure_rasterize_time` | `boolean`  \| `nil`  | Missing documentation.
`count_candidate_faces` | `boolean`  \| `nil`  | Missing documentation.
`count_drawn_faces` | `boolean`  \| `nil`  | Missing documentation.
`count_culled_faces` | `boolean`  \| `nil`  | Missing documentation.
`count_clipped_faces` | `boolean`  \| `nil`  | Missing documentation.
`count_discarded_faces` | `boolean`  \| `nil`  | Missing documentation.
`count_candidate_fragments` | `boolean`  \| `nil`  | Missing documentation.
`count_fragments_occluded` | `boolean`  \| `nil`  | Missing documentation.
`count_fragments_shaded` | `boolean`  \| `nil`  | Missing documentation.
`count_fragments_discarded` | `boolean`  \| `nil`  | Missing documentation.
`count_fragments_drawn` | `boolean`  \| `nil`  | Missing documentation.

## Functions

This type has no functions.

---

# `V3DStatistics`

Missing documentation.

## Fields

Name | Type | Description
-|-|-
`total_time` | `number`  | Missing documentation.
`rasterize_time` | `number`  | Missing documentation.
`candidate_faces` | `integer`  | Missing documentation.
`drawn_faces` | `integer`  | Missing documentation.
`culled_faces` | `integer`  | Missing documentation.
`clipped_faces` | `integer`  | Missing documentation.
`discarded_faces` | `integer`  | Missing documentation.
`candidate_fragments` | `integer`  | Missing documentation.
`fragments_occluded` | `integer`  | Missing documentation.
`fragments_shaded` | `integer`  | Missing documentation.
`fragments_discarded` | `integer`  | Missing documentation.
`fragments_drawn` | `integer`  | Missing documentation.

## Functions

This type has no functions.

---

# `V3DPipelineOptions`

Pipeline options describe the settings used to create a pipeline. Most
fields are optional and have a sensible default. Not using or disabling
features may lead to a performance gain, for example disabling depth testing
or not using shaders.

## Fields

Name | Type | Description
-|-|-
`layout` | [`V3DLayout`](#v3dlayout) | Layout of the [`V3DGeometry`](#v3dgeometry) that this pipeline is compatible with. A pipeline cannot draw geometry of other layouts, and cannot change its layout. This parameter is not optional.
`attributes` | [`V3DAttributeName`](#v3dattributename)`[]` \| `nil`  | Names of the attributes to interpolate values across polygons being drawn. Only useful when using fragment shaders, and has a slight performance loss when used. Defaults to `nil`.
`position_attribute` | [`V3DAttributeName`](#v3dattributename) \| `nil`  | Optional attribute to specify which attribute vertex positions are stored in. Must be a numeric, 3 component vertex attribute. Defaults to `'position'`.
`colour_attribute` | [`V3DAttributeName`](#v3dattributename) \| `nil`  | If specified, this option tells v3d to use the given attribute as a "colour" attribute to draw a fixed colour per polygon. Note: this should not be used with fragment shaders, as it will do nothing.<br><br>Defaults to `nil`, meaning the fragment shader or 'white' is used to draw pixels.
`pack_attributes` | `boolean`  \| `nil`  | Whether the fragment shader should receive attributes packed in a table. Defaults to `true`.<br><br>When packed, the 2nd parameter to the fragment shader is a table where the attribute name is the key to a list of attribute component values. For example, to access UVs, you might use `attr.uv[1]` and `attr.uv[2]`.<br><br>When unpacked, each component of each attribute is passed as an individual parameter, based on the order the attributes are specified in `attributes`. For example, to access UVs and colour with `attributes = { 'colour', 'uv' }` you would have the parameters `(uniforms, colour1, uv1, uv2)` for your fragment shader.
`cull_face` | [`V3DCullFace`](#v3dcullface) \| `false`  \| `nil`  | Specify a face to cull (not draw), or false to disable face culling. Defaults to [`v3d.CULL_BACK_FACE`](#v3dcull_back_face). This is a technique to improve performance and should only be changed from the default when doing something weird. For example, to not draw faces facing towards the camera, use `cull_face = v3d.CULL_FRONT_FACE`.
`depth_store` | `boolean`  \| `nil`  | Whether to write the depth of drawn pixels to the depth buffer. Defaults to true. Slight performance gain if both this and `depth_test` are disabled. Defaults to `true`.
`depth_test` | `boolean`  \| `nil`  | Whether to test the depth of candidate pixels, and only draw ones that are closer to the camera than what's been drawn already. Slight performance gain if both this and `depth_store` are disabled. Defaults to `true`.
`fragment_shader` | [`V3DFragmentShader`](#v3dfragmentshader) \| `nil`  | Function to run for every pixel being drawn that determines the colour of the pixel. Note: for the UV values passed to the fragment shader to be correct, you need to enable UV interpolation using the `interpolate_uvs` setting. Slight performance loss when using fragment shaders.
`pixel_aspect_ratio` | `number`  \| `nil`  | Aspect ratio of the pixels being drawn. For square pixels, this should be 1. For non-square pixels, like the ComputerCraft non-subpixel characters, this should be their width/height, for example 2/3 for non-subpixel characters. Defaults to `1`.
`statistics` | [`V3DStatisticsOptions`](#v3dstatisticsoptions) \| `nil`  | Missing documentation.

## Functions

This type has no functions.

---

# `V3DCommonPipelineOptions`

Pipeline options describe the settings used to create a pipeline. Most
fields are optional and have a sensible default. Not using or disabling
features may lead to a performance gain, for example disabling depth testing
or not using shaders.

## Fields

Name | Type | Description
-|-|-
`format` | [`V3DFormat`](#v3dformat) | Missing documentation.
`layout` | [`V3DLayout`](#v3dlayout) | Layout of the [`V3DGeometry`](#v3dgeometry) that this pipeline is compatible with. A pipeline cannot draw geometry of other layouts, and cannot change its layout. This parameter is not optional.
`position_attribute` | [`V3DAttributeName`](#v3dattributename) | Optional attribute to specify which attribute vertex positions are stored in. Must be a numeric, 3 component vertex attribute. Defaults to `'position'`.
`cull_face` | [`V3DCullFace`](#v3dcullface) \| `false`  \| `nil`  | Specify a face to cull (not draw), or false to disable face culling. Defaults to [`v3d.CULL_BACK_FACE`](#v3dcull_back_face). This is a technique to improve performance and should only be changed from the default when doing something weird. For example, to not draw faces facing towards the camera, use `cull_face = v3d.CULL_FRONT_FACE`.
`depth_attachment` | [`V3DAttachmentName`](#v3dattachmentname) | Missing documentation.
`depth_test` | `boolean`  \| `nil`  | Whether to test the depth of candidate pixels, and only draw ones that are closer to the camera than what's been drawn already. Slight performance gain if both this and `depth_store` are disabled. Defaults to `true`.
`depth_store` | `boolean`  \| `nil`  | Whether to write the depth of drawn pixels to the depth buffer. Defaults to true. Slight performance gain if both this and `depth_test` are disabled. Defaults to `true`.
`pixel_aspect_ratio` | `number`  \| `nil`  | Aspect ratio of the pixels being drawn. For square pixels, this should be 1. For non-square pixels, like the ComputerCraft non-subpixel characters, this should be their width/height, for example 2/3 for non-subpixel characters. Defaults to `1`.
`statistics` | [`V3DStatisticsOptions`](#v3dstatisticsoptions) \| `nil`  | Missing documentation.

## Functions

This type has no functions.

---

# `V3DShadedPipelineOptions`

## Extends [`V3DCommonPipelineOptions`](#v3dcommonpipelineoptions)

Missing documentation.

## Fields

Name | Type | Description
-|-|-
`attachments` | [`V3DAttachmentName`](#v3dattachmentname)`[]` \| `nil`  | Missing documentation.
`attributes` | [`V3DAttributeName`](#v3dattributename)`[]` \| `nil`  | Names of the attributes to interpolate values across polygons being drawn. Only useful when using fragment shaders, and has a slight performance loss when used. Defaults to `nil`.
`pack_attributes` | `boolean`  \| `nil`  | Whether the fragment shader should receive attributes packed in a table. Defaults to `true`.<br><br>When packed, the 2nd parameter to the fragment shader is a table where the attribute name is the key to a list of attribute component values. For example, to access UVs, you might use `attr.uv[1]` and `attr.uv[2]`.<br><br>When unpacked, each component of each attribute is passed as an individual parameter, based on the order the attributes are specified in `attributes`. For example, to access UVs and colour with `attributes = { 'colour', 'uv' }` you would have the parameters `(uniforms, colour1, uv1, uv2)` for your fragment shader.<br><br>Note, this attribute corresponds to which of [`V3DPackedFragmentShader`](#v3dpackedfragmentshader) or [`V3DUnpackedFragmentShader`](#v3dunpackedfragmentshader) should be used when creating a pipeline.
`fragment_shader` | [`V3DFragmentShader`](#v3dfragmentshader) | Function to run for every pixel being drawn that determines the colour of the pixel. Note: for the UV values passed to the fragment shader to be correct, you need to enable UV interpolation using the `interpolate_uvs` setting. Slight performance loss when using fragment shaders.

## Functions

This type has no functions.

---

# `V3DFlatPipelineOptions`

## Extends [`V3DCommonPipelineOptions`](#v3dcommonpipelineoptions)

Missing documentation.

## Fields

Name | Type | Description
-|-|-
`colour_attachment` | [`V3DAttachmentName`](#v3dattachmentname) | Missing documentation.
`colour_attribute` | [`V3DAttributeName`](#v3dattributename) | If specified, this option tells v3d to use the given attribute as a "colour" attribute to draw a fixed colour per polygon.

## Functions

This type has no functions.

---

# `V3DPipeline`

A pipeline is an optimised object used to draw [`V3DGeometry`](#v3dgeometry) to a
[`V3DFramebuffer`](#v3dframebuffer) using a [`V3DTransform`](#v3dtransform). It is created using
[`V3DPipelineOptions`](#v3dpipelineoptions) which cannot change. To configure the pipeline after
creation, uniforms can be used alongside shaders. Alternatively, multiple
pipelines can be created or re-created at will according to the needs of the
application.

## Fields

Name | Type | Description
-|-|-
`options` | [`V3DPipelineOptions`](#v3dpipelineoptions) | Options that the pipeline is using. Note that this differs to the ones it was created with, as these options will have defaults applied etc.
`source` | `string`  | Source code used to load the pipeline's `render_geometry` function.

## Functions

### `V3DPipeline:render_geometry()`

Draw geometry to the framebuffer using the transforms given.

#### Signature

```lua
function V3DPipeline:render_geometry(geometry, framebuffer, transform, model_transform): V3DStatistics
```

#### Parameters

Name | Type | Description
-|-|-
`geometry` | [`V3DGeometry`](#v3dgeometry) | List of geometry to draw.
`framebuffer` | [`V3DFramebuffer`](#v3dframebuffer) | Framebuffer to draw to.
`transform` | [`V3DTransform`](#v3dtransform) | Transform applied to all vertices.
`model_transform` | [`V3DTransform`](#v3dtransform) \| `nil`  | Transform applied to all vertices before `transform`, if specified.

#### Returns [`V3DStatistics`](#v3dstatistics)

### `V3DPipeline:set_uniform()`

Set a uniform value which can be accessed from shaders.

#### Signature

```lua
function V3DPipeline:set_uniform(name, value): nil
```

#### Parameters

Name | Type | Description
-|-|-
`name` | `string`  | Name of the uniform. Shaders can access using `uniforms[name]`
`value` | `any`  | Any value to pass to the shader.

#### Returns `nil` 

### `V3DPipeline:get_uniform()`

Get a uniform value that's been set with `set_uniform`.

#### Signature

```lua
function V3DPipeline:get_uniform(name): unknown
```

#### Parameters

Name | Type | Description
-|-|-
`name` | `string`  | Name of the uniform.

#### Returns `unknown` 

### `V3DPipeline:list_uniforms()`

Get a list of uniform names that have been set with `set_uniform`.

#### Signature

```lua
function V3DPipeline:list_uniforms(): string[]
```

#### Parameters

This function has no parameters.

#### Returns `string` `[]`

