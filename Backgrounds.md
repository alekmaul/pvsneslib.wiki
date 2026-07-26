A **background (BG)** on the SNES is a hardware-managed layer that is drawn behind (or sometimes in front of) sprites. The Snes has dedicated hardware for dealing with multiple types of backgrounds.

Unlike a modern framebuffer where every pixel is stored individually, the SNES renders backgrounds using **tiles**.

A background is made of three elements:

* **Tiles** – small 8×8 pixel graphics.
* **Tilemap (Map)** – tells the SNES which tile appears at each position.
* **Palette** – defines the colors used by the tiles.

Instead of storing a full image, the SNES only stores the unique tiles and reuses them wherever necessary. This saves a large amount of VRAM and is one of the reasons SNES games can display large scrolling maps efficiently.  

Sprites are separate objects managed by different hardware. They can move independently while backgrounds usually scroll to represent the game world.  

## SNES Background Modes

The SNES supports **8 graphics modes (Mode 0–7)**.

Each mode determines:

* how many background layers are available
* how many colors each layer can use
* which special hardware features are enabled

| Mode | BG1 | BG2 | BG3 | BG4 | Typical use |
|------|-----|-----|-----|-----|-------------|
| 0 | 4 colors | 4 colors | 4 colors | 4 colors | Four simple layers |
| 1 | 16 colors | 16 colors | 4 colors | — | Most games |
| 2 | 16 colors | 16 colors | — | — | Offset-per-tile effects |
| 3 | 256 colors | 16 colors | — | — | High-color backgrounds |
| 4 | 256 colors | 4 colors | — | — | Similar to Mode 3 |
| 5 | 16 colors | 4 colors | — | — | High-resolution |
| 6 | 16 colors | — | — | — | High-resolution + offset |
| 7 | 256 colors | — | — | — | Rotation and scaling |
| 7EXTBG | 256 colors | 128 colors | — | — | Rotation and scaling |

Most games spend almost all their time in **Mode 1** because it provides the best balance between colors and multiple scrolling layers.

In all modes and for all BGs, **color 0 in any palette is considered transparent**.

## Mode 1 (the one you'll use most)

Mode 1 is by far the most commonly used SNES graphics mode and is therefore the default choice for most PVSnesLib projects.  

It provides:
* BG1: 16 colors per tile
* BG2: 16 colors per tile
* BG3: 4 colors per tile

This allows two colorful scrolling layers plus one lightweight layer usually used for text or HUD elements.

Typical layout:

```
+----------------------------+
| BG3 : HUD / Score / Text   |
+----------------------------+
|                            |
| BG1 : Main level graphics  |
|                            |
+----------------------------+
| BG2 : Mountains / Sky      |
+----------------------------+
| Sprites                    |
+----------------------------+
```

Typical uses:

* platform games
* RPG maps
* adventure games
* shooters

Many commercial SNES games use:
* BG1 -> gameplay
* BG2-> parallax background
* BG3 -> status bar or dialogue window

BG3 has an additional priority control in mode 1. Its priority bit in BGMODE allows it to be rendered either above or below BG1 and BG2.  

BG3 has a special trick in Mode 1: it has an extra priority control bit (bit 3 of register `$2105`). This lets you choose whether BG3 draws **above** or **below** BG1/BG2 and sprites — handy for putting a HUD on top of everything, or, alternatively, using BG3 as a background-most layer (e.g. distant clouds/fog) while BG1/BG2 remain the main gameplay layers. Super Metroid is a well known example of BG3 used as a deep background layer.

Here is the full draw order (top of list = drawn on top) when using Mode 1:

```
BG3 tiles with priority 1 if bit 3 of $2105 is set
Sprites with priority 3
BG1 tiles with priority 1
BG2 tiles with priority 1
Sprites with priority 2
BG1 tiles with priority 0
BG2 tiles with priority 0
Sprites with priority 1
BG3 tiles with priority 1 if bit 3 of $2105 is clear
Sprites with priority 0
BG3 tiles with priority 0
```

## Backgrounds with PVSnesLib (Mode 1)

To display a background with PVSnesLib, you must build a bitmap using a maximum of 16 colors per palette per 8×8 tile, and no more than 8 palettes total for a 16-color background.  

>[!NOTE]
>rilden did a tool that can easily convert bitmap with the correct number of colors and palette. You can check it [here](https://rilden.github.io/tiledpalettequant/) and the source code is available [here](https://github.com/rilden/tiledpalettequant).  

The rest of this section walks through a complete, working Mode 1 example, from source PNG to on-screen background. 

The other modes are explained afterwards, since most of the workflow (conversion, VRAM init, display) is identical across modes (only the color depth and number of usable layers change).  


### Converting with gfx4snes

You can use **gfx4snes**, shipped with **devkitsnes** to convert your bitmap files into a correct format for PVSnesLib. 

Here is an example of a makefile instruction to convert a background with only 1 palette of 16 colors with **gfx4snes**.  

```makefile
pvsneslib.pic: pvsneslib.png
	@echo convert bmp ... $(notdir $@)
	$(GFXCONV) -s 8 -o 16 -u 16 -e 0 -p -m -i $<
```
- **-s 8**: tiles are 8×8 pixels
- **-o 16**: we're using a single palette of 16 colors
- **-u 16**: 16-color (4bpp) mode
- **-e 0**: start from the first palette entry
- **-p**: also export the palette
- **-m**: also export the map attributes

Then, create a **data.asm** file with the converted file include in it, like you can see in **PVSnesLib** examples. This file will be included with your project and linked with the graphics. We are using 2 banks because it will not fit only in one bank of 32KB.  

```assembly
.section ".rodata1" superfree

patterns:
.incbin "pvsneslib.pic"
patterns_end:

.ends

.section ".rodata2" superfree
map:
.incbin "pvsneslib.map"
map_end:

palette:
.incbin "pvsneslib.pal"
palette_end:
```

>[!IMPORTANT]
> You must remember that each section must be lower than 32 Kilobytes. If you want more space, just add other sections with another name than .rodata1 (like .fontdata for example)

During initialization process in your C files, you will have to declare some external variables to allow functions to know which graphic backgrounds you are going to use, regarding the name you entered in your `data.asm` file.  

```c
extern char patterns, patterns_end;
extern char palette, palette_end;
extern char map, map_end;
```

### Init the background

Load the tiles and palette into VRAM/CGRAM with `bgInitTileSet`. You also choose the VRAM address for the tile data, `0x4000` in this example.

`(&patterns_end - &patterns)` and `(&palette_end - &palette)` are simple tricks to compute the size in bytes of each data block from its start/end labels.

```c
    // Copy tiles to VRAM
    bgInitTileSet(0, &patterns, &palette, 0, (&patterns_end - &patterns), (&palette_end - &palette), BG_16COLORS, 0x4000);
```

The last parameter is the color depth of the background — `BG_16COLORS` here, matching Mode 1's BG1/BG2:

```
Color Mode   Description
============ ======================
BG_4COLORS0  For mode 0 with 4 colors per background
BG_16COLORS  For mode 1,2,5,6 with 16 colors per background
BG_256COLORS For mode 3,4,7 with 256 colors per background
```

### Displaying the background

Backgrounds begin at x = 0 and y = 1. It is not a bug and it is linked to a technical constraint :

>[!NOTE]
> Note that many games will set their vertical scroll values to -1 rather than 0.
> This is because the SNES loads OBJ data for each scanline during the previous scanline. The very first line, though, wouldn't have any OBJ data loaded! So the SNES doesn't actually output scanline 0, although it does everything to render it.

If you want more information on it, you can consult [this page](https://wiki.superfamicom.org/backgrounds#toc-3)

After the tiles and palette are in VRAM, send the map:

```c
// Copy Map to VRAM
bgInitMapSet(0, &map, (&map_end - &map), SC_32x32, 0x0000);
```

- `SC_32x32` is the map size, it can be `SC_32x32`, `SC_64x32`, `SC_32x64` or `SC_64x64` depending on the size of your background (see [Background sizes](#background-sizes) below).
- `0x0000` is the VRAM address for the map data.

Then activate display with the desired mode and enabled backgrounds:

```c
// Now put in 16 color mode and disable other BGs except 1st one
setMode(BG_MODE1, 0);
bgSetDisable(1);
bgSetDisable(2);
setScreenOn();
```

You don't need to call `setMode`/`bgSetEnable`/`bgSetDisable` every frame if you're displaying more than one background with the same configuration. Just turn the screen off, update patterns/map with e.g. `dmaCopyVram`, then turn the screen back on.

See the [PVSnesLib Background examples](https://github.com/alekmaul/pvsneslib/tree/master/snes-examples/graphics/Backgrounds) for working code covering every mode.

## The other modes

Once Mode 1 makes sense, the other modes are just variations on the same tile/map/palette workflow, with a different number of layers and colors. Use `BG_MODE0` .. `BG_MODE7` with `setMode()` and the matching `BG_4COLORS0` / `BG_16COLORS` / `BG_256COLORS` constant with `bgInitTileSet`.

- **Mode 0** — 4 background layers (BG1–BG4), all limited to 4 colors (2bpp) each. Good when you need many independent scrolling layers and don't need much color depth per layer (e.g. simple HUDs, layered parallax with flat colors). Note CGRAM is also split differently per BG in this mode.
- **Mode 2** — 2 layers, both 16 colors (4bpp), like Mode 1's BG1/BG2, but no BG3. Instead it supports **offset-per-column** effects (an early rowscroll/columnscroll-like effect) on BG2, often used for parallax or wavy effects.
- **Mode 3** — 2 layers: BG1 at 256 colors (8bpp, full CGRAM), BG2 at 16 colors. Great for a single very colorful main layer (title screens, cutscene art) plus a lighter overlay layer.
- **Mode 4** — Similar idea to Mode 3 (BG1 256 colors, BG2 4 colors), but also supports the offset-per-column effect like Mode 2. Rarely used in commercial games.
- **Mode 5** — 2 layers (16 and 4 colors) rendered at **double horizontal resolution** (512-pixel wide tiles), typically combined with interlace for high-res text/UI modes. Reduces effective color depth usage due to the extra horizontal detail.
- **Mode 6** — Like Mode 5 but with only one 16-color layer, combined with the offset-per-column effect. Very rarely used.
- **Mode 7** — A completely different rendering model: a single 256-color background layer that can be scaled and rotated, giving the classic "pseudo-3D" floor/road effect (F-Zero, Mario Kart). It doesn't use the normal tile/priority system the same way, and sprites are the only other layer available. **Mode 7 EXT BG** adds a second, simpler background layer on top for HUD elements while keeping the rotated Mode 7 layer beneath it.

If you're just starting out, stick with **Mode 1**, it covers the vast majority of use cases (parallax scenery + HUD) and is the best-documented path through PVSnesLib.  

Reach for Mode 3/4 when you need one very colorful layer, Mode 0 when you need four independent simple layers, and Mode 7 specifically for rotation/scaling effects.

## Background sizes

In VRAM there is a two-dimensional array that is a map of the tiles on the screen. Depending on the setting of registers `$2107` to `$210A`, this map may be 32x32, 32x64, 64x32 or 64x64 tiles in size.

All tilemaps are made of 32x32 blocks; bits 0-1 simply select the number of 32x32 tilemaps and how they're laid out in memory.

```
00  32x32   AA
            AA
01  64x32   AB
            AB
10  32x64   AA
            BB
11  64x64   AB
            CD
```

## Background in VRAM

Each entry of the background map is a 16-bit value:

```
High     Low          Legend->  c: Starting character (tile) number
vhopppcc cccccccc               h: horizontal flip  v: vertical flip
                                 p: palette number   o: priority bit
```

The character number indexes into an "array of tiles" starting at a base VRAM location selected by registers `$210B` or `$210C`. The byte address in VRAM where the character data starts is:

```
address_of_character = (base_location_bits << 13) + (8 * color_depth * character_number);
```

The horizontal and vertical flip bits, when set, mirror the tile on screen. In 16×16 tile mode, the whole tile is flipped as a block (pixel 0 swaps with pixel 15) rather than flipping the individual 8×8 sub-tiles.

Background addresses are in units of 4 KB (**value × $1000**).

The priority bit decides whether a tile is drawn on top of or behind other BGs and sprites. See bit 3 of register `$2105` for more on draw order (also covered above for Mode 1).

**That's all for background explanation — you are now able to display some screens on SNES!**