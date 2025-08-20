# Compiling Code

This section explains how to compile MSX BASIC programs into ROMs using **MSXBAS2ROM**.

---

## Basic Compilation
```bash
msxbas2rom [options] <filename.bas>
```

- Generates `<filename.rom>` as output.
- Default mode is **compile** (`-c`) generating a 32k or 48k ROM file.

## Examples
```bash
msxbas2rom mygame.bas
msxbas2rom -c mydemo.bas
```

For advanced options, see the [Usage Guide](Usage).

---

## Statements supported:

```text
     DEFDBL, DEFINT, DEFSNG, DEFSTR, DIM,
     REM, END, CLS, BEEP, PRINT, INPUT, LINE INPUT,
     GOTO, GOSUB, RETURN, SOUND, PLAY,
     RANDOMIZE, LET, FOR/NEXT, DATA, READ, RESTORE,
     IF/THEN/ELSE, IF/GOTO/ELSE, IF/GOSUB/ELSE,
     LOCATE, COLOR, SCREEN, WIDTH, PSET, PRESET,
     LINE, CIRCLE, PAINT, DRAW, OUT, POKE, VPOKE
     SPRITE$, PUT SPRITE, ON...GOSUB, ON...GOTO,
     SWAP, WAIT, ON INTERVAL GOSUB, INTERVAL ON/OFF,
     ON KEY GOSUB, KEY ON/OFF, KEY() ON/OFF,
     ON STRIG GOSUB, STRIG() ON/OFF,
     ON SPRITE GOSUB, SPRITE ON/OFF,
     STOP, STOP ON/OFF, ON STOP GOSUB, CMD,
     SET SCROLL, SET PAGE, COPY, PUT TILE,
     SET TILE COLOR, SET TILE PATTERN,
     OPEN, CLOSE, MAXFILES, DEF USR, BLOAD,
     PRINT USING, SET VIDEO, COPY SCREEN
```

---

## Functions supported:

```text
     INT, FIX, RND, SIN, COS, TAN, ATN, EXP,
     LOG, SQR, VAL, TIME, SGN, ABS, ASC, INKEY,
     LEN, CSNG, CDBL, CINT, CHR$, INKEY$, INPUT$,
     SPACE$, SPC, TAB, STRING$, STR$, LEFT$, RIGHT$, MID$,
     INSTR, OCT$, HEX$, BIN$, PEEK, VPEEK, INP, POS, LPOS,
     CSRLIN, STRIG, STICK, PDL, PAD, BASE, VARPTR,
     PLAY, VDP, POINT, COLLISION, FRE, HEAP, TILE,
     RESOURCE, USR, PSG, MSX, NTSC, TURBO, MAKER,
     USING$, PLYSTATUS

     TIME and MID$ assignments
     VDP assignment
```

---

## Data types, operators and operations supported:

```text
     Integer, Float, String, Fixed Bidimensional Arrays
     Math expressions and basic operators (+-*/^)
     OR, AND, XOR, EQV, IMP, NOT, MOD, SHL, SHR
     &h0000, &o0000, &b00000000
```

---

## Limitations and differences:

