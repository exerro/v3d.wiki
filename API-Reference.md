# `v3d`

V3D library instance. Used to create all objects for rendering, and refer to
enum values.

### `CULL_FRONT_FACE`

#### (type) [`V3DCullFace`](#V3DCullFace)

### `CULL_BACK_FACE`

#### (type) [`V3DCullFace`](#V3DCullFace)

### `GEOMETRY_COLOUR`

#### (type) [`V3DGeometryType`](#V3DGeometryType)

### `GEOMETRY_UV`

#### (type) [`V3DGeometryType`](#V3DGeometryType)

### `GEOMETRY_COLOUR_UV`

#### (type) [`V3DGeometryType`](#V3DGeometryType)

## `v3d.create_framebuffer()`

Create an empty framebuffer of exactly `width` x `height` pixels.

Note, for using subpixel rendering (you probably are), use
`create_framebuffer_subpixel` instead.

```lua
function v3d.create_framebuffer(width, height): V3DFramebuffer
```

#### (parameter) `width` :  `integer`

#### (parameter) `height` :  `integer`

#### (returns) [`V3DFramebuffer`](#V3DFramebuffer)

## `v3d.create_framebuffer_subpixel()`

Create an empty framebuffer of exactly `width * 2` x `height * 3` pixels,
suitable for rendering subpixels.

```lua
function v3d.create_framebuffer_subpixel(width, height): V3DFramebuffer
```

#### (parameter) `width` :  `integer`

#### (parameter) `height` :  `integer`

#### (returns) [`V3DFramebuffer`](#V3DFramebuffer)

## `v3d.create_camera()`

TODO

```lua
function v3d.create_camera(fov): V3DCamera
```

#### (parameter) `fov` :  `number` | `nil`

#### (returns) [`V3DCamera`](#V3DCamera)

## `v3d.create_geometry()`

Create some empty geometry with no triangles.

```lua
function v3d.create_geometry(type): V3DGeometry
```

#### (parameter) `type` :  [`V3DGeometryType`](#V3DGeometryType)

#### (returns) [`V3DGeometry`](#V3DGeometry)

## `v3d.create_pipeline()`

TODO

```lua
function v3d.create_pipeline(options): V3DPipeline
```

#### (parameter) `options` :  [`V3DPipelineOptions`](#V3DPipelineOptions) | `nil`

#### (returns) [`V3DPipeline`](#V3DPipeline)

---

# `V3DFramebuffer`

Stores the colour and depth of rendered triangles.

### `width`

#### (type) `integer`

Width of the framebuffer in pixels. Note, if you're using subpixel
rendering, this includes the subpixels, e.g. a 51x19 screen would have a
width of 102 pixels in its framebuffer.

### `height`

#### (type) `integer`

Height of the framebuffer in pixels. Note, if you're using subpixel
rendering, this includes the subpixels, e.g. a 51x19 screen would have a
height of 57 pixels in its framebuffer.

### `colour`

#### (type) `integer[]`

Stores the colour value of every pixel that's been drawn.

### `depth`

#### (type) `number[]`

Stores `1/Z` for every pixel drawn (when depth storing is enabled)

## `V3DFramebuffer:clear()`

Clears the entire framebuffer to the provided colour.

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

### `fov`

#### (type) `number`

Angle between the centre and the topmost pixel of the screen, in radians.

### `x`

#### (type) `number`

Centre X coordinate of the camera, where geometry is drawn relative to.
A positive value moves the camera to the right in world space.

### `y`

#### (type) `number`

Centre Y coordinate of the camera, where geometry is drawn relative to.
A positive value moves the camera upwards in world space.

### `z`

#### (type) `number`

Centre Z coordinate of the camera, where geometry is drawn relative to.
A positive value moves the camera 'backwards' (away from where it's looking
by default) in world space.

### `yRotation`

#### (type) `number`

TODO

### `xRotation`

#### (type) `number`

TODO

### `zRotation`

#### (type) `number`

TODO

---

# `V3DGeometryType`

Describes whether geometry contains colour information, UV information, or
both.

Aliases to:

```
1 | 2 | 3
```

See also: [`v3d.GEOMETRY_COLOUR`](#v3dGEOMETRY_COLOUR), [`v3d.GEOMETRY_UV`](#v3dGEOMETRY_UV), [`v3d.GEOMETRY_COLOUR_UV`](#v3dGEOMETRY_COLOUR_UV)

---

# `V3DGeometry`

Contains triangles.

### `type`

#### (type) [`V3DGeometryType`](#V3DGeometryType)

TODO

### `triangles`

#### (type) `integer`

Number of triangles contained within this geometry

## `V3DGeometry:add_colour_triangle()`

Add a triangle to this geometry using the 3 corner coordinates and a block
colour for the whole triangle.

Must only be used with [[v3d.GEOMETRY_COLOUR]] typed geometry objects.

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

Must only be used with [[v3d.GEOMETRY_UV]] typed geometry objects.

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

Must only be used with [[v3d.GEOMETRY_COLOUR_UV]] typed geometry objects.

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

TODO

```lua
function V3DGeometry:rotate_y(theta): nil
```

#### (parameter) `theta` :  `number`

#### (returns) `nil`

## `V3DGeometry:rotate_z()`

TODO

```lua
function V3DGeometry:rotate_z(theta): nil
```

#### (parameter) `theta` :  `number`

#### (returns) `nil`

---

# `V3DPipeline`

TODO

## `V3DPipeline:render_geometry()`

TODO

```lua
function V3DPipeline:render_geometry(geometry, fb, camera): nil
```

#### (parameter) `geometry` :  [`V3DGeometry`](#V3DGeometry)

#### (parameter) `fb` :  [`V3DFramebuffer`](#V3DFramebuffer)

#### (parameter) `camera` :  [`V3DCamera`](#V3DCamera)

#### (returns) `nil`

## `V3DPipeline:set_uniform()`

TODO

```lua
function V3DPipeline:set_uniform(name, value): nil
```

#### (parameter) `name` :  `string`

#### (parameter) `value` :  `any`

#### (returns) `nil`

## `V3DPipeline:get_uniform()`

TODO

```lua
function V3DPipeline:get_uniform(name): unknown
```

#### (parameter) `name` :  `string`

#### (returns) `unknown`

---

# `V3DCullFace`

Specifies which face to cull, either the front or back face.

Aliases to:

```
1 | -1
```

See also: [`v3d.CULL_BACK_FACE`](#v3dCULL_BACK_FACE), [`v3d.CULL_FRONT_FACE`](#v3dCULL_FRONT_FACE)

---

# `V3DFragmentShader`

TODO

Aliases to:

```
fun(uniforms: { [string]: unknown }, u: number, v: number): integer
```

See also: 

---

# `V3DPipelineOptions`

TODO

### `cull_face`

#### (type) [`V3DCullFace`](#V3DCullFace) | `false` | `nil`

### `depth_store`

#### (type) `boolean` | `nil`

### `depth_test`

#### (type) `boolean` | `nil`

### `fragment_shader`

#### (type) [`V3DFragmentShader`](#V3DFragmentShader) | `nil`

### `interpolate_uvs`

#### (type) `boolean` | `nil`

### `pixel_aspect_ratio`

#### (type) `number` | `nil`

### `vertex_shader`

#### (type) `function` `TODO(type)`

