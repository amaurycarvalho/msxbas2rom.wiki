# Turbo Mode and Machine Detection (MSX2+ / MSX turbo R)

This guide explains how to use the extended command `CMD TURBO` and the functions `TURBO()`, `MSX()`, `NTSC()`, `VDP()` and `MAKER()` in programs compiled by MSXBAS2ROM, with a focus on software that targets **MSX2+** and **MSX turbo R**.

Typical goals:

- run CPU-bound BASIC code faster on machines that support a turbo mode;
- refuse to start on machines that are too old;
- choose graphics/VRAM features based on the VDP generation;
- adapt to the video standard (NTSC/PAL) without hardcoding it;
- identify a machine (best effort) through the manufacturer ID.

> All five functions return an **integer numeric value** and take **no parameters** (the one exception, `VDP(<n>)`, is covered below). They are implemented by the compiled kernel, so they do not require any `FILE` resource or extra setup.

---

## 1. Quick reference

| Feature | Syntax | Returns / effect |
| --- | --- | --- |
| CPU turbo switch | `CMD TURBO <expr>` | `0` = standard speed, `1` = turbo. No-op on MSX1/MSX2 without turbo. |
| Turbo state | `TURBO()` | `1` if turbo is active, `0` otherwise. |
| Machine class | `MSX()` | `0` MSX1, `1` MSX2, `2` MSX2+, `3` MSX turbo R. |
| Video standard | `NTSC()` | `-1` (true) on NTSC/PAL-M, `0` (false) on PAL. |
| VDP generation | `VDP()` | `0` TMS9918A, `1` V9938, `2` V9958, other = raw VDP ID. |
| Manufacturer | `MAKER()` | Manufacturer ID, best effort (see caveats). |

---

## 2. `CMD TURBO` — switching the CPU speed

```
CMD TURBO <expression>
```

The expression is evaluated at runtime, so variables and arithmetic are allowed:

```basic
10 SPEED% = 1
20 CMD TURBO SPEED%
```

### Behavior by machine

| Machine | `CMD TURBO 0` | `CMD TURBO 1` |
| --- | --- | --- |
| MSX1 / MSX2 (no turbo) | ignored | ignored |
| MSX2+ with turbo hardware (e.g. Panasonic FS-A1WX) | 3.58 MHz Z80 | 5.37 MHz |
| MSX turbo R | Z80 mode | R800 ROM mode |

The kernel decides what to do from `MSX()`:

- **MSX2+**: writes the turbo control ports (I/O `64h`/`65h`). This only takes effect on models that implement the turbo hardware (not every MSX2+ does).
- **MSX turbo R**: calls the BIOS `CHGCPU` routine. Only `CHGCPU` modes `0` (Z80) and `1` (R800 ROM) are supported.
- **MSX1/MSX2**: the command returns immediately without touching the machine.

### Argument clamping on MSX turbo R

On MSX turbo R the argument is masked to its low bit before `CHGCPU` is called:

- `CMD TURBO 0` → mode `0` (Z80)
- `CMD TURBO 1` → mode `1` (R800 ROM)
- `CMD TURBO 2` → clamped to mode `0`
- any even value → `0`; any odd value → `1`

**R800 DRAM mode (mode `2`) is intentionally unsupported.** It remaps memory and would break the ROM/RAM/mapper layout used by the compiled program, so it is never selected and `TURBO()` never reports `2`.

### Notes

- Turbo affects the **CPU clock only**. VDP commands, VRAM access and PSG/video timing keep running at their own clocks. Code that is limited by VDP waits gains little; arithmetic, loops and compiled BASIC gain the most.
- `CMD TURBO` is not automatically undone when the program ends. If you want the machine left in its original state, restore it explicitly (see recipes).
- The legacy `CALL TURBO` form is accepted as a compatibility no-op; use `CMD TURBO` for real control.

---

## 3. `TURBO()` — reading the current CPU state

```
<state> = TURBO()
```

Returns the **actual current state**, not the last requested value:

- `1` when turbo is active (5.37 MHz on MSX2+, R800 ROM mode on turbo R);
- `0` when the machine runs at standard Z80 speed, or when turbo is not available (MSX1/MSX2).

On MSX2+ the kernel reads the turbo status port, which is only meaningful on models that implement the turbo hardware. On MSX turbo R it calls the BIOS `GETCPU` routine; if `GETCPU` is not present, `TURBO()` returns `0`.

Use it to verify a switch or to remember the previous state:

