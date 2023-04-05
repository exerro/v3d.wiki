This page specifies V3D's texture file format. Texture files are binary files composed of a number of fixed sections followed by a sequence of 'channels'. The fixed sections describe various information about the file and the texture like whether compression is enabled and what the texture dimensions are, and the channels encode specific information like red/green/blue values and palette indices.

V3D texture files should use the `.vtf` extension, but may be identified using the signature in the header detailed below rather than relying on the file extension.

# Binary format

Note: all integers are encoded as big endian.

## Header

The header contains general information required to load the format.

Field | Bytes | Description
-|-|-
Signature | 4 | The bytes `40` `56` `33` `44`.
Options | 1 | High order 4 bits set version. Next 2 set compression. Final 2 set encoding. Details below.

### Version option

The high order 4 bits of the 'options' field in the header specify the version of the file format. Right now, this should always be `0`. In the future, if the file format changes, this expected version should increase.

Version | Bits | Description
-|-|-
1.0 | `0000` | The first and only version of the format.

### Compression option

The 5th and 6th bit set the compression of the file. Right now, this should always be `0`, indicating no compression. In the future, this may be expanded to support things like DEFLATE compression.

Bits | Compression
-|-
`00` | No compression.

### Encoding option

The 7th and 8th bits set the encoding of the file. Right now, this should always be `0`, indicating no encoding. In the future, this may be expanded to support things like base64 encoding.

Bits | Encoding
-|-
`00` | No encoding.

### Compression + encoding application

Compression and encoding are applied in that order, so when loading a texture the contents should first be decoded then decompressed. Compression and encoding apply to all the contents of the file following the header (after the options byte), including the information section, the palette, and the data section.

## Information

The information section describes the texture without defining its contents.

Field | Bytes | Description
-|-|-
Width | 2 | How many pixels are in the texture horizontally.
Height | 2 | How many pixels are in the texture vertically.
Depth | 2 | How many pixels are in the texture ... depthly.
Palette size | 2 | How many palette colours are there. 0 indicates no palette.

## Palette

The palette section defines the palette colours of the image. Each palette colour is 24 bits (3 bytes), interpreted as RGB. In other words, the first byte following the palette size will be the R component of the first palette colour, the third byte will be the B component of the first palette colour, the 4th byte will be the R component of the second colour, and so on.

Palette colours are normalised from integers in the range [0,255] to floating point numbers in the range [0,1]. This happens while loading the palette, so `palette` channel types (defined later) will refer to the [0,1] range.

## Data

Pixel data of the texture is broken into 'channels'. Each channel has a name and type, followed by data. The name is encoded as a newline terminated utf8 string. For example, the sequence `68 65 6c 6c 6f 0a` would represent the channel name "hello".

Some examples of common names:

Bytes | Name
-|-
`72 65 64` | "red"
`67 72 65 65 6e` | "green"
`62 6c 75 65` | "blue"
`69 6e 64 65 78` | "index"
`62 61 63 6b 67 72 6f 75 6e 64` | "background"
`66 6f 72 65 67 72 6f 75 6e 64` | "foreground"
`63 68 61 72 61 63 74 65 72` | "character"

The way the data is interpreted depends on the type of the channel. The type is specified with a single byte:

Type | Value | Pixel description
-|-|-
`bool` | `00` | True/false value for each pixel.
`unsigned` | `1X` | Unsigned integer. Size (in bits) determined by X.
`palette` | `2X` | Unsigned integer reference to a colour in the palette (details below). Size (in bits) determined by X.
`integer` | `3X` | Two's complement signed integer. Size (in bits) determined by X.
`float` | `4X` | IEEE754 floating point number. Size (in bits) determined by X.
`fixed8` | `8X` | Fixed point number. Fixed scale determined by X.
`fixed8i` | `9X` | Fixed point ratio. Fixed scale determined by X.
`fixed16` | `10X` | Fixed point number. Fixed scale determined by X.
`fixed16i` | `11X` | Fixed point ratio. Fixed scale determined by X.

