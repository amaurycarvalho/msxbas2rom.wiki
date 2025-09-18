# Arkos Tracker Music Support

MSXBAS2ROM integrates **[MSX Tile Forge](https://github.com/DamnedAngel/msx-tile-forge?tab=readme-ov-file#msx-tile-forge)** screen maps directly into compiled ROMs.

---

## Command syntax

```basic
CMD MTF <resource number> [, <map operation> [, <x|col> [, <y|row>] ] ]

  map operation: 
    0 = col/row of the screen in the map (fully screens relative coords)
    1 = x/y start of screen in the map (absolute coords)
```

---

## Examples

### Loading fully screens using relative coords 

Use it when your program implement fixed screens.

```basic
FILE "mtf.SC4Pal"           ' 0
FILE "mtf.SC4Tiles"         ' 1
FILE "mtf.SC4Map"           ' 2 (.SC4Super it's also included automatically)

10 SCREEN 2

20 CMD MTF 0                ' load palettes from resource 0
21 CMD MTF 1                ' load tileset from resource 1

30 CMD MTF 2                ' load map's from resource 2 (1st col and 1st row screen, operation=0)
31 A$ = INPUT$(1)

40 CMD MTF 2, 0, 1          ' load map's 2nd col and 1st row screen (1,0) with relative coords (operation=0)
41 A$ = INPUT$(1)

50 CMD MTF 2, 0, 2          ' load map's 3rd col and 1st row screen (2,0) with relative coords (operation=0)
51 A$ = INPUT$(1)

60 CMD MTF 2, 0, 0, 1       ' load map's 1st col and 2nd row screen (0,1) with relative coords (operation=0)
61 A$ = INPUT$(1)

70 CMD MTF 2, 0, 2, 1       ' load map's 3rd col and 2nd row screen (2,1) with relative coords (operation=0)
71 A$ = INPUT$(1)

80 CMD MTF 2, 0, 1, 2       ' load map's 2nd col and 3rd row screen (1,2) with relative coords (operation=0)
81 A$ = INPUT$(1)

```

### Loading any screen position from the map using absolute coords

Use it when your program needs to implement screen scrolls.

```basic
FILE "mtf.SC4Pal"           ' 0
FILE "mtf.SC4Tiles"         ' 1
FILE "mtf.SC4Map"           ' 2 (.SC4Super it's also included automatically)

10 SCREEN 2, 2, 0
20 CMD MTF 0                ' load palettes
30 CMD MTF 1                ' load tileset

40 X% = 0 : Y% = 0

50 CMD MTF 2, 1, X%, Y%     ' load screen started at x,y into the map (absolute coords, operation=1)

60 K% = STICK(0) OR STICK(1)
61 IF INKEY = 27 THEN END
62 IF K% = 0 THEN 60

70 IF K% = 1 OR K% = 2 OR K% = 8 THEN Y% = Y% - 1 
71 IF K% = 4 OR K% = 5 OR K% = 6 THEN Y% = Y% + 1
72 IF K% = 6 OR K% = 7 OR K% = 8 THEN X% = X% - 1
73 IF K% = 2 OR K% = 3 OR K% = 4 THEN X% = X% + 1
74 GOTO 50
```

Downloadable code examples [here](https://github.com/amaurycarvalho/msxbas2rom/tree/master/test/integration/MTF).

---

## Notes

```text
     - Arkos Tracker player use the minimalist binary file (AKM and AKX),
       with songs composed to play at 50hz, exported at 0100 address, and must
       be included as the first resource in the list (AKM as 1st and AKX as 2nd);
     - PT3 player support is now deprecated, dont use it. Also, it cannot be
       used in concurrence with Arkos Tracker 2 player too.
```

---

> 💡 Learn more in [Extended Commands](Extended-Commands).