```basic
10 OLD% = TURBO()
20 IF MSX() >= 2 THEN CMD TURBO 1
30 IF TURBO() THEN PRINT "TURBO IS ON"
40 CMD TURBO OLD%
```

---

## 4. `MSX()` — machine class detection

```
<version> = MSX()
```

Reads the BIOS version byte and returns:

| Value | Machine |
| --- | --- |
| `0` | MSX1 |
| `1` | MSX2 |
| `2` | MSX2+ |
| `3` | MSX turbo R |

This is the primary gate for turbo-capable software. Note that **MSX2+ and turbo R are different classes**: `MSX() = 2` is the class where the 5.37 MHz turbo switch may exist (model-dependent), while `MSX() = 3` means the R800 and `CHGCPU` are available.

```basic
10 M% = MSX()
20 IF M% < 2 THEN PRINT "MSX2+ OR TURBO R REQUIRED": END
30 IF M% = 3 THEN PRINT "TURBO R" ELSE PRINT "MSX2+"
```

---

## 5. `NTSC()` — video standard detection

```
<is_ntsc> = NTSC()
```

Returns `-1` (MSX BASIC "true") on an NTSC or PAL-M machine and `0` ("false") on a PAL machine.

```basic
10 IF NTSC() THEN PRINT "NTSC / PAL-M" ELSE PRINT "PAL"
```

Use it when timing, music tempo or delay loops must adapt to the refresh rate. Remember that `TIME` counts jiffies, so the same loop takes a different wall-clock time on 50 Hz and 60 Hz machines.

---

## 6. `VDP()` — VDP generation detection

```
<version> = VDP()
```

Without parameters it returns the VDP generation:

| Value | VDP | Typical machines |
| --- | --- | --- |
| `0` | TMS9918A | MSX1 |
| `1` | V9938 | MSX2 |
| `2` | V9958 | MSX2+, MSX turbo R |
| other | raw VDP ID | V9958 or later |

Use `VDP()` to choose between V9938 features and the V9958-only ones (SCREEN 8 and the V9958 high-color modes), and to avoid issuing commands the installed VDP cannot perform:

```basic
10 IF MSX() < 2 OR VDP() < 2 THEN PRINT "V9958 REQUIRED": END
20 SCREEN 5
```

`VDP(<n>)` with one numeric argument is also accepted for compatibility with the X-BASIC `VDP()` function; the parameter is passed through to the X-BASIC routine. Prefer the no-parameter form for generation detection.

---

## 7. `MAKER()` — manufacturer ID (best effort)

```
<maker> = MAKER()
```

Reads the manufacturer ID from I/O port `64h` and returns it complemented. Known IDs:

| ID | Manufacturer | ID | Manufacturer |
| --- | --- | --- | --- |
| `1` | ASCII / Microsoft | `14` | Pioneer |
| `2` | Canon | `15` | Sanyo |
| `3` | Casio | `16` | Sharp |
| `4` | Fujitsu | `17` | Sony |
| `5` | General | `18` | Spectravideo |
| `6` | Hitachi | `19` | Toshiba |
| `7` | Kyocera | `20` | Mitsumi |
| `8` | Matsushita (Panasonic) | `21` | Telematica |
| `9` | Mitsubishi | `22` | Gradiente |
| `10` | NEC | `23` | Sharp Brazil |
| `11` | Nippon Gakki (Yamaha) | `24` | GoldStar (LG) |
| `12` | JVC | `25` | Daewoo |
| `13` | Philips | `26` | Samsung |
|  |  | `212` | 1chipMSX / Zemmix Neo (KdL firmware) |

**Caveats**

- The manufacturer ID port is only implemented on some MSX2 machines.
- On MSX2+ and turbo R the same I/O port is shared with turbo-control logic, so the value can be meaningless there. Do not use `MAKER()` as the only branch condition for critical behavior.
- If the port does not implement an ID, the returned value is not reliable.
- Prefer `MSX()` and `VDP()` for capability decisions; use `MAKER()` only for optional cosmetic/branding choices.

---

## 8. Recommended recipes

### 8.1 Enable turbo for the whole program and restore it

```basic
10 OLD% = TURBO()
20 IF MSX() >= 2 THEN CMD TURBO 1
30 '
40 ' ... CPU-intensive program ...
50 '
60 CMD TURBO OLD%
70 END
```

`CMD TURBO OLD%` is safe on every machine: on MSX1/MSX2 it is ignored, on MSX2+/turbo R it restores the original state.