The type determines how the following data is decoded and how many bytes should be consumed. Data for each pixel is laid out flat in ZYX order, meaning an increase of 1 in Z has a larger impact on index than an increase in 1 in X. In other words, successive pixels encode a row of horizontal pixels (X). Successive rows of pixels encode a 2D texture (YX). Successive 2D textures encode a 3D texture (ZYX). Note that, depending on the channel type, rows and textures may not align with byte boundaries and may instead start "in the middle" of a byte. For example, with a width of 3, the 2nd row of a `bool` channel would start on the 4th bit of the first byte.

The number of bytes to consume depends on the size (in bits) of a pixel, multiplied by the width, height, and depth of the image:

```
num_pixels = texture_width * texture_height * texture_size
num_bytes = ceil(num_pixels * bits_per_pixel / 8)
```

### Pixel sizes and data formats.

#### `bool`

`bool` channels always have a pixel size of 1 bit. For each pixel, `true` is selected if the bit is `1`, and `false` otherwise.

#### `unsigned`

`unsigned` channel pixel size depends on the X component of its type.

X | Size (bits)
-|-
`0` | 4
`1` | 8
`2` | 16
`3` | 32

For each pixel, the appropriate number of bits are decoded as an unsigned integer.

#### `palette`

`palette` channel pixel size depends on the X component of its type.

X | Size (bits)
-|-
`RGB0` | 8
`RGB1` | 16

The `RGB` part of `X` indicates whether the red, green, and/or blue components of the respective palette colour should be used for this type. When multiple components are selected, the values are summed. For example:
* to select the red component of an 8 bit palette, the type's X value would be `0b1000`.
* to select the green and blue components of a 16 bit palette, the type's X value would be `0b0111`.

For each pixel, the appropriate number of bits are decoded as an unsigned integer. This index is then used to find the colour values from the palette, and used as the pixel value. Note, these values will be in the range [0,1].

#### `integer`

`integer` channel pixel size depends on the X component of its type.

X | Size (bits)
-|-
`0` | 4
`1` | 8
`2` | 16
`3` | 32

For each pixel, the appropriate number of bits are decoded as a two's complement integer.

#### `float`

`float` channel pixel size depends on the X component of its type.

X | Size (bits)
-|-
`0` | 16
`1` | 32
`2` | 64

For each pixel, the appropriate number of bits are decoded as an IEEE754 floating point number with standard configuration.

#### `fixed*`

`fixed` channel pixel size depends on the type. `fixed8*` channels use 8 bits, while `fixed16*` use 16.

For each pixel of a `fixed8*` channel, 8 bits are decoded as an unsigned integer and multiplied by the fixed floating point scale. For each pixel of a `fixed16*` channel, 16 bits are decoded as a two's complement integer and multiplied by the fixed floating point scale.

The fixed floating point scale is derived from X and the channel type. X is interpreted as a 4 bit two's complement signed integer, resulting in a range of [-8 to +7]. Next, we calculate `scale = 2 ^ X`. If the channel type is `fixed8i` or `fixed16i` (ends in 'i') then we set `scale = 1 / ((1 / scale) - 1)`. This means that a `fixed8i` channel with `X=0b1000` will yield a scale of 1/255, allowing us to normalise the [0,255] range of pixel values to [0,1].

# Standard channel names

With the flexible nature of channels, it would be easy to end up with image files that are unusable. As such, the following standard names should be used for 'normal' images:

Name | Purpose
-|-
`r`, `red` | Red component of a colour. Supports fixed and float channel types.
`g`, `green` | Green component of a colour. Supports fixed and float channel types.
`b`, `blue` | Blue component of a colour. Supports fixed and float channel types.
`a`, `alpha` | Alpha component of a colour. Supports fixed and float channel types.
`p`, `palette` | Palette index. Supports `unsigned` type with 4, 8, or 16 bits.
`k`, `background` | ComputerCraft 16 bit background colour palette index. Supports unsigned type with 4 bits only.
`f`, `foreground` | ComputerCraft 16 bit foreground colour palette index. Supports unsigned type with 4 bits only.
`c`, `character` | ComputerCraft text character. Supports unsigned type with 8 bits only.