# nMSXTile Support

MSXBAS2ROM integrates **[nMSXTiles](https://launchpad.net/nmsxtiles)** screens directly into compiled ROMs.

---

## Command syntax

### Screen Extended Commands

```text
  Inhibits the screen display

    SCREEN OFF
        
    Also: CMD DISSCR

  Display the screen

    SCREEN ON
        
    Also: CMD ENASCR

  Enable/disable a page alternating effect on screen mode 5 and above via VDP R#1 (Cadari Bit) and R#13. Pass 0 to stop the effect.

    CMD PAGE <mode: 0=swap, 1=wave>, <delay #1: 0-15, 0=stop> [, <delay #2: 0-15, default=same as delay #1>]

  Load and display a screen resource

    SCREEN LOAD <resource>
    
```

### Screen Tiled Mode and Fonts Extended Commands

```text
  Fill screen 2 with spaces to use with SETFNT/PRINT

    CMD CLRSCR

  Load internal FONTs to VRAM font pattern table (screen mode >= 1)

    SET FONT <style number>[, <bank:0-2|empty=all>]
      0 = BIOS default font
      1 = Compile Zanac Style
      2 = Konami Gradius Style 1
      3 = Konami Gradius Style 2

    Also: CMD SETFNT <style number>[, <bank:0-2|empty=all>]

  Update tiled font color with current fore/background COLOR

    CMD UPDFNTCLR

  Set clipping on and off (screen modes 5 through 8, and same as '#C of xbasic)

    CMD CLIP <0=off | 1=on>

  Put a tile character into screen position (for tiled mode, screens 0-2)

    PUT TILE <n>, (<x>,<y>)

  Set tile color (for tiled mode, screens 1, 2 and 4)

    SET TILE COLOR <n>, <forecolor>, <backcolor> [, <bank:0-2, default=3=all>]

    SET TILE COLOR <n>, (<fc0>,...,<fc7>), (<bc0>,...,<bc7>) [, <bank:0-2, default=3=all>]

  Set tile pattern (for tiled mode, screens 0, 1, 2 and 4)

    SET TILE PATTERN <n>, (<l0>,...,<l7>) [, <bank:0-2, default=3=all>]

  Enable/Disable tiled mode (screens 2 and 4, for use with PRINT)

    SET TILE <ON|OFF>

  Copy screen to array (only for modes 1, 2 and 4)

    SCREEN COPY TO <array> [SCROLL <direction>]

    *direction = same as STRIG
  
  Copy array to screen (only for modes 1, 2, and 4)

    SCREEN PASTE FROM <array>
  
  Do a screen scroll (only for modes 1, 2 and 4)

    SCREEN SCROLL <direction>

    *direction = same as STRIG
    
```

---

## Examples

### Loading Screens

```basic
FILE "SCREEN.SC2"   ' resource 0 - for screen 2
FILE "SCREEN.SC5"   ' resource 1 - for screen 5
10 SCREEN 2
20 SCREEN OFF
30 SCREEN LOAD 0
40 SCREEN ON
50 A$ = INPUT$(1)
60 SCREEN 5
70 SCREEN OFF
80 SCREEN LOAD 1
90 SCREEN ON
100 A$ = INPUT$(1)    
```

### Enabling Screen Tiled Mode and Loading Built-in Fonts

```basic
10 SCREEN 2
20 SET TILE ON
30 SET FONT 1
40 PRINT "HELLO WORLD"
50 A$ = INPUT$(1)
60 END
```

### More examples

More downloadable code examples can be found [here](https://github.com/amaurycarvalho/msxbas2rom/tree/master/test/integration/MTF).

---

## Notes

- MTF support works only with MSX BASIC screen modes 2 and 4, with full screen size of 32 columns x 24 lines;
- If you are only using MSX1 machines in screen mode 2, you don't need to include the .SC4Pal resource in your program. But don't worry, if you include it anyway and call `CMD MTF`, it will be ignored when running on MSX1 machines;
- You only need to include .SC4Map file into your program as a resource, because .SC4Super will be included automatically with it;
- The compiler will convert the .SC4Map+.SC4Super files into an internal format to maximize loading speed at runtime. For this reason, the map resource will spend more ROM space than its source original files sizes combined;
- The theoretical maximum map size is around 510 full horizontal screens x 227 full vertical screens (totaling ~115 thousand screens), but MegaROM format (2048K max size) limits this to around 2600 full screens;
- Reserve the 32 to 127 tiles numbers range in your tileset bank to the ASCII table characters if you want to use `PRINT` statement. Create your own font set at this range or use [`SET FONT`](Extended-Commands#screen-tiled-mode-and-fonts-extended-commands-1) statement;
- Pass text mode coords (0 to 31 range for x and 0 to 23 range for y) when using the `LOCATE` statement with `PRINT`;
- Its almost certain that you will need to compile your program as a MegaROM format, because of the map sizes envolved. 

---

> 💡 Learn more in [Documentation Overview](Documentation).