# What the picture and text readers cover

The original's plain picture files, fonts and tables of texts, turned into indexed pixels and tables. All of it is pure functions over bytes. Paths below are in the source release; where a file is there twice, the one the Windows build uses counts.

Every picture is a `Picture`: width, height and one byte for each pixel, row after row. A byte is a place in a `Palette`.

| File | Open or read | Then |
|---|---|---|
| Palette, `.PAL` | `Palette.from_bytes` | `color`, `to_bytes` |
| Sprite, `.SHP` | `Sprite.open` | `count`, `width`, `height`, `frame`, `palette` |
| Mouse pointers, `MOUSE.SHP` | `Shapes.open` | `count`, `shape` |
| Terrain template, `.TEM`, `.SNO`, `.INT` | `Tiles.open` | `count`, `width`, `height`, `has`, `tile`, `control` |
| Font, `.FNT` | `Font.open` | `count`, `height`, `widest`, `width`, `letter` |
| Texts, `.ENG` | `Texts.open` | `count`, `text` |
| Still picture, `.PCX`, `.CPS` | `read_pcx`, `read_cps` | `picture`, `palette` |

`classic/example/art.blood` uses every public function here and is meant to be copied from.

## The land of a map

A cell of a map names a template and a tile in it. The land comes from the template's file:

```blood
let tiles = blood_alert.classic.art.Tiles.open(move template_bytes)?
let land = blood_alert.classic.catalog.Land.from_control(tiles.control(tile)) ?? .Clear
```

`control` takes the number modulo the size of the template, as the original does, so it answers for every number. Where a theater has no file for a template, the original takes `Clear`.

## Original to here

| Original | Here |
|---|---|
| CODE/RGB.H constructor, `Red_Component` and the ones like it | `Palette.from_rgb`, `Palette.color` |
| WIN32LIB/PALETTE/LOADPAL.CPP `Load_Palette`, and the plain read in CODE/DISPLAY.CPP `Init_Theater` | `Palette.from_bytes` |
| CODE/INIT.CPP `Init_Color_Remaps`, the 256 colors of each scheme | `scheme_remap`, with the picture from `read_cps` |
| CODE/CONST.CPP `RemapCiv2` to `RemapCiv10`, and CODE/IDATA.CPP, which says who wears them | `infantry_remap` |
| CODE/2KEYFRAM.CPP and CODE/KEYFRAME.CPP `Build_Frame` | `Sprite.frame` |
| `Get_Build_Frame_Count`, `_Width`, `_Height`, `_Palette` | `Sprite.count`, `width`, `height`, `palette` |
| WIN32LIB/SHAPE/GETSHAPE.CPP `Extract_Shape_Count`, `Extract_Shape` | `Shapes.count`, `Shapes.shape` |
| WIN32LIB/SHAPE/DRAWSHP.ASM and DS_DN.ASM, and WIN32LIB/KEYBOARD/WWMOUSE.ASM `ASM_Set_Mouse_Cursor`: unpacking a shape | `Shapes.shape` |
| WIN32LIB/INCLUDE/TILE.H `IControl_Type`, CODE/COMPAT.H `IconsetClass` | `Tiles` |
| WIN32LIB/DRAWBUFF/STAMP.ASM `Init_Stamps`, `Buffer_Draw_Stamp`: finding the pixels | `Tiles.tile` |
| CODE/CDATA.CPP `TemplateTypeClass::Land_Type`, down to the control byte | `Tiles.control`, then `catalog.Land.from_control` |
| CODE/TEMPLATE.CPP `TemplateClass::Mark`, CODE/CDATA.CPP `Occupy_List`: is there a tile | `Tiles.has` |
| WIN32LIB/FONT/LOADFONT.CPP `Load_Font`, SET_FONT.CPP `Set_Font` | `Font.open` |
| WIN32LIB/FONT/FONT.CPP `Char_Pixel_Width` | `Font.width` |
| CODE/2TXTPRNT.ASM `Buffer_Print`: unpacking a letter | `Font.letter` |
| WIN32LIB/DIPTHONG/DIPTHONG.CPP `Extract_String` | `Texts.text` |
| CODE/WINSTUB.CPP `Read_PCX_File` | `read_pcx` |
| CODE/JSHELL.CPP `Load_Picture`, `Load_Uncompress`, WIN32LIB/IFF/LOAD.CPP `Uncompress_Data` | `read_cps` |

## Limits

