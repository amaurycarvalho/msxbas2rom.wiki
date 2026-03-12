# VSCode Integration Guide

This document describes how to integrate **MSXBAS2ROM** development with
**Visual Studio Code** using:

-   **Makefile**
-   **VSCode tasks.json**
-   **openMSX debug automation using Tcl scripts**

This setup allows a streamlined workflow for compiling, running, and
debugging MSX BASIC programs converted to ROM using **MSXBAS2ROM**.

------------------------------------------------------------------------

# Overview

The development workflow becomes:

    VSCode Build (Ctrl+Shift+B)
            ↓
    Makefile executes MSXBAS2ROM
            ↓
    ROM and NOI debug symbols generated
            ↓
    VSCode Test task launches openMSX (Ctrl+Shift+T)
            ↓
    debug.tcl loads symbols and configures debugging

Artifacts produced during compilation:

| File | Purpose |
|--------|--------------------------|
| `.rom` | Compiled MSX ROM |
| `.noi` | Symbol/debug information |
| `.bas` | Original BASIC source |

The `.noi` file allows the debugger in **openMSX** to map addresses to
labels and symbols.

------------------------------------------------------------------------

# Project Structure

Recommended project layout:

    project/
    │
    ├── program.bas
    ├── program.rom
    ├── program.noi
    │
    ├── Makefile
    ├── debug.tcl
    ├── .gitignore
    └── .vscode/
        └── tasks.json

------------------------------------------------------------------------

# Makefile

The Makefile controls the build pipeline and emulator execution.

Targets included:

-   `all` → compile BASIC into ROM
-   `test` → launch emulator with debugging
-   `clean` → remove generated files

## Example Makefile

``` makefile
# MSXBAS2ROM Project Makefile

BAS := $(firstword $(wildcard *.bas))
BASE := $(basename $(BAS))

COMPILER := msxbas2rom
EMULATOR := openmsx

ROM := $(firstword $(wildcard $(BASE)*.rom))
NOI := $(BASE).noi

.PHONY: all clean test

all:
	$(COMPILER) $(BAS) -a --noi

test:
	@ROM_FILE=$$(ls $(BASE)*.rom | head -n 1); \
	echo "Running $$ROM_FILE"; \
	$(EMULATOR) -cart $$ROM_FILE -script debug.tcl

clean:
	rm -f *.rom *.noi *.omds *.symbol *.cdb
```

## Explanation

### Build

    make all

Runs:

    msxbas2rom program.bas -a -s

Which generates:

    program.rom
    program.noi

### Test

    make test

Launches the emulator:

    openmsx -cart program.rom -script debug.tcl

## Example .gitignore

```
# binaries and symbols
.rom
.noi
.omds
.symbol
.cdb
```

------------------------------------------------------------------------

# VSCode Integration

VSCode uses **tasks.json** to run build and test commands.

This allows:

-   build via **Ctrl+Shift+B** with problem highlighting
-   test via **Ctrl+Shift+T** with quick emulator launch

------------------------------------------------------------------------

# tasks.json

Location:

    .vscode/tasks.json

## Example configuration

``` json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "build",
      "type": "shell",
      "command": "make all",
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "problemMatcher": {
        "owner": "msxbas2rom",
        "fileLocation": ["relative", "${workspaceFolder}"],
        "pattern": {
          "regexp": "^(.+\\.bas):(\\d+): ERROR: (.+)$",
          "file": 1,
          "line": 2,
          "message": 3
        }
      }
    },
    {
      "label": "clean",
      "type": "shell",
      "command": "make clean",
      "problemMatcher": []
    },
    {
      "label": "test",
      "type": "shell",
      "command": "make test",
      "group": {
        "kind": "test",
        "isDefault": true
      },
      "problemMatcher": []
    }
  ]
}
```

------------------------------------------------------------------------

# Problem Matcher

The **problemMatcher** allows VSCode to detect compiler errors and jump
directly to the corresponding source line.

Example compiler output:

    test1.bas:5: ERROR: FOR without a NEXT

The matcher extracts:

| Field   | Value |
|---------|--------------------|
| file    | test1.bas |
| line    | 5 |
| message | FOR without a NEXT |

VSCode will highlight the error in the editor automatically.

------------------------------------------------------------------------

# openMSX Debug Automation

The **openMSX emulator** supports automation through **Tcl scripts**.

Using:

    openmsx -cart program.rom -script debug.tcl

The emulator will execute the script after startup.

This enables:

-   automatic loading of debug symbols
-   breakpoints
-   debugger initialization
-   execution tracing

------------------------------------------------------------------------

# debug.tcl

The `debug.tcl` file configures the debugging environment.

## Example debug.tcl

``` tcl
# debug.tcl

puts "==== MSXBAS2ROM Debug Session ===="

# find first .noi file in current directory
set noi_files [glob -nocomplain *.noi]

if {[llength $noi_files] == 0} {
    puts "No .noi file found."
    return
}

# get first file
set noi_file [lindex $noi_files 0]

# remove extension to get ROM name
set rom [file rootname $noi_file]

puts "ROM base name: $rom"

puts "Loading debug symbols..."
debug load_symbols $noi_file

puts "Setting initial breakpoint..."
debug set_bp START_PGM

debug show

puts "Debugger ready."
```

------------------------------------------------------------------------

# Useful openMSX Debug Commands

### Breakpoint

    debug set_bp ADDRESS

Example:

    debug set_bp 0x4010
    debug set_bp START_PGM
    debug set_bp END_PGM

### Continue execution

    debug cont

### Step instruction

    debug step

### Remove breakpoint

    debug remove_bp ID

### Read memory

    debug read memory 0x8000
    debug read memory VAR_CURSEGM

------------------------------------------------------------------------

# Development Workflow

Typical cycle during development:

### 1 Compile

    Ctrl+Shift+B

Runs:

    make all

### 2 Run in Emulator

    Ctrl+Shift+T
    or
    Tasks: Run Task → test 

Which runs:

    make test

### 3 Emulator starts with debugger

    openmsx -cart program.rom -script debug.tcl

Symbols from `.noi` are loaded automatically.

------------------------------------------------------------------------

# Advantages of this Setup

This integration provides:

-   fast compile/test cycle
-   automated emulator launch
-   integrated error navigation
-   debugger automation
-   reproducible builds

It brings a **modern development workflow** to **MSX BASIC ROM
development**.

------------------------------------------------------------------------

📌 See also: [Debugging with OpenMSX](Debugging_with_OpenMSX) and [Reference Guide](Documentation).

