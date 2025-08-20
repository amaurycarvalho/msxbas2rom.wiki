# Compiler Architecture

This page explains the **inner workings** of MSXBAS2ROM.

---

## Flow
1. Source parsing;
2. Tokenization (if applicable);
3. Translation to ROM-compatible assembly;
4. Linking resources;
5. ROM output.

See more at [Architectural Model](https://github.com/amaurycarvalho/msxbas2rom/blob/master/doc/Architectural%20model.pdf)

---

## Design Goals
- MSX BASIC statements and functions compatibility;
- Cross-platform CLI tool (Linux, Windows and macOS);
- Expandability via new directives and commands;
- Speed.