| Reader | Limit |
|---|---|
| `Sprite` | 65000 pixels in a frame, the size of the original's buffer (`SHAPE_BUFFER_SIZE`), and 16777216 over all frames of a row of changes (`MOST_CHANGED_PIXELS`). The original has no limit there |
| `Shapes` | A shape is at most 65535 by 255, and grows only as its rows are read |
| `read_pcx` | A picture grows only as its data is read: at most 32 pixels for each byte of the file |
| `Tiles`, `Font` | The size of a tile must be there in the file. A letter is at most 255 wide and 510 high |
| `read_cps` | 320 by 200 |
| `Texts` | The index has 2 bytes for each text, so starts end at 65535 |

## Differences from the original

The original trusts its files. Everything here that would read or write outside the file or its buffers is a typed error.

**Palettes**
- The top two bits of each part are dropped when a palette is read. The original keeps them in memory and loses them on the screen.

**Sprites**
- A frame larger than the buffer doesn't open. The original writes past it.
- A change whose row begins with anything but a change to a whole picture is refused, and so is a whole picture in the middle of a row. The original takes the bytes for something they are not.
- A whole picture with too few pixels is refused. The original leaves old pixels in the rest.
- The unused x and y are not given out. The original writes its own notes over them.

**Shapes**
- Clear pixels that run past the end of a row are refused. The original's two readers do different things then.
- The height is the second one in the header, which the pointers use. `Draw_Shape` takes the first. They differ only after the program has changed a shape in memory.
- A pixel past the end of the shape's own colors is refused. The original takes the next byte of the file.
- A shape's own color can be 0. It comes out like a clear pixel. `Draw_Shape` would draw color 0 there, and the mouse pointer doesn't.

**Templates**
- An index or control bytes outside the file are refused when the file is opened, a picture outside it when the tile is asked for.
- A template of no size is refused. The original divides by zero.
- The size and the program's own mark in the header are not looked at. The original doesn't either.
- The tile numbers end at the count in the header. The original also reads the index past it.

**Fonts**
- Neither the file nor the source says how many letters a font has. The count is what fits in each block before the next one starts. For a letter past it the original reads from the next block.
- `Font.open` checks packing and blocks as `Load_Font` does. The game takes its fonts straight from the archives and checks nothing.
- A letter of width 0 is an empty picture. The original would draw 256 columns.

**Texts**
- The file does not say how many texts there are. The index is taken to end where the first text starts. For a number past it the original takes letters for a start.
- Text comes out as `str`, from code page 437.

**Still pictures**
- A PCX must have the right id, version, pixel size and number of planes. The original refuses only when id, version and pixel size are all wrong.
- Bytes that fill up a row are dropped, as WIN32LIB/IFF/LOADPCX.CPP means to do. The game's own copy of that function takes them for pixels, and the picture leans.
- A CPS must be 320 by 200. The original fills whatever part of its page the file has.

Oddities that are kept:

- 63, the brightest a palette file can say, is 252 of 255.
- A frame that comes before the start of its row of changes looks like that start.
- In a PCX the byte C0 is a pixel of its own, and a run may go past the last row.
- Clear pixels in a tile count only where the tile is marked for them.

## Not in the source

- **The colors of the houses.** `scheme_remap` needs `PALETTE.CPS`, a data file. The table is only the way the program uses it.
- **What is in the two rows after a sprite's table**, and so whether and how a sprite loops. No function reads them. They are skipped only to find the palette. Looping is left to whoever plays the frames.
- **What the first four facts of a font are.**

## Not here

- **Drawing.** Clipping, scaling, flipping, shadows, the small tiles of the radar.
- **Fading, ghost and shadow tables** (`Build_Fading_Table`, `Conquer_Build_Translucent_Table` and others). They are effects made from a palette, not house colors. Neither is the class that looks for the closest color in the release.
- **Hue and saturation**, CODE/HSV.CPP and the conversion in CODE/RGB.CPP. Only the picture settings in OPTIONS.CPP use them. No house color is made with them.
- **The rest of a color scheme**: colors for buttons, boxes and shaded text. They belong to the original's dialogs.
- **`RemapEmber`.** The one line that uses it is switched off.
- **`Load_Icon_Set`** and other IFF files. They are for the tools; the game's templates are already in the form above.
- **Packed text** (`UnDip_Text`) and the 22 internet texts inside `Extract_String`. The game uses neither with its tables.
- **CPS files packed with LZW or in runs.** The Windows library names both and can't unpack them.
- **Writing** any of these files, other than a palette's bytes.
- **Animations, movies, music and speech**, and anything that opens protected files.
