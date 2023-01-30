
# Index

* [`v3d`](#v3d)
  * [`v3d.CULL_FRONT_FACE`](#v3dcull_front_face)
  * [`v3d.CULL_BACK_FACE`](#v3dcull_back_face)
  * [`v3d.GEOMETRY_COLOUR`](#v3dgeometry_colour)
  * [`v3d.GEOMETRY_UV`](#v3dgeometry_uv)
  * [`v3d.GEOMETRY_COLOUR_UV`](#v3dgeometry_colour_uv)
  * [`v3d.create_framebuffer()`](#v3dcreate_framebuffer)
  * [`v3d.create_framebuffer_subpixel()`](#v3dcreate_framebuffer_subpixel)
  * [`v3d.create_camera()`](#v3dcreate_camera)
  * [`v3d.create_geometry()`](#v3dcreate_geometry)
  * [`v3d.create_debug_cube()`](#v3dcreate_debug_cube)
  * [`v3d.create_pipeline()`](#v3dcreate_pipeline)
  * [`v3d.create_texture_sampler()`](#v3dcreate_texture_sampler)
* [`V3DFramebuffer`](#v3dframebuffer)
  * [`V3DFramebuffer.width`](#v3dframebufferwidth)
  * [`V3DFramebuffer.height`](#v3dframebufferheight)
  * [`V3DFramebuffer.colour`](#v3dframebuffercolour)
  * [`V3DFramebuffer.depth`](#v3dframebufferdepth)
  * [`V3DFramebuffer:clear()`](#v3dframebufferclear)
  * [`V3DFramebuffer:blit_subpixel()`](#v3dframebufferblit_subpixel)
  * [`V3DFramebuffer:blit_subpixel_depth()`](#v3dframebufferblit_subpixel_depth)
* [`V3DCamera`](#v3dcamera)
  * [`V3DCamera.fov`](#v3dcamerafov)
  * [`V3DCamera.x`](#v3dcamerax)
  * [`V3DCamera.y`](#v3dcameray)
  * [`V3DCamera.z`](#v3dcameraz)
  * [`V3DCamera.yRotation`](#v3dcamerayrotation)
  * [`V3DCamera.xRotation`](#v3dcameraxrotation)
  * [`V3DCamera.zRotation`](#v3dcamerazrotation)
* [`V3DGeometryType`](#v3dgeometrytype)
* [`V3DGeometry`](#v3dgeometry)
  * [`V3DGeometry.type`](#v3dgeometrytype)
  * [`V3DGeometry.triangles`](#v3dgeometrytriangles)
  * [`V3DGeometry:add_colour_triangle()`](#v3dgeometryadd_colour_triangle)
  * [`V3DGeometry:add_uv_triangle()`](#v3dgeometryadd_uv_triangle)
  * [`V3DGeometry:add_colour_uv_triangle()`](#v3dgeometryadd_colour_uv_triangle)
  * [`V3DGeometry:rotate_y()`](#v3dgeometryrotate_y)
  * [`V3DGeometry:rotate_z()`](#v3dgeometryrotate_z)
* [`V3DPipeline`](#v3dpipeline)
  * [`V3DPipeline:render_geometry()`](#v3dpipelinerender_geometry)
  * [`V3DPipeline:set_uniform()`](#v3dpipelineset_uniform)
  * [`V3DPipeline:get_uniform()`](#v3dpipelineget_uniform)
* [`V3DCullFace`](#v3dcullface)
* [`V3DUniforms`](#v3duniforms)
  * [`V3DUniforms.u_instanceID`](#v3duniformsu_instanceid)
  * [`V3DUniforms.u_faceID`](#v3duniformsu_faceid)
  * [`V3DUniforms.u_face_colour`](#v3duniformsu_face_colour)
* [`V3DFragmentShader`](#v3dfragmentshader)
* [`V3DVertexShader`](#v3dvertexshader)
* [`V3DPipelineOptions`](#v3dpipelineoptions)
  * [`V3DPipelineOptions.cull_face`](#v3dpipelineoptionscull_face)
  * [`V3DPipelineOptions.depth_store`](#v3dpipelineoptionsdepth_store)
  * [`V3DPipelineOptions.depth_test`](#v3dpipelineoptionsdepth_test)
  * [`V3DPipelineOptions.fragment_shader`](#v3dpipelineoptionsfragment_shader)
  * [`V3DPipelineOptions.interpolate_uvs`](#v3dpipelineoptionsinterpolate_uvs)
  * [`V3DPipelineOptions.pixel_aspect_ratio`](#v3dpipelineoptionspixel_aspect_ratio)
  * [`V3DPipelineOptions.vertex_shader`](#v3dpipelineoptionsvertex_shader)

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

### `v3d.GEOMETRY_COLOUR`

#### (type) [`V3DGeometryType`](#v3dgeometrytype)

Type of geometry that only has colour information and no UV coordinates.

### `v3d.GEOMETRY_UV`

#### (type) [`V3DGeometryType`](#v3dgeometrytype)

Type of geometry that only has UV coordinates and no colour information.

### `v3d.GEOMETRY_COLOUR_UV`

#### (type) [`V3DGeometryType`](#v3dgeometrytype)

Type of geometry that has both colour information and UV coordinates.

## `v3d.create_framebuffer()`

Create an empty [`V3DFramebuffer`](#v3dframebuffer) of exactly `width` x `height` pixels.

Note, for using subpixel rendering (you probably are), use
`create_framebuffer_subpixel` instead.

```lua
function v3d.create_framebuffer(width, height): V3DFramebuffer
```

#### (parameter) `width` :  `integer`

#### (parameter) `height` :  `integer`

#### (returns) [`V3DFramebuffer`](#v3dframebuffer)

## `v3d.create_framebuffer_subpixel()`

Create an empty [`V3DFramebuffer`](#v3dframebuffer) of exactly `width * 2` x `height * 3`
pixels, suitable for rendering subpixels.

```lua
function v3d.create_framebuffer_subpixel(width, height): V3DFramebuffer
```

#### (parameter) `width` :  `integer`

#### (parameter) `height` :  `integer`

#### (returns) [`V3DFramebuffer`](#v3dframebuffer)

## `v3d.create_camera()`

Create a [`V3DCamera`](#v3dcamera) with the given field of view. FOV defaults to 30
degrees.

```lua
function v3d.create_camera(fov): V3DCamera
```

#### (parameter) `fov` :  `number` | `nil`

#### (returns) [`V3DCamera`](#v3dcamera)

## `v3d.create_geometry()`

Create an empty [`V3DGeometry`](#v3dgeometry) with no triangles.

```lua
function v3d.create_geometry(type): V3DGeometry
```

#### (parameter) `type` :  [`V3DGeometryType`](#v3dgeometrytype)

#### (returns) [`V3DGeometry`](#v3dgeometry)

## `v3d.create_debug_cube()`

Create a [`V3DGeometry`](#v3dgeometry) cube containing coloured triangles with UVs.

```lua
function v3d.create_debug_cube(cx, cy, cz, size): V3DGeometry
```

#### (parameter) `cx` :  `number` | `nil`

Centre X coordinate of the cube.

#### (parameter) `cy` :  `number` | `nil`

Centre Y coordinate of the cube.

#### (parameter) `cz` :  `number` | `nil`

Centre Z coordinate of the cube.

#### (parameter) `size` :  `number` | `nil`

Distance between opposide faces of the cube.

#### (returns) [`V3DGeometry`](#v3dgeometry)

## `v3d.create_pipeline()`

Create a [`V3DPipeline`](#v3dpipeline) with the given options. Options can be omitted to
use defaults, and any field within the options can also be omitted to use
defaults.

Example usage:
```lua
local pipeline = v3d.create_pipeline {
	cull_face = false,
}
```

```lua
function v3d.create_pipeline(options): V3DPipeline
```

#### (parameter) `options` :  [`V3DPipelineOptions`](#v3dpipelineoptions) | `nil`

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

Clears the entire framebuffer to the provided colour and resets the depth
values.

```lua
function V3DFramebuffer:clear(colour): nil
```

#### (parameter) `colour` :  `integer` | `nil`

Colour to set every pixel to. Defaults to 1 (colours.white)

#### (returns) `nil`

## `V3DFramebuffer:blit_subpixel()`

Render the framebuffer to the terminal, drawing a high resolution image
using subpixel conversion.

```lua
function V3DFramebuffer:blit_subpixel(term, dx, dy): nil
```

#### (parameter) `term` :  `table`

CC term API, e.g. 'term', or a window object you want to draw to.

#### (parameter) `dx` :  `integer` | `nil`

Horizontal integer pixel offset when drawing. 0 (default) means no offset.

#### (parameter) `dy` :  `integer` | `nil`

Vertical integer pixel offset when drawing. 0 (default) means no offset.

#### (returns) `nil`

## `V3DFramebuffer:blit_subpixel_depth()`

Similar to `blit_subpixel` but draws the depth instead of colour.

```lua
function V3DFramebuffer:blit_subpixel_depth(term, dx, dy, update_palette): nil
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

# `V3DCamera`

Contains information for the view transform when rasterizing geometry.

### `V3DCamera.fov`

#### (type) `number`

Angle between the centre and the topmost pixel of the screen, in radians.

### `V3DCamera.x`

#### (type) `number`

Centre X coordinate of the camera, where geometry is drawn relative to.
A positive value moves the camera to the right in world space.

### `V3DCamera.y`

#### (type) `number`

Centre Y coordinate of the camera, where geometry is drawn relative to.
A positive value moves the camera upwards in world space.

### `V3DCamera.z`

#### (type) `number`

Centre Z coordinate of the camera, where geometry is drawn relative to.
A positive value moves the camera 'backwards' (away from where it's looking
by default) in world space.

### `V3DCamera.yRotation`

#### (type) `number`

Counter-clockwise rotation of the camera in radians around the Y axis.
Increasing this value will make the camera look "to the left". Decreasing it
will make the camera look "to the right".

### `V3DCamera.xRotation`

#### (type) `number`

Counter-clockwise rotation of the camera in radians around the X axis.
Increasing this value will make the camera look "up". Decreasing it will
make the camera look "down".

### `V3DCamera.zRotation`

#### (type) `number`

Counter-clockwise rotation of the camera in radians around the Z axis.
Increasing this value will make the camera tilt "to the left". Decreasing it
will make the camera tilt "to the right".

---

# `V3DGeometryType`

Describes whether geometry contains colour information, UV information, or
both.

Aliases to:

```
1 | 2 | 3
```

See also: [`v3d.GEOMETRY_COLOUR`](#v3dgeometry_colour), [`v3d.GEOMETRY_UV`](#v3dgeometry_uv), [`v3d.GEOMETRY_COLOUR_UV`](#v3dgeometry_colour_uv)

---

# `V3DGeometry`

Contains triangles.

### `V3DGeometry.type`

#### (type) [`V3DGeometryType`](#v3dgeometrytype)

Structure of the triangles contained within this geometry. This is fixed
upon creation and affects the kind of triangles you can add to the geometry.

### `V3DGeometry.triangles`

#### (type) `integer`

Number of triangles contained within this geometry

## `V3DGeometry:add_colour_triangle()`

Add a triangle to this geometry using the 3 corner coordinates and a block
colour for the whole triangle.

Must only be used with [`v3d.GEOMETRY_COLOUR`](#v3dgeometry_colour) typed geometry objects.

```lua
function V3DGeometry:add_colour_triangle(p0x, p0y, p0z, p1x, p1y, p1z, p2x, p2y, p2z, colour): nil
```

#### (parameter) `p0x` :  `number`

#### (parameter) `p0y` :  `number`

#### (parameter) `p0z` :  `number`

#### (parameter) `p1x` :  `number`

#### (parameter) `p1y` :  `number`

#### (parameter) `p1z` :  `number`

#### (parameter) `p2x` :  `number`

#### (parameter) `p2y` :  `number`

#### (parameter) `p2z` :  `number`

#### (parameter) `colour` :  `integer`

#### (returns) `nil`

## `V3DGeometry:add_uv_triangle()`

Add a triangle to this geometry using the 3 corner coordinates with UVs.

Must only be used with [`v3d.GEOMETRY_UV`](#v3dgeometry_uv) typed geometry objects.

```lua
function V3DGeometry:add_uv_triangle(p0x, p0y, p0z, p0u, p0v, p1x, p1y, p1z, p1u, p1v, p2x, p2y, p2z, p2u, p2v): nil
```

#### (parameter) `p0x` :  `number`

#### (parameter) `p0y` :  `number`

#### (parameter) `p0z` :  `number`

#### (parameter) `p0u` :  `number`

#### (parameter) `p0v` :  `number`

#### (parameter) `p1x` :  `number`

#### (parameter) `p1y` :  `number`

#### (parameter) `p1z` :  `number`

#### (parameter) `p1u` :  `number`

#### (parameter) `p1v` :  `number`

#### (parameter) `p2x` :  `number`

#### (parameter) `p2y` :  `number`

#### (parameter) `p2z` :  `number`

#### (parameter) `p2u` :  `number`

#### (parameter) `p2v` :  `number`

#### (returns) `nil`

## `V3DGeometry:add_colour_uv_triangle()`

Add a triangle to this geometry using the 3 corner coordinates with UVs and
a block colour for the whole triangle.

Must only be used with [`v3d.GEOMETRY_COLOUR_UV`](#v3dgeometry_colour_uv) typed geometry objects.

```lua
function V3DGeometry:add_colour_uv_triangle(p0x, p0y, p0z, p0u, p0v, p1x, p1y, p1z, p1u, p1v, p2x, p2y, p2z, p2u, p2v, colour): nil
```

#### (parameter) `p0x` :  `number`

#### (parameter) `p0y` :  `number`

#### (parameter) `p0z` :  `number`

#### (parameter) `p0u` :  `number`

#### (parameter) `p0v` :  `number`

#### (parameter) `p1x` :  `number`

#### (parameter) `p1y` :  `number`

#### (parameter) `p1z` :  `number`

#### (parameter) `p1u` :  `number`

#### (parameter) `p1v` :  `number`

#### (parameter) `p2x` :  `number`

#### (parameter) `p2y` :  `number`

#### (parameter) `p2z` :  `number`

#### (parameter) `p2u` :  `number`

#### (parameter) `p2v` :  `number`

#### (parameter) `colour` :  `integer`

#### (returns) `nil`

## `V3DGeometry:rotate_y()`

Rotate every vertex position within this geometry counter-clockwise by theta
radians around the Y axis.

```lua
function V3DGeometry:rotate_y(theta): nil
```

#### (parameter) `theta` :  `number`

#### (returns) `nil`

## `V3DGeometry:rotate_z()`

Rotate every vertex position within this geometry counter-clockwise by theta
radians around the Z axis.

```lua
function V3DGeometry:rotate_z(theta): nil
```

#### (parameter) `theta` :  `number`

#### (returns) `nil`

---

# `V3DPipeline`

A pipeline is an optimised object used to draw [`V3DGeometry`](#v3dgeometry) to a
[`V3DFramebuffer`](#v3dframebuffer) using a [`V3DCamera`](#v3dcamera). It is created using
[`V3DPipelineOptions`](#v3dpipelineoptions) which cannot change. To configure the pipeline after
creation, uniforms can be used alongside shaders. Alternatively, multiple
pipelines can be created or re-created at will according to the needs of the
application.

## `V3DPipeline:render_geometry()`

Draw a list of geometry objects to the framebuffer using the camera given.

```lua
function V3DPipeline:render_geometry(geometries, fb, camera, offset, count): nil
```

#### (parameter) `geometries` :  `V3DGeometry[]`

List of geometry to draw.

#### (parameter) `fb` :  [`V3DFramebuffer`](#v3dframebuffer)

Framebuffer to draw to.

#### (parameter) `camera` :  [`V3DCamera`](#v3dcamera)

Camera from whose perspective objects should be drawn.

#### (parameter) `offset` :  `integer` | `nil`

Index of the first geometry in the list to draw. Defaults to 1.

#### (parameter) `count` :  `integer` | `nil`

Number of geometry objects to draw. Defaults to ~'all remaining'.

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

### `V3DUniforms.u_instanceID`

#### (type) `integer`

Index of the geometry object currently being drawn

### `V3DUniforms.u_faceID`

#### (type) `integer`

Index of the triangle within the geometry currently being

### `V3DUniforms.u_face_colour`

#### (type) `integer` | `nil`

Colour of the face being drawn, if provided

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
fun(uniforms: V3DUniforms, u: number, v: number): integer | nil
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

Pipeline options describe the settings used to create a pipeline. Every
field is optional and has a sensible default. Not using or disabling
features may lead to a performance gain, for example disabling depth testing
or not using shaders.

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

### `V3DPipelineOptions.interpolate_uvs`

#### (type) `boolean` | `nil`

Whether to interpolate UV values across polygons being drawn. Only useful
when using fragment shaders, and has a slight performance loss when used.
Defaults to `false`.

### `V3DPipelineOptions.pixel_aspect_ratio`

#### (type) `number` | `nil`

Aspect ratio of the pixels being drawn. For square pixels, this should be 1.
For non-square pixels, like the ComputerCraft non-subpixel characters, this
should be their width/height, for example 2/3 for non-subpixel characters.
Defaults to `1`.

### `V3DPipelineOptions.vertex_shader`

#### (type) [`V3DVertexShader`](#v3dvertexshader) | `nil`

TODO: Currently unused.

