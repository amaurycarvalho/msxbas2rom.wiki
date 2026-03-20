# VSCode Integration Guide

This document describes how to integrate **MSXBAS2ROM** development with **Visual Studio Code**.

You can do it in 3 ways, see below.

## 1. Via compiler `--vscode` parameter

When you use `--vscode` parameter on MSXBAS2ROM a `.vscode/` folder will be created at current path with a basic configuration that allows you to compile and run your code (openMSX emulator support only) inside VSCode.

Example:

```
msxbas2rom --vscode
```

Features enabled on VSCode:

- Compile: Ctrl+Shift+B
- Run on emulator: Ctrl+Shift+T
- Debug on emulator: F5

When you activate debug feature, the VSCode script will create Z80 breakpoints for each MSX-BASIC line on the openMSX emulator, so you can run it there step by step. 

## 2. Setting it up manually

You can write your own setup on VSCode.

See [here](msxbas2rom_vscode_manual_setup) for details.

## 3. Via a VSCode extension

The best way to debug your MSX-BASIC code compiled with MSXBAS2ROM is using a VSCode specialized extension.

There's a experimental one you can give a try: see [here](https://github.com/amaurycarvalho/vscode-msxbas2rom-debugger-extension) for details.

------------------------------------------------------------------------

📌 See also: [Debugging with OpenMSX](Debugging_with_OpenMSX) and [Reference Guide](Documentation).

