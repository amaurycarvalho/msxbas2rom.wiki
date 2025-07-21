# Usage
## Syntax

`msxbas2rom [options] <filename.bas>`

## Options

* -h or -? = help
* -q  = quiet (no verbose)
* -d  = debug mode (show details)
* -c  = compile mode (default)
* -x  = extended memory scheme mode (MegaROM, compile mode)
* -s  = generate symbols for OpenMSX debugger (compile mode)
* -p  = tokenized p-code mode (deprecated)
* -t  = turbo mode (or use CALL TURBO instructions, deprecated)
* --doc = display documentation
* --ver = display version history
* --scc = Konami with SCC MegaROM format support
* --lin = register line numbers (compile mode)
* --nsr = no strip remark lines (tokenized/turbo mode, deprecated)

## Output

`<filename.rom>`