### 8.2 Require MSX2+ or turbo R

```basic
10 IF MSX() < 2 THEN PRINT "MSX2+ OR TURBO R REQUIRED": END
20 CMD TURBO 1
```

### 8.3 Require a real MSX turbo R

```basic
10 IF MSX() <> 3 THEN PRINT "TURBO R REQUIRED": END
20 CMD TURBO 1
30 IF TURBO() <> 1 THEN PRINT "TURBO NOT AVAILABLE": END
```

### 8.4 Use R800 only where it pays off

```basic
10 IF MSX() = 3 THEN CMD TURBO 1
20 '
30 ' ... arithmetic, string processing, compiled loops ...
40 '
50 IF MSX() = 3 THEN CMD TURBO 0
```

### 8.5 Verify the turbo R clamp

```basic
10 IF MSX() <> 3 THEN PRINT "TURBO R REQUIRED": END
20 CMD TURBO 1
30 PRINT "TURBO="; TURBO()     ' 1
40 CMD TURBO 2
50 PRINT "AFTER 2="; TURBO()   ' 0 - mode 2 is clamped, never reported
60 CMD TURBO 0
```

### 8.6 Measure the speed difference

`TIME` is expressed in jiffies and is coarse, so measure a loop rather than a single statement:

```basic
10 IF MSX() < 2 THEN PRINT "TURBO CAPABLE MACHINE REQUIRED": END
20 CMD TURBO 0
30 GOSUB 1000 : PRINT "STD="; D%
40 CMD TURBO 1
50 GOSUB 1000 : PRINT "TURBO="; D%
60 CMD TURBO 0
70 END
1000 T% = TIME : S% = 0
1010 FOR I% = 0 TO 10000 : S% = S% + I% : NEXT
1020 D% = TIME - T% : RETURN
```

### 8.7 Detect the VDP generation for graphics features

```basic
10 V% = VDP()
20 IF V% < 2 THEN PRINT "V9958 REQUIRED": END
30 SCREEN 7
```

### 8.8 Adapt to the video standard

```basic
10 IF NTSC() THEN JPS% = 60 ELSE JPS% = 50
20 ' JPS% = jiffies per second (60 on NTSC/PAL-M, 50 on PAL)
```

---

## 9. Compatibility and caveats

1. **CPU speed is not VDP speed.** SCREEN commands, `COPY`, palette changes and VRAM I/O stay bound by VDP timing. Turbo helps the CPU side of the program.
2. **Do not enter R800 DRAM mode.** `CMD TURBO 2` is clamped to `0`; there is no way to request mode `2` from compiled BASIC, and doing so is unsupported.
3. **Always restore the state** if the program returns to BASIC or to a loader and you enabled turbo.
4. **`TURBO()` reports reality.** It can return `0` right after `CMD TURBO 1` on a machine that has no turbo support.
5. **Timing-sensitive code** (direct PSG writes, cycle-counted delays) should be re-validated on MSX2+ and turbo R hardware. Faster code can expose missing I/O delays.
6. **`MAKER()` is best effort.** It is not a reliable capability test on MSX2+/turbo R.
7. **MSX2 (non-plus) has no turbo.** `MSX() = 1` means standard speed only; `CMD TURBO` is a safe no-op.
8. **Regression-testing hint:** programs that use turbo only for speed can run on the MSX2+ class, while programs that assert with `MSX() = 3`, `CHGCPU` limits or the clamp behavior need a real turbo R class machine.

---

## 10. Related documentation

- [Extended Commands](https://github.com/amaurycarvalho/msxbas2rom/wiki/Extended-Commands) — full command list, including `CMD TURBO`.
- [Extended Functions](https://github.com/amaurycarvalho/msxbas2rom/wiki/Extended-Functions) — `MSX()`, `NTSC()`, `TURBO()`, `VDP()`, `MAKER()` and the remaining general functions.
- [Z80 Binary Code integration](../misc/z80-binary-code.md) — embedding machine code, which is also affected by the selected CPU mode.
- [Resource Directives](https://github.com/amaurycarvalho/msxbas2rom/wiki/Resource-Directives) — how `FILE` resources are embedded.
- [Handling Tiles](https://github.com/amaurycarvalho/msxbas2rom/wiki/Handling-Tiles) and [Handling Sprites](https://github.com/amaurycarvalho/msxbas2rom/wiki/Handling-Sprites) — VDP-dependent features worth gating with `VDP()`.
