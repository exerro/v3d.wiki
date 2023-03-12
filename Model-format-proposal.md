# Overview

The goal here is to propose a file format for models which can be loaded by the main CC 3D rendering libraries.

Metrics for a successful format (in order of priority):
* Usable - users should not struggle creating models
* Simple - code to parse should be minimal and easy to write
* Compatible - the same file should work between libraries and not be limited by the least featured library
* Compact - files should be reasonably small, but maybe not minimal if it impact simplicity

## Requirements

Library | Overview of internal model format
-|-
V3D | Stores 'attributes' which can hold any amount of arbitrarily typed info. Typically would need a `'position'` attribute which has 3 components and is numeric. Differentiates per-vertex attributes from per-face attributes, e.g. `'colour'` has one value per face, but `'position'` has 3 values per face (one per vertex).
P3D | Stores a sequence of face instances, where each face holds 14 values: position (3*3 values), colour (1 value), force-render (1 value), char (1 value), charc (1 value), outline-colour (1 value)
C3D | Currently being rewritten.

Textures are an important consideration. We want optional support for texture information per-triangle or covering the entire model.

We might also want model files to contain multiple "objects", e.g. if we're doing animation we might want a car body and car door separate, so the door can be animated.

It may also be useful for models to embed library-specific information which can be ignored when not supported, for example shader code.

Finally, in the interest of speed, it may be useful to store BBOX information to handle normalisation upon loading.

## Proposal concept

At a high level, model files will follow this structure and be binary based:

* Header
  * Signature
  * Encoding (base64/ascii)
  * Format version
  * Float format (essentially how many bytes are used to encode floats, default 4, or less for low detail models)
* Embeds (arbitrary global data attachments)
  * Length (how many bytes of data)
  * Name (string)
  * Type (string, e.g. `'image/nfp'`)
  * Data
* Objects
  * Name (string)
  * Faces (integer)
  * Vertices (integer)
  * Attributes (see below)

At a high level, objects should support V3D-style attributes, i.e. a list of independent attributes structured like this:

Attribute field | Size (bytes) | Description
-|-|-
Type | 1 | Bitwise flags encoding whether attribute is per-face or per-vertex, whether the attribute refers to an embed, and whether the attribute is a float
Name | 1 + N | Name of the attribute, e.g. `'position'` as a `0` terminated string
Components | 1 | Number of components each attribute stores, e.g. 3 for position
Data | M | Arbitrary encoded data. For floats (see "type" above), it's encoded based on the header field. For other stuff, it's a Lua string which can be deserialized.

## Implementation example

### First, parse the header

* Consume 4 bytes for signature, compare against known signature, ensure equal.
* Consume 1 byte for encoding. If base64 and not supported, error. Otherwise, base64 decode the rest of the file and continue.
* Consume 1 byte for version and ensure model loader is compatible, erring if not.
* Consume 1 byte for float format and store for later.

### Next, parse the embeds

* Consume 4 bytes for length. If length is 0, we've hit the end of embeds and can skip.
* If the loader doesn't support embeds, can skip forwards by the length above to ignore the embed.
* Decode NULL-terminated string for name
* Decode NULL-terminated string for type
* Get data based on length from above as well as name and type lengths
* Store (name, type, data) in embed lookup table
* Repeat

### Finally, parse the objects

* Decode NULL-terminated string for name
* Decode 4 bytes for number of faces
* Decode 4 bytes for number of vertices
* (if indexing is not supported, assert `vertices == 3 * faces`)
* Parse attributes
  * Decode type field (if 0, no more embeds, skip to end)
  * Decode NULL-terminated string for name
  * Decode 1 byte for number of components
  * Decode attribute data

## Implementation pseudocode

```lua
function decode_model(bytes)
    if bytes[1] ~= SIG_BYTE_1 or bytes[2] ~= SIG_BYTE_2 or ... then
        return false, "Signature mismatch"
    end

    if bytes[5] then
        return false, "Base64 encoding is not supported by this model loader"
    end

    if bytes[6] ~= FORMAT_VERSION then
        return false, "Incompatible version"
    end

    local float_format = bytes[7]
    local decode_offset = 8

    local embeds = {}
    while true do -- decode embeds
        local length = decode_integer(bytes, decode_offset, 4)
        if length == 0 then break end
        local name, type
        local original_decode_offset = decode_offset + 4
        name, decode_offset = decode_string(bytes, decode_offset + 4)
        type, decode_offset = decode_string(bytes, decode_offset)
        local data = pack_data(bytes, decode_offset, length + original_decode_offset - decode_offset)
        embeds[name] = { type = type, data = data }
    end

    local objects = {}
    while decode_offset < #bytes do -- decode objects
        local name
        name, decode_offset = decode_string(bytes, decode_offset)
        local faces = decode_integer(bytes, decode_offset, 4)
        local vertices = decode_integer(bytes, decode_offset + 4, 4)
        if vertices ~= 3 * faces then return false, "Idk some error" end
        decode_offset = decode_offset + 4 + 4

        local attributes = {}
        while true do
            local type = bytes[decode_offset]
            if type == 0 then break end
            local name
            name, decode_offset = decode_string(bytes, decode_offset + 1)
            local components = bytes[decode_offset]
            local data
            data, decode_offset = decode_attribute_data(bytes, decode_offset + 1, components, is_per_face(type) and faces or vertices)
            attributes[name] = { type = type, components = components, data = data }
        end

        table.insert(objects, { name = name, attributes = attributes, vertices = vertices, faces = faces })
    end

    return true, { embeds = embeds, objects = objects }
end
```

## Summary

Going back to the initial metrics for success, we can see:
* Usable - we use standard `obj2fmt` programs to convert common formats to this one, making it very usable
* Simple - as a binary format it has a fairly simple structure. Decoding is pretty trivial, even falling back on Lua strings for complex-to-decode objects.
* Compatible - there are many measures making features optional but still supported. Embeds allow models to include texture information but make it easy to ignore if textures aren't used. Independent attributes allow models to contain lots of information and let the library decide which information to actually use. For example, Pine3D could look for specific attributes like position or char and make sure they're per-face/per-vertex as required.
* Compact - the binary format is pretty compact, idk. Encoding might also support compression information in the future, further reducing sizes.

It's worth noting that this is far from a specification - it's just an idea to get feedback on. If everyone's happy, I can further specify the details and come up with better example code.