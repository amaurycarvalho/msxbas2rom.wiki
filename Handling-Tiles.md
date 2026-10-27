# Handling Tiles

## How To Manipulate Tiles with MSXBAS2ROM

This guide shows how to define, display, transform, and read tiles in `msxbas2rom`, including their patterns, colors, VRAM banks, and tiled mode.

A **tile** is an 8x8 pixel pattern identified by a tile number. In tiled mode the screen is treated as a grid of tiles (32 columns x 24 rows) and the same tile number can be placed many times without increasing memory usage.

Related documents:

- [OpenSpec spec: tile-commands](https://github.com/amaurycarvalho/msxbas2rom/blob/master/openspec/specs/tile-commands/spec.md)
- [Extended Commands](https://github.com/amaurycarvalho/msxbas2rom/wiki/Extended-Commands)
- [Extended Functions](https://github.com/amaurycarvalho/msxbas2rom/wiki/Extended-Functions)

---

## 1. Tiles, patterns, colors, and screen modes

A tile is made of two separate pieces of data:

- **Pattern**: eight bytes, one per row, describing which pixels are visible.
- **Color**: eight bytes, one per row, packing a foreground and a background color into each byte.

Tile numbers range from `0` to `255` per pattern bank. When `PRINT` is used in tiled mode, reserve tile numbers `32` to `127` for the ASCII characters, either from a font loaded with `SET FONT` or from your own tileset.

| Screen mode | Kind | Tile commands | Tiled mode |
|---|---|---|---|
| `0` | Text, 40 columns | `SET/GET TILE PATTERN`, `PUT TILE`, `TILE()` | Always tiled |
| `1` | Text, 32 columns | `SET/GET TILE PATTERN`, `SET/GET TILE COLOR`, `PUT TILE`, `TILE()` | Always tiled |
| `2` | Bitmap | `SET/GET TILE PATTERN`, `SET/GET TILE COLOR`, `PUT TILE`, `TILE()` | `SET TILE ON` |
| `4` | MSX2 bitmap | `SET/GET TILE PATTERN`, `SET/GET TILE COLOR` | `SET TILE ON` |

Screen modes `2` and `4` provide up to three pattern and color banks when the VDP has enough VRAM. Bank selection is explained in section 8.

---

## 2. Enabling tiled mode

In screen modes `2` and `4` the bitmap screen must be switched to tiled mode before `PRINT`, `LOCATE`, and the tile commands operate on a tile grid:

```basic
10 SCREEN 2
20 SET TILE ON
30 LOCATE 8, 10
40 PRINT "HELLO WORLD"
50 A$ = INPUT$(1)
60 SET TILE OFF
70 END
```

`SET TILE OFF` returns the screen to normal bitmap behavior. Screen modes `0` and `1` are text modes and do not need this command.

Useful companions for tiled mode:

```text
  Fill screen 2 with spaces to use with SET FONT/PRINT

    CMD CLRSCR

  Load internal fonts to the VRAM font pattern table (screen mode >= 1)

    SET FONT <style number>[, <bank: 0-2 | empty = all>]
      0 = BIOS default font
      1 = Compile Zanac style
      2 = Konami Gradius style 1
      3 = Konami Gradius style 2

  Update tiled font colors with the current foreground/background COLOR

    CMD UPDFNTCLR
```

---

## 3. Displaying a tile: `PUT TILE`

`PUT TILE` places tile number `<n>`, whose pattern is already stored in VRAM, at a screen position. It does not change the pattern itself:

```text
PUT TILE <n>, (<x>, <y>)
```

`<x>` and `<y>` are text coordinates (0-31 for x and 0-23 for y). `PUT TILE` targets the tiled modes of screen modes `0` to `2`.

Example:

```basic
10 SCREEN 2
20 SET TILE ON
30 SET TILE PATTERN 65, (255,129,129,129,129,129,129,255)
40 SET TILE COLOR 65, 4, 8
50 PUT TILE 65, (10, 5)
60 PUT TILE 65, (12, 5)
70 PUT TILE 65, (14, 5)
80 A$ = INPUT$(1)
```

To fill the screen with a blank tile, first define a blank pattern and then place it in every cell:

```basic
10 SCREEN 2
20 SET TILE ON
30 SET TILE PATTERN 0, (0,0,0,0,0,0,0,0)
40 FOR I% = 0 TO 767
50   PUT TILE 0, (I% MOD 32, I% \ 32)
60 NEXT I%
```

---

## 4. Reading a tile: `TILE()`

`TILE(x, y)` returns the tile number currently displayed at a text position. It works in screen modes `0` to `2`:

```basic
10 SCREEN 2
20 SET TILE ON
30 SET TILE PATTERN 65, (255,129,129,129,129,129,129,255)
40 PUT TILE 65, (10, 5)
50 IF TILE(10, 5) = 65 THEN LOCATE 0, 0 : PRINT "TILE 65 FOUND"
60 A$ = INPUT$(1)
```

`TILE()` reads the **name table**, so it only reports which tile number is placed at that screen cell. It does not inspect the pattern or the color.

---

## 5. Tile patterns

### 5.1 Inline pattern

```text
SET TILE PATTERN <n>, (<l0>, ..., <l7>) [, <bank>]
```

Each element is one row of the 8x8 pattern. Up to eight rows are accepted. Only the supplied rows are written; empty entries and omitted trailing rows are skipped, leaving the current pattern content unchanged:

```basic
10 SCREEN 2
20 SET TILE PATTERN 65, (255,129,129,129,129,129,129,255)
30 SET TILE PATTERN 66, (,,,,,,,255)   ' only the last row is set
40 SET TILE PATTERN 67, (255)          ' only the first row is set
```

A ninth row is rejected at compile time, so a tile never overwrites the next one:

```basic
50 SET TILE PATTERN 65, (1,2,3,4,5,6,7,8,9)   ' compile error
```

### 5.2 Array pattern

```text
SET TILE PATTERN <n>, <4 integer pattern buffer array> [, <bank>]
GET TILE PATTERN <n>, <4 integer pattern buffer array> [, <bank>]
```

The buffer is a `DIM`-declared integer array with four elements. Each integer packs two consecutive pattern bytes: the low byte is written first and the high byte second. The complete array therefore holds the eight rows of the tile.

```basic
10 SCREEN 2
20 SET TILE ON
30 DIM PB%(3), QB%(3)
40 PB%(0) = &H0C03 : PB%(1) = &HB08C
50 PB%(2) = &HC0B0 : PB%(3) = &H30C0
60 SET TILE PATTERN 65, PB%()
70 PUT TILE 65, (10, 5)
80 GET TILE PATTERN 65, QB%()
90 PRINT HEX$(QB%(0)); " "; HEX$(QB%(1)); " "; HEX$(QB%(2)); " "; HEX$(QB%(3))
100 A$ = INPUT$(1)
```

Only a declared array is accepted as a buffer. A literal or a scalar variable is rejected:

```basic
10 GET TILE PATTERN 65, 1      ' compile error
20 A = 1
30 GET TILE COLOR 5, A         ' compile error
```

---

## 6. Tile colors

Tile colors use one byte per row. The high nibble is the foreground color and the low nibble is the background color:

```text
byte = (foreground AND 15) * 16 + (background AND 15)
```

Values above `15` are masked to four bits, so they cannot corrupt the neighboring nibble.

### 6.1 Scalar foreground and background

```text
SET TILE COLOR <n>, <foreground>, <background> [, <bank>]
```

```basic
10 SCREEN 2
20 SET TILE ON
30 SET TILE COLOR 65, 4, 8       ' foreground 4, background 8
40 SET TILE COLOR 66, 2, 8, 1    ' same colors, only in bank 1
```

When only one scalar is supplied, it is used as the foreground and the background defaults to `0`:

```basic
50 F% = 7
60 SET TILE COLOR 67, F%
```

### 6.2 Per-row color arrays

```text
SET TILE COLOR <n>, (<fc0>, ..., <fc7>) [, (<bc0>, ..., <bc7>) [, <bank>]]
```

Up to eight foreground rows may be supplied, followed by an optional array of up to eight background rows. Only the foreground rows present in the tuple are updated, so omitted rows keep their previous colors. When a background row is not supplied for an updated row, its background defaults to `0`.

```basic
10 SCREEN 2
20 SET TILE ON
30 SET TILE COLOR 65, (1,2,3,4,5,6,7,8)
40 SET TILE COLOR 66, (1,2,3,4,5,6,7,8), (15,14,13,12,11,10,9,8)
50 SET TILE COLOR 67, (1,2,3,4)    ' updates rows 0-3 only
```

### 6.3 Color buffer array

```text
SET TILE COLOR <n>, <4 integer color buffer array> [, <bank>]
GET TILE COLOR <n>, <4 integer color buffer array> [, <bank>]
```

As with patterns, four integers hold the eight color bytes; each integer packs two consecutive rows, low byte first. Each byte must already contain the packed foreground/background nibbles.

```basic
10 SCREEN 2
20 SET TILE ON
30 DIM C%(3), G%(3)
40 C%(0) = &H1F26 : C%(1) = &H3443
50 C%(2) = &H5B6A : C%(3) = &H7C8D
60 SET TILE COLOR 65, C%()
70 SET TILE COLOR 66, C%(), 2
80 GET TILE COLOR 65, G%()
90 PRINT HEX$(G%(0)); " "; HEX$(G%(1)); " "; HEX$(G%(2)); " "; HEX$(G%(3))
100 A$ = INPUT$(1)
```

A non-array identifier in the color position is a scalar foreground/background value, while a `DIM`-declared array selects the buffer form.

Screen mode `0` has no color table, so `SET TILE COLOR` is a no-op there.

---

## 7. Flipping and rotating a pattern

Both commands modify the tile pattern stored in VRAM in place:

```text
SET TILE FLIP <n>, <dir: 0=horizontal, 1=vertical, 2=both> [, <bank>]
SET TILE ROTATE <n>, <dir: 0=left, 1=right, 2=180 degrees> [, <bank>]
```

Literal directions outside `0` to `2` are rejected at compile time.

```basic
10 SCREEN 2
20 SET TILE ON
30 SET TILE PATTERN 65, (128,128,128,240,0,0,0,0)
40 PUT TILE 65, (10, 5)

50 SET TILE FLIP 65, 0        ' mirror horizontally
60 PUT TILE 65, (12, 5)

70 SET TILE FLIP 65, 1        ' mirror vertically
80 PUT TILE 65, (14, 5)

90 SET TILE ROTATE 65, 1      ' rotate 90 degrees clockwise
100 PUT TILE 65, (16, 5)

110 SET TILE ROTATE 65, 2     ' rotate 180 degrees
120 PUT TILE 65, (18, 5)

130 A$ = INPUT$(1)
```

`SET TILE FLIP` and `SET TILE ROTATE` change the pattern for every cell that uses that tile number. To animate only one object, give it its own tile number or copy the pattern to a free tile before transforming it.

---

## 8. Pattern and color banks

Screen modes `2` and `4` may hold three pattern banks and three color banks. Each bank provides 256 tile numbers. The bank parameter selects where a pattern or color operation is applied:

| Bank value | `SET TILE PATTERN/COLOR/FLIP/ROTATE` | `GET TILE PATTERN/COLOR` |
|---|---|---|
| `0`, `1`, `2` | That single bank | That single bank |
| `3` or greater | All three banks | Bank `0` |
| omitted | All three banks | Bank `0` |

The `SET` default is therefore "write to all banks", while the `GET` default is "read from bank 0", because a single read buffer cannot represent three banks.

```basic
10 SCREEN 2
20 SET TILE ON

30 ' Write the same pattern to all three banks
40 SET TILE PATTERN 90, (1,2,3,4,5,6,7,8), 3

50 ' Write a different pattern only to bank 1
60 SET TILE PATTERN 91, (11,12,13,14,15,16,17,18), 1

70 ' Get the pattern back from bank 1
80 DIM Q%(3)
90 GET TILE PATTERN 91, Q%(), 1

100 ' A bank value above 2 also means "all banks"
110 SET TILE PATTERN 92, (21,22,23,24,25,26,27,28), 200

120 ' GET with bank 3 or greater reads bank 0
130 GET TILE PATTERN 90, Q%(), 3
```

Screen modes `0` and `1` have a single pattern table, so the bank parameter is accepted but ignored. A scalar variable can be used as the bank:

```basic
10 BK% = 2
20 SET TILE COLOR 65, (1,2,3,4), BK%
```

Only a scalar expression is accepted as a bank; an array is rejected.

---

## 9. Loading tile resources

Tile data can be compressed into the ROM and loaded at runtime.

### 9.1 Screen files with `SCREEN LOAD`

`FILE` embeds an `.SCn` screen file and the compiler packs it automatically.
`SCREEN LOAD` displays it at runtime:

```basic
FILE "SCREEN.SC2"   ' resource 0
10 SCREEN 2
20 SCREEN OFF
30 SCREEN LOAD 0
40 SCREEN ON
50 A$ = INPUT$(1)
```

Screen files can be produced by nMSXTiles or MSX Screen Converter. See [nMSXTiles Support](https://github.com/amaurycarvalho/msxbas2rom/wiki/nMT-Support) for details.

### 9.2 Packed pattern, color, and screen tables

```text
  Write a compressed resource (pletter) to the VRAM tile pattern table

    CMD WRTCHR <rsn>

  Write a compressed resource (pletter) to the VRAM tile color table

    CMD WRTCLR <rsn>

  Write a compressed resource (pletter) to the VRAM screen table

    CMD WRTSCR <rsn>
```

These commands activate tiled mode in screen 2 and force text-mode coordinates.

```basic
FILE "TILES.CHR.PLET5"   ' resource 0
FILE "COLORS.CLR.PLET5"  ' resource 1
FILE "SCREEN.SCR.PLET5"  ' resource 2

10 SCREEN 2
20 CMD WRTCHR 0
30 CMD WRTCLR 1
40 CMD WRTSCR 2
50 A$ = INPUT$(1)
```

### 9.3 MSX Tile Forge resources with `CMD MTF`

MSX Tile Forge produces `.SC4Pal`, `.SC4Tiles`, and `.SC4Map` resources. `CMD MTF` loads palettes and tilesets into VRAM and copies map data to the screen:

```basic
FILE "mtf.SC4Pal"    ' resource 0
FILE "mtf.SC4Tiles"  ' resource 1
FILE "mtf.SC4Map"    ' resource 2

10 SCREEN 2
20 CMD MTF 0                ' load palette
30 CMD MTF 1                ' load tileset
40 CMD MTF 2                ' copy the first map screen
50 A$ = INPUT$(1)
```

See [MTF Support](https://github.com/amaurycarvalho/msxbas2rom/wiki/MTF-Support) for the full operation and coordinate syntax.

---

## 10. Copying and scrolling screen areas

The following commands move blocks of the tile grid (screen modes `1`, `2`, and `4`):

```text
  Copy screen to array

    SCREEN COPY TO <array> [SCROLL <direction>]

  Copy array to screen

    SCREEN PASTE FROM <array>

  Do a screen scroll

    SCREEN SCROLL <direction>
```

`<direction>` uses the same values as `STICK()`, and the array must be large enough to hold the copied area.

```basic
10 SCREEN 2
20 SET TILE ON
30 DIM S%(767)
40 SCREEN COPY TO S%()
50 SCREEN SCROLL 5
60 SCREEN PASTE FROM S%()
70 A$ = INPUT$(1)
```

---

## 11. Complete example

The program below defines a blank tile and two game tiles, draws a background, moves one tile with the joystick, and reads its position back with `TILE()`.

```basic
10 ' TILE COMMANDS DEMO - SCREEN 2 TILED MODE
20 SCREEN 2 : SET TILE ON

30 ' Blank tile used to erase the moving tile
40 SET TILE PATTERN 0, (0,0,0,0,0,0,0,0)
50 SET TILE COLOR 0, 1, 1

60 ' Tile 65 from a 4-integer pattern buffer
70 DIM PB%(3)
80 PB%(0) = &H0C03 : PB%(1) = &HB08C
90 PB%(2) = &HC0B0 : PB%(3) = &H30C0
100 SET TILE PATTERN 65, PB%()
110 SET TILE COLOR 65, 4, 8

120 ' Tile 66 with per-row foreground and background colors
130 SET TILE PATTERN 66, (255,129,129,129,129,129,129,255)
140 SET TILE COLOR 66, (1,2,3,4,5,6,7,8), (15,14,13,12,11,10,9,8)
150 SET TILE FLIP 66, 0
160 SET TILE ROTATE 66, 1

180 ' Clear the screen with tile 0
190 FOR I% = 0 TO 767
200   PUT TILE 0, (I% MOD 32, I% \ 32)
210 NEXT I%
215 PUT TILE 66, (25, 10)

220 X% = 10 : Y% = 10

230 ' Draw the moving tile and report its position by reading the name table
240 PUT TILE 65, (X%, Y%)
250 IF TILE(X%, Y%) = 65 THEN LOCATE 0, 0 : PRINT "TILE 65 AT "; X%; ","; Y%; "   "

260 ' Read the joystick and move the tile
270 K% = STICK(0) OR STICK(1)
280 IF K% = 0 THEN 250
290 PUT TILE 0, (X%, Y%)
300 IF K% = 1 OR K% = 2 OR K% = 8 THEN Y% = Y% - 1
310 IF K% = 4 OR K% = 5 OR K% = 6 THEN Y% = Y% + 1
320 IF K% = 6 OR K% = 7 OR K% = 8 THEN X% = X% - 1
330 IF K% = 2 OR K% = 3 OR K% = 4 THEN X% = X% + 1
340 IF X% < 0 THEN X% = 0
350 IF X% > 31 THEN X% = 31
360 IF Y% < 0 THEN Y% = 0
370 IF Y% > 23 THEN Y% = 23
380 GOTO 240
```

Because `SET TILE FLIP 66, 0` and `SET TILE ROTATE 66, 1` transform the stored pattern, every cell using tile 66 shows the transformed version. Tile 65 stays unchanged because it has its own pattern.

---

## References

- [Handling Sprites](https://github.com/amaurycarvalho/msxbas2rom/wiki/Handling-Sprites)
- [Extended Commands](https://github.com/amaurycarvalho/msxbas2rom/wiki/Extended-Commands)
- [Extended Functions](https://github.com/amaurycarvalho/msxbas2rom/wiki/Extended-Functions)
- [Resource Directives](https://github.com/amaurycarvalho/msxbas2rom/wiki/Resource-Directives)
- [MSX Tile Forge Support](https://github.com/amaurycarvalho/msxbas2rom/wiki/MTF-Support)
- [nMSXTiles Support](https://github.com/amaurycarvalho/msxbas2rom/wiki/nMT-Support)
