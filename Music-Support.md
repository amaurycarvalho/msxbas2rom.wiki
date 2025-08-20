# Arkos Tracker Music Support

MSXBAS2ROM integrates **[Arkos Tracker music](https://julien-nevo.com/at3test/index.php/download/)** directly into compiled ROMs.

---

## Some Supported Commands
- `CMD PLYLOAD <music resource number>, <sound effects resource number>`
- `CMD PLYSONG <song number>`
- `CMD PLYPLAY`
- `CMD PLYMUTE`

---

## Example
```basic
FILE "music.akm"           ' resource 0
FILE "sound_effects.akx"   ' resource 1
10 CMD PLYLOAD 0, 1
10 CMD PLYSONG 0
20 CMD PLYPLAY
30 A$ = INPUT$(1)
40 CMD PLYMUTE
50 END
```

---

> 🎵 Learn more in [Extended Commands](Extended-Commands).