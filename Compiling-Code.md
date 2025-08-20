# Compiling Code

This section explains how to compile MSX BASIC programs into ROMs using **MSXBAS2ROM**.

---

## Basic Compilation
```bash
msxbas2rom [options] <filename.bas>
```

- Generates `<filename.rom>` as output.
- Default mode is **compile** (`-c`) generating a 32k or 48k ROM file.

---

## Supported Syntax
- MSX BASIC statements
- Flow control commands
- Variable and data type support
- Hardware requirements for generated ROMs

---

## Examples
```bash
msxbas2rom mygame.bas
msxbas2rom -d mydemo.bas
```

---

📌 For advanced options, see the [Usage Guide](Usage).