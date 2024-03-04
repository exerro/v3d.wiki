This page specifies V3D's image file format. Image files are binary files composed of a number of fixed sections followed by a data payload. The fixed sections describe various information about the file and the image like whether compression is enabled and what the image dimensions are, and the data payload contains specific (colour) information based on the image format.

V3D image files should use the `.vif` extension, but may be identified using the signature in the header detailed below rather than relying on the file extension.

# Binary format

Note: all integers are encoded as big endian.

## Header

The header contains general information required to load the format.

Field | Bytes | Description
-|-|-
Signature | 4 | The bytes `0x40` `0x56` `0x33` `0x44`, aka the ascii codes of `@V3D`.
Version| 1 | Defines the image file format version. Details below.
Options | 1 | Defines image file content options. Details below.

### Version

The 6 low order bits of this byte are used to specify the version of the file format. Right now, this should always be `0`. In the future, if the file format changes, this expected version should increase.

Version | Bits | Description
-|-|-
1.0 | `000000` | The first and only version of the format.

### Compression option

The two lowest order bits (`& 0x00000011`) set the compression of the file. Right now, this should always be `0`, indicating no compression. In the future, this may be expanded to support things like DEFLATE compression.

Bits | Compression
-|-
`00` | No compression.

### Encoding option

The next two low-order bits (`& 0x00001100`) set the encoding of the file. Right now, this should always be `0`, indicating no encoding. In the future, this may be expanded to support things like base64 encoding.

Bits | Encoding
-|-
`00` | No encoding.

### Compression + encoding application

Compression and encoding are applied in that order, so when loading a texture the contents should first be decoded then decompressed. Compression and encoding apply to all the contents of the file following the header (after the options byte), including the information section, the palette, and the data section.

## Information

The information section describes the image without defining its contents. The following fields are read in-order.

Field | Bytes | Description
-|-|-
Width | 2 | How many pixels are in the image horizontally. Big endian.
Height | 2 | How many pixels are in the image vertically. Big endian.
Depth | 2 | How many pixels are in the image in the Z axis. Big endian.

## Format

The format section defines the format of the pixels in the image. Its length is unbounded but corresponds to a serialized format from the V3D core library. Note: `v3d.deserialize_format()` will return the offset after deserializing the format, as well as the format itself.

## Data payload

Pixels are laid out in depth-major, row-minor, column-last order:
* Pixel 0: (0, 0, 0)
* Pixel W: (W, 0, 0)
* Pixel W+1: (0, 1, 0)
* Pixel W*H: (W, H, 0)
* Pixel W*H+1: (0, 0, 1)

In other words, a full row is traversed before moving to the next Y value, and a full X/Y slice is traversed before moving to the next Z value.

The data of each pixel depends entirely on the format. Note: `v3d.format_deserialize_value_from()` can be used to deserialize values and will erturn the offset after deserializing a value.