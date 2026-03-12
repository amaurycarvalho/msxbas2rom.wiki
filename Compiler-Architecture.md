# Compiler Architecture

This page explains the **inner workings** of MSXBAS2ROM.

---

## Flow
1. Lexical analysis;  
  - Source parsing in atomic lexemes.
2. Syntactic analysis;
  - Source syntactic tree build.
2. Semantic analysis;
  - Symbol table build and Z80 code assembly build.
3. Binary building.
  - Translation to ROM-compatible format;
  - Linking code;
  - Linking resources;
  - ROM output.

See more at [compiling process architectural model](https://github.com/amaurycarvalho/msxbas2rom/blob/master/doc/Architectural%20model.pdf)

---

## Design Goals
- MSX BASIC statements and functions compatibility;
- Cross-platform CLI tool (Linux, Windows and macOS);
- Expandability via new directives and commands;
- Speed.

---

📌 See also [Resource Directives](Resource-Directives), [Extended Commands](Extended-Commands) and [Extended Functions](Extended-Functions).