```text
     - Minimum hardware requirements for compiled programs:
       * MSX1 machine (with ROM BIOS and ROM BASIC);
       * 16kb of RAM for running as Cartridge without resources;
       * 32kb of RAM for running as Cartridge with resources;
       * 64kb of RAM for running with ExecROM (for 32kb ROMs) or ODO
         (for 48kb ROMs) via disk driver or Caslink3/CASDuino/MSX2CAS
         via cassete;
       * 64kb Memory Mapper and/or MegaRAM for running with SofaRun;
       * MegaROM compiled mode needs a Memory Mapper and/or MegaRAM with
         at least the same size as the final ROM for running it in memory
         with ExecROM (note: not required for running as ASCII8 or Konami SCC
         Cartridge in emulators);
     - Partial file support (OPEN "GRP:", PRINT #...);
     - No dynamic arrays (REDIM);
     - No variant data type (only string, integer and single);
     - All variables has an unique data type (dont change in runtime);
     - Variables are not initialized at startup (do it yourself);
     - Default data type is single (use DEFINT A-Z to modify it to integer);
     - Singles cannot be used with boolean operations;
     - Printing numerical decimal values above 9999 will result in
       scientific notation;
     - Printing will not wrap the full numeric data on the next line, 
       instead it will just wrap the characters that don't fit.
     - CIRCLE tracing and aspect parameters not supported;
     - STOP works like END;
     - CMD WRTSCR/CMD WRTCHR activate the tiled mode in screen 2, forcing text
       mode coords;
     - LOCATE/PRINT works in graphical mode (screen 2+) without use of
       OPEN 'GRP:'. When in screen 2 tiled mode, it works similar as text
       mode coords (faster output);
     - PUT TILE <char>, (x,y) - for tiled mode used with screens 0-2;
     - COPY works only with graphical parameters (no files support) just
       like: COPY (x0,y0)-(x1,y1) TO (x2,y2);
       COPY ... TO <ram address> / COPY <ram address> TO ... is accepted
       instead of COPY <array>... (try HEAP() as <ram address>);
       When in screen 2 tiled mode, it works with text mode coords;
     - IDATA (integer data) and IREAD (integer read) works similar as DATA/READ
       but use less ROM memory and its faster. Use IRESTORE <position> to
       change the pointer position on binary files resources;
     - BLOAD works only to load standard screen files (.SCn) and TinySprite
       compatible files (.SPR). You need to inform a file name as literal (no
       via variables) because it will be loaded into ROM (it will activate
       MegaROM mode). Ex: BLOAD "file.sc5", S;
     - RANDOMIZE statement (without parameters) works like a RND(-TIME)
       function;
     - FRE() return free RAM size only (doesnt accept parameters);
     - HEAP() return first free RAM address;
     - TILE(x,y) return character from position (screens mode 0-2);
     - MSX() return current machine version (0: MSX1, 1: MSX2,
       2: MSX2+, 3: MSXturboR);
     - NTSC() return true to a NTSC (or PAL-M) machine and false to a PAL one;
     - TURBO() return true to cpu turbo mode (R800 or 5.37mhz) or false
       to standard mode (Z80/3.57mhz). Use with CMD TURBO...
     - VDP() without parameters return VDP version (0: TMS9918A, 1: V9938,
       2: V9958, x: VDP ID);
     - MAKER() return the manufacturer ID [1:ASCII/Microsoft, 2:Canon, 3:Casio,
       4:Fujitsu, 5:General, 6:Hitachi, 7:Kyocera, 8:Matsushita (Panasonic),
       9:Mitsubishi, 10:NEC, 11:Nippon Gakki (Yamaha), 12:JVC, 13:Philips,
       14:Pioneer, 15:Sanyo, 16:Sharp, 17:SONY, 18:Spectravideo, 19:Toshiba,
       20:Mitsumi, 21:Telematica, 22:Gradiente, 23:Sharp Brazil,
       24:GoldStar(LG), 25:Daewoo, 26:Samsung,
       212:1chipMSX/Zemmix Neo(KdL firmware)];
       Works only in some MSX2 machines;
     - RESOURCE(number) return resource start address (use with COPY);
     - COLLISION() return if any sprite collided with another sprite, else
       return -1;
     - COLLISION(<n>) return if a sprite <n> collided with another sprite,
       else return -1;
     - COLLISION(<n1>,<n2>) return n2 if sprite n1 collided with n2, else
       return -1;
     - INKEY() is an alternative to INKEY$, but returning an integer instead;
     - IPEEK()/IPOKE is similar to PEEK()/POKE, but applied for integer data; 
     - DATA statements allocate space in resources page and will be compiled to
       a 48kb ROM;
     - PRINT USING support only numerical formatting symbols (#+-.*$,^0) and
       works the same way as USING$() function. For exponential display,
       include more # in the format string until the correct value is
       displayed. Use 0 char symbol to fill the value with left zeros;
     - USING$(format$, number) works just like PRINT USING statement;
     - SET/GET DATE and SET/GET TIME adopts a customized syntax;
     - F1..F10 function keys return ASCII codes 246 to 255 respectively;
     - Spaces on your line code, REMs and blank lines not affect compiled code
       size, but if your include it on your program it can help the compilation
       process (not need for strip spaces from your code anymore);
     - Resources total size are limited to 16kb (for FILE directive), and
       when compiled generates 48kb ROMs thats can run as cartridge or in RAM
       with SofaRUN or ODO loaders (ExecROM do not support this ROM size);
     - Arkos Tracker 2 player use the minimalist binary file (AKM and AKX),
       with songs composed to play at 50hz, exported at 0100 address, and must
       be included as the first resource in the list (AKM as 1st and AKX as 2nd);
     - PT3 player support is now deprecated, dont use it. Also, it cannot be
       used in concurrence with Arkos Tracker 2 player too.
```

---

## Statements not supported:

```text
     AUTO, BLOAD, BSAVE, CALL, CLOAD,
     CONT, CSAVE, DEF FN, DELETE, EOF, ERASE,
     ERL, ERR, ERROR, FILES, FN, FPOS, FIELD,
     GET, GET DATE, GET TIME, IPL, LIST, LLIST,
     LOAD, LOC, LSET, LPRINT, MERGE, RSET,
     MOTOR, NEW, PUT, PUT KANJI, RENUM, RUN, SAVE,
     SET ADJUST, SET BEEP, SET DATE, SET PASSWORD,
     SET PROMPT, SET SCREEN, SET TIME,
     SET TITLE, TROFF, TRON,
     RESUME, ON ERROR GOTO, CLEAR
```

---

See also [Resource Directives](Resource-Directives), [Extended Commands](Extended-Commands) and [Extended Functions](Extended-Functions).
