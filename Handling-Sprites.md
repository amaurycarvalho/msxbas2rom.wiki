# How To Manipulate Sprites with MSXBAS2ROM

This guide shows how to define, display, transform, and detect collisions between
sprites in `msxbas2rom`, and how to fine-tune collision geometry with
`SET SPRITE HITBOX`.

Related documents:

- [OpenSpec spec: sprites-handling](https://github.com/amaurycarvalho/msxbas2rom/tree/master/openspec/specs/sprites-handling/spec.md)
- [OpenSpec change: add-sprite-hitbox-margins](https://github.com/amaurycarvalho/msxbas2rom/tree/master/openspec/changes/archive/2026-09-14-add-sprite-hitbox-margins/proposal.md)
- [Integration test `hitbox.bas`](https://github.com/amaurycarvalho/msxbas2rom/tree/master/tests/integration/GRAPH/hitbox.bas)

---

## 1. Sprite size and screen mode

Sprite size is selected by the second parameter of the [SCREEN](https://www.msx.org/wiki/SCREEN) statement:

```basic
SCREEN <DisplayMode>, <SpriteSize>, <Keyclick>
```

| `<SpriteSize>` | Meaning                                                      |
| -------------- | ------------------------------------------------------------ |
| `0`            | Sprite size is 8 by 8 pixels (default value)                 |
| `1`            | Sprite size is 8 by 8 pixels, magnified to 16 by 16 pixels   |
| `2`            | Sprite size is 16 by 16 pixels                               |
| `3`            | Sprite size is 16 by 16 pixels, magnified to 32 by 32 pixels |

The effective sprite size (`SPRSIZ`, either 8 or 16 pixels) is used by the
pattern commands and by the collision hitbox. Changing the sprite size through
`SCREEN` clears the sprites and resets every hitbox to its default.

---

## 2. Loading sprite resources

`SPRITE LOAD` loads a [TinySprite](https://msx.jannone.org) compatible resource
(`.SPR`):

```basic
SPRITE LOAD <resource>
```

- Export your sprites as a Backup and save it as a `.SPR` text file.
- Use with sprite size parameter `2` or `3` on the `SCREEN` statement.
- Alternatively you can use `BLOAD "file.spr",S`.

See the [TinySprite support page](https://github.com/amaurycarvalho/msxbas2rom/wiki/TS-Support)
for details.

---

## 3. Sprite color

```basic
SET SPRITE COLOR <n>, <8 integers color buffer array>
GET SPRITE COLOR <n>, <8 integers color buffer array>
```

Example:

```basic
10 DIM CB%(7)
20 GET SPRITE COLOR 0, CB%
30 SET SPRITE COLOR 1, CB%
```

---

## 4. Sprite pattern

```basic
SET SPRITE PATTERN <n>, <16 integers pattern buffer array>
GET SPRITE PATTERN <n>, <16 integers pattern buffer array>
```

Example:

```basic
10 DIM PB%(3,3)
20 GET SPRITE PATTERN 0, PB%
30 SET SPRITE PATTERN 1, PB%
```

A 16x16 sprite consumes four 8x8 pattern slots, so its pattern number must be a
multiple of 4.

The 32 pattern bytes are the four 8x8 quadrants of the 16x16 sprite in this
order:

| Buffer bytes | Quadrant     |
| ------------ | ------------ |
| 0-7          | top-left     |
| 8-15         | bottom-left  |
| 16-23        | top-right    |
| 24-31        | bottom-right |

Because `SET SPRITE PATTERN` takes an integer array, each pair of consecutive
bytes is packed into one integer (low byte first), and MSX BASIC stores the
array with the first index varying fastest. For a `DIM PB%(3,3)` buffer this
gives:

| Array elements         | Quadrant     |
| ---------------------- | ------------ |
| `PB%(0,0)`..`PB%(3,0)` | top-left     |
| `PB%(0,1)`..`PB%(3,1)` | bottom-left  |
| `PB%(0,2)`..`PB%(3,2)` | top-right    |
| `PB%(0,3)`..`PB%(3,3)` | bottom-right |

Within each group, `PB%(i,k)` packs two consecutive rows of that quadrant:
the low byte is the first row and the high byte is the second row.

See more detailed examples in
[test94.bas](https://github.com/amaurycarvalho/msxbas2rom/tree/master/tests/integration/GRAPH/test94.bas) and
[test96.bas](https://github.com/amaurycarvalho/msxbas2rom/tree/master/tests/integration/GRAPH/test96.bas).

---

## 5. Flipping and rotating a pattern

```basic
SET SPRITE FLIP <n>, <dir: 0=horizontal, 1=vertical, 2=both>
SET SPRITE ROTATE <n>, <dir: 0=left, 1=right, 2=180 degrees>
```

Both commands operate in place on the sprite pattern stored in VRAM.

---

## 6. Sprite collision: `COLLISION()`

`COLLISION()` reports whether sprites overlap, using the effective collision
rectangle of each sprite:

```basic
<-1=no collision | collided sprite number> = COLLISION( <-1=any sprite | sprite1> [, <sprite2>] )
```

| Form                    | Result                                                                          |
| ----------------------- | ------------------------------------------------------------------------------- |
| `COLLISION()`           | returns a collided sprite number if any sprite collided with another, else `-1` |
| `COLLISION(<n>)`        | returns a sprite number if sprite `<n>` collided with another sprite, else `-1` |
| `COLLISION(<n1>, <n2>)` | returns `<n2>` if sprite `<n1>` collided with sprite `<n2>`, else `-1`          |

Examples:

```basic
' Beep if any sprite collided with each other:
SN% = COLLISION(-1)
IF SN% >= 0 THEN BEEP

' Beep if any sprite collided with sprite 2:
SN% = COLLISION(2)
IF SN% >= 0 THEN BEEP

' Beep if sprite 4 collided with sprite 5:
SN% = COLLISION(5)
IF SN% = 4 THEN BEEP

' Beep if sprite 5 collided with sprite 4 (direct test):
SN% = COLLISION(5, 4)
IF SN% >= 0 THEN BEEP

' Beep if sprite 0 collided with sprite 1 (direct test):
SN% = COLLISION(0, 1)
IF SN% >= 0 THEN BEEP
```

By default each sprite is treated as its full rectangular area (8x8 or 16x16).
To make the collision area match the visible shape of a sprite, use
`SET SPRITE HITBOX`.

---

## 7. Fine-tuning collision: `SET SPRITE HITBOX`

`SET SPRITE HITBOX` configures a per-sprite collision rectangle by shrinking the
full sprite rectangle with four margins (in pixels): `LEFT`, `TOP`, `RIGHT`, and
`BOTTOM`.

### 7.1 Syntax

| Command                                                        | Effect                                                               |
| -------------------------------------------------------------- | -------------------------------------------------------------------- |
| `SET SPRITE HITBOX ON`                                         | resets all 32 sprites to zero margins (full rectangle, enabled)      |
| `SET SPRITE HITBOX OFF`                                        | disables collision for all 32 sprites                                |
| `SET SPRITE HITBOX AUTO`                                       | derives the hitbox of all sprites from their VRAM pattern (one-shot) |
| `SET SPRITE HITBOX <sprite>`                                   | resets one sprite to zero margins (enabled)                          |
| `SET SPRITE HITBOX <sprite> ON`                                | same as `SET SPRITE HITBOX <sprite>`                                 |
| `SET SPRITE HITBOX <sprite> OFF`                               | disables collision for one sprite                                    |
| `SET SPRITE HITBOX <sprite> AUTO`                              | derives one sprite's hitbox from its VRAM pattern (one-shot)         |
| `SET SPRITE HITBOX <sprite>, <left>, <top>, <right>, <bottom>` | sets explicit margins; omitted trailing margins default to `0`       |

Examples:

```basic
SET SPRITE HITBOX ON
SET SPRITE HITBOX OFF
SET SPRITE HITBOX AUTO
SET SPRITE HITBOX 3
SET SPRITE HITBOX 3 ON
SET SPRITE HITBOX 3 OFF
SET SPRITE HITBOX 3 AUTO
SET SPRITE HITBOX 3, 2, 3, 2, 4
```

`SET SPRITE HITBOX ON` is the runtime default, so a program that never uses this
command keeps the previous full-rectangle behavior.

### 7.2 Margin semantics

Margins are expressed in pixels and reduce the collision rectangle of the
sprite. For a 16x16 sprite:

```text
                 LEFT              RIGHT
                   v                 v
         +---------+-----------------+---------+
         |         |                 |         |
         |         |                 |         |
TOP >    +---------+-----------------+---------+
         |         |                 |         |
         |         |   collision     |         |
         |         |     area        |         |
         |         |                 |         |
BOTTOM > +---------+-----------------+---------+
         |         |                 |         |
         |         |                 |         |
         +---------+-----------------+---------+
```

The following constraints apply, where `SPRSIZ` is the current effective sprite
size (8 or 16 pixels):

```text
0 <= LEFT   <= SPRSIZ
0 <= TOP    <= SPRSIZ
0 <= RIGHT  <= SPRSIZ
0 <= BOTTOM <= SPRSIZ

LEFT + RIGHT <= SPRSIZ
TOP  + BOTTOM <= SPRSIZ
```

Out-of-range values are clamped at runtime so the collision rectangle never
inverts. A zero-width or zero-height collision area is valid and represents a
non-colliding sprite:

```basic
SET SPRITE HITBOX 1, 8, 0, 8, 0    ' zero-width area on a 16x16 sprite
SET SPRITE HITBOX 1, 0, 8, 0, 8    ' zero-height area on a 16x16 sprite
```

### 7.3 `AUTO`

`SET SPRITE HITBOX AUTO` computes, once, the bounding rectangle of the visible
pixels of each sprite's current VRAM pattern. A pixel is visible when its
pattern bit is set; the sprite color is ignored. A fully transparent sprite is
disabled and never participates in a collision.

`AUTO` is a one-shot calculation. Changing the pattern afterwards does not
change the hitbox until `AUTO` is executed again. The collision routines never
read VRAM; only `AUTO` does.

### 7.4 Persistence and reset

- Hitbox configuration is persistent. Moving a sprite with `PUT SPRITE` does not
  change its hitbox.
- `SET SPRITE HITBOX <sprite> OFF` disables the sprite but keeps its margins.
- `SET SPRITE HITBOX <sprite>` and `SET SPRITE HITBOX <sprite> ON` reset the
  margins to zero and re-enable the sprite.
- Clearing the sprites or changing the sprite size through `SCREEN` resets every
  hitbox to the default full rectangle.

`COLLISION()` keeps the same public interface; only the geometry it uses
changes. The effective collision rectangle of a sprite is its current position
combined with the configured margins.

For the full design rationale, see
[add-sprite-hitbox-margins change](https://github.com/amaurycarvalho/msxbas2rom/tree/master/openspec/changes/archive/2026-09-14-add-sprite-hitbox-margins/proposal.md).

---

## 8. The AABB test

Collision between two sprites is decided with an **axis-aligned bounding box**
(AABB) test. Each sprite is approximated by a rectangle aligned with the screen
axes, defined by its top-left corner `(x0, y0)` and its bottom-right corner
`(x1, y1)`. `SET SPRITE HITBOX` shrinks this rectangle so it fits the visible
shape more closely.

Two rectangles A and B overlap when all four of these conditions are true:

```text
bx0 < ax1
ax0 < bx1
by0 < ay1
ay0 < by1
```

```text
Sprite A                       Sprite B
(x0,y0)----------+             (bx0,by0)---------+
        |         |                     |         |
        |    A    |                     |    B    |
        |         |                     |         |
        +---------(x1,y1)               +---------(bx1,by1)
```

Because the rectangles are aligned with the axes, the test only needs
comparisons; no multiplication, division, or square roots are required, which
keeps `COLLISION()` fast on the Z80. The trade-off is that an AABB can be a
loose approximation of a non-rectangular sprite, which is exactly what the
hitbox margins are meant to compensate for.

References:

- [Bounding volume — Wikipedia](https://en.wikipedia.org/wiki/Bounding_volume)
- [Collision detection — Wikipedia](https://en.wikipedia.org/wiki/Collision_detection)
- [Minimum bounding box — Wikipedia](https://en.wikipedia.org/wiki/Minimum_bounding_box)

---

## 9. Complete example

The listing below is a trimmed version of the integration test
[`hitbox.bas`](https://github.com/amaurycarvalho/msxbas2rom/tree/master/tests/integration/GRAPH/hitbox.bas). It keeps only the
normal-size 16x16 sprite (`SCREEN 2,2`) and loads the sprite pattern with
`SET SPRITE PATTERN` instead of `SPRITE$()`. The pattern is the 16x16 version of
the small 8x8 drawing used by the original test.

```basic
10 ' SET SPRITE HITBOX example - 16x16 sprites
20 DIM PB%(3,3)
25 SCREEN 2,2
30 GOSUB 400
35 M$ = "DEFAULT:" : GOSUB 500

50 SET SPRITE HITBOX 0,2,2,2,2
51 SET SPRITE HITBOX 1,2,2,2,2
52 M$ = "SHRINK BOTH:" : GOSUB 500

60 SET SPRITE HITBOX OFF
61 M$ = "OFF:" : GOSUB 500

70 SET SPRITE HITBOX ON
71 M$ = "ON:" : GOSUB 500

80 SET SPRITE HITBOX 0 OFF
81 M$ = "ONE OFF:" : GOSUB 500

90 SET SPRITE HITBOX 0 ON
91 M$ = "ONE ON:" : GOSUB 500

100 SET SPRITE HITBOX AUTO
101 M$ = "AUTO:" : GOSUB 500

110 SET SPRITE HITBOX 0
111 M$ = "RESET ONE:" : GOSUB 500

120 SET SPRITE HITBOX 1,3,2,3,2
121 M$ = "MARGIN OTHER:" : GOSUB 500

130 SET SPRITE HITBOX 0 AUTO
131 M$ = "ONE AUTO:" : GOSUB 500

140 END

' 16x16 sprite pattern: 32 bytes stored as 16 integers (column-major)
400 PB%(0,0)=&H3030 : PB%(1,0)=&H3030 : PB%(2,0)=&H0F0F : PB%(3,0)=&H3333
401 PB%(0,1)=&H3333 : PB%(1,1)=&H0F0F : PB%(2,1)=&H3030 : PB%(3,1)=&H3030
402 PB%(0,2)=&H0303 : PB%(1,2)=&H0303 : PB%(2,2)=&H3C3C : PB%(3,2)=&H3333
403 PB%(0,3)=&H3333 : PB%(1,3)=&H3C3C : PB%(2,3)=&H0303 : PB%(3,3)=&H0303
404 SET SPRITE PATTERN 0, PB%
405 RETURN

' collision test harness
500 X% = 0 : Y% = 100
501 CLS : LOCATE 0, 0 : PRINT M$
510 PUT SPRITE 0,(X%, Y%),15,0
511 PUT SPRITE 1,(250 - X%,Y%),15,0
520 IF COLLISION(0,1) >= 0 OR X% > 200 THEN 530
521 X% = X% + 1
522 GOTO 510
530 B$ = INPUT$(1)

600 X% = 50 : Y% = 50
610 PUT SPRITE 0,(X%, Y%),15,0
611 PUT SPRITE 1,(150 - X%, 150 - Y%),15,0
620 IF COLLISION(0,1) >= 0 OR Y% > 100 THEN 630
621 X% = X% + 1 : Y% = Y% + 1
622 GOTO 610
630 B$ = INPUT$(1)

700 X% = 100 : Y% = 50
710 PUT SPRITE 0,(X%, Y%),15,0
711 PUT SPRITE 1,(X%, 150 - Y%),15,0
720 IF COLLISION(0,1) >= 0 OR Y% > 100 THEN 730
721 Y% = Y% + 1
722 GOTO 710
730 B$ = INPUT$(1)

800 X% = 100 : Y% = 50
810 PUT SPRITE 0,(X%, Y%),15,0
811 PUT SPRITE 1,(150 - X%, 150 - Y%),15,0
820 IF COLLISION(0,1) >= 0 OR Y% > 100 THEN 830
821 X% = X% - 1 : Y% = Y% + 1
822 GOTO 810
830 B$ = INPUT$(1)

900 RETURN
```

Each collision test moves sprite 1 toward sprite 0 until `COLLISION(0,1)`
reports an overlap, prints the name of the active hitbox configuration, and
waits for a key. The same program can be run with the different `SET SPRITE
HITBOX` forms to observe how the collision distance changes.

---

## 10. References

- [OpenSpec change `add-sprite-hitbox-margins`](https://github.com/amaurycarvalho/msxbas2rom/tree/master/openspec/changes/archive/2026-09-14-add-sprite-hitbox-margins/proposal.md)
- [Integration test `hitbox.bas`](https://github.com/amaurycarvalho/msxbas2rom/tree/master/tests/integration/GRAPH/hitbox.bas)
- [Integration test `test94.bas`](https://github.com/amaurycarvalho/msxbas2rom/tree/master/tests/integration/GRAPH/test94.bas)
- [Integration test `test96.bas`](https://github.com/amaurycarvalho/msxbas2rom/tree/master/tests/integration/GRAPH/test96.bas)
- [TinySprite](https://msx.jannone.org)
- [TinySprite support (wiki)](https://github.com/amaurycarvalho/msxbas2rom/wiki/TS-Support)
- [Bounding volume — Wikipedia](https://en.wikipedia.org/wiki/Bounding_volume)
- [Collision detection — Wikipedia](https://en.wikipedia.org/wiki/Collision_detection)
- [Minimum bounding box — Wikipedia](https://en.wikipedia.org/wiki/Minimum_bounding_box)
