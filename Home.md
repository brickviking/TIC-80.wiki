![TIC logo](https://raw.githubusercontent.com/wiki/nesbox/tic.computer/images/logo.png)

# TIC-80 tiny computer
### https://tic.computer

**TIC-80** is a tiny computer which you can use to make, play, and share tiny games. There are built-in tools for development: code, sprites, maps, sound editors and the command line, which is enough to create a mini retro game. When you are finished, you can export a cartridge file, which can be stored and played on the website. Also, the game can be packed into a game player that works on all popular platforms and which you can distribute as you wish. To make a retro styled game, the whole process of creation takes place under some technical limitations: 240x136 pixels [display](coordinate), a 16 color [palette](palette), 256 8x8 color sprites, 4 channel sound, etc.

## Manual

1. [Specification](#specification)
1. [Console](#console)
1. [Code Editor](#code-editor)
1. [Sprite Editor](#Sprite-editor)
1. [Map Editor](#map-editor)
1. [SFX Editor](#sfx-editor)
1. [Music Editor](#music-editor)
1. [Hotkeys](#hotkeys)
1. [Command Line Arguments](#command-line-arguments)
1. [Supported Platforms](#supported-platforms)
1. [Credits](#credits)

## Specification

    Display     240x136 pixels, 16 colors palette
    Input       2 gamepads with 8 buttons or mouse
    Sprites     256 8x8 foreground sprites and 256 8x8 background tiles
    Map         240x136 cells, 1920x1088 pixels
    Sound       4 channels (with editable waveform envelopes)
    Code        64KB of Lua or Moonscript or JavaScript

```
+-----------------------------------+
|           80K RAM LAYOUT          |
+-------+-------------------+-------+
| ADDR  | INFO              | SIZE  |
+-------+-------------------+-------+
| 00000 | SCREEN            | 16320 |
| 03FC0 | PALETTE           | 48    |
| 03FF0 | PALETTE MAP       | 8     |
| 03FF8 | BORDER COLOR      | 1     |
| 03FF9 | SCREEN OFFSET     | 2     |
| 03FFB | GAMEPAD MASK      | 1     |
| 03FFC | GAMEPAD           | 2     |
| 03FFE | ...               | 2     |
| 04000 | SPRITES           | 16384 |
| 08000 | MAP               | 32640 |
| 0FF80 | PERSISTENT MEMORY | 28    |
| 0FF9C | SOUND REGISTERS   | 72    |
| 0FFE4 | WAVEFORMS         | 256   |
| 100E4 | SFX               | 4224  |
| 11164 | MUSIC PATTERNS    | 11520 |
| 13E64 | MUSIC TRACKS      | 408   |
| 13FFC | MUSIC POS         | 4     |
| 14000 | ...               | 0     |
+-------+-------------------+-------+
```

[Full memory layout specification](RAM)

## Console

![Console Demo](https://raw.githubusercontent.com/wiki/nesbox/tic.computer/images/console.gif)

### Available Commands
* `help` - Show available commands
* `ram` - Show 80K [RAM](RAM) layout
* `exit` - Exit the application
* `new [lua | moon | js]` - Create new _Hello World_ cartridge
* `load <cart> [sprites | map | cover | code | sfx | music | palette]` - Load cartridge <cart> from the local filesystem (you can type cart name without .tic extension), also you can load only data section (sprites, map...) from other cart
* `save <cart>` - Save cartridge <cart> to the local filesystem
* `run` - Run current project
* `dir` - Show list of local files
* `cd` - Change directory
* `mkdir` - Make directory
* `folder` - Open working directory in OS (Windows, Linux, MacOSX)
* `add` - Show file open dialog to add file to TIC
* `del <file>` - Delete <file> from the filesystem
* `get <file>` - Show file save dialog to download file
* `export [html | native | sprites | cover | map]` - Export HTML, NATIVE build of game or sprites and cover as .gif
* `import [sprites | cover | map]` - Import sprites or cover from .gif
* `cls` - Clear screen
* `demo` - Install demo carts
* `config [save]` - Show **config.lua** file editor, use **save** param to save current configuration
* `keymap` - Configure keyboard buttons mapping

## Code Editor

![Code Editor Demo](https://raw.githubusercontent.com/wiki/nesbox/tic.computer/images/code.gif)

### Cartridge Metadata

``` lua
-- title:  game title
-- author: game developer
-- desc:   short description
-- script: lua (or moonscript or moon or js)
-- input:  gamepad (or mouse)
-- saveid: MyAwesomeGame
```

It's a good practice to declare all these tags on top of source code.  
If you want to enable [Moonscript](moonscript) support add `-- script: moon` tag  
If you want to enable [Javascript](javascript) support add `// script: js` tag  
To enable [mouse input](mouse-input) (and turn off gamepad) add `-- input: mouse` tag

Using a unique saveid for your game will keep pmem instead of relying on MD5 hash.

### Special Functions
* [TIC](tic) - Main function called at 60 fps
* [scanline](scanline) - Called on every line render, has one parameter
* [init](init)

### Functions
* [print](print) - Print string with system font
* [font](font) - Print string with font defined in foreground sprites
* [clip](clip) - Set screen clipping region
* [cls](cls) - Clear the screen
* [pix](pix) - Set/Get pixel color on the screen
* [line](line) - Draw line
* [rect](rect) - Draw filled rectangle
* [rectb](rectb) - Draw rectangle border
* [circ](circ) - Draw filled circle
* [circb](circb) - Draw circle border
* [spr](spr) - Draw sprite by ID, can rotate or flip
* [btn](btn) - Get gamepad button state in current frame
* [btnp](btnp) - Get gamepad button state according to previous frame
* [sfx](sfx) - Play SFX by ID on specific channel
* [map](map) - Draw map region on the screen
* [mget](mget) - Get map tile index
* [mset](mset) - Set map tile index
* [music](music) - Play music track by ID
* [peek](peek) - Read a byte value from RAM
* [poke](poke) - Write a byte value to RAM
* [peek4](peek4) - Read a half byte value from RAM
* [poke4](poke4) - Write a half byte value to RAM
* [memcpy](memcpy) - Copy bytes in RAM
* [memset](memset) - Set byte values in RAM
* [pmem](pmem) - Save integer value to persistent memory
* [trace](trace) - Trace string to the Console
* [time](time) - Returns how many ticks passed from game started
* [mouse](mouse) - Get XY and press state of mouse/touch
* [sync](sync) - Copy modified sprites/map to the cartridge
* [tri](tri) - Draw filled triangle
* [exit](exit) - Interrupt program and return to console

### Using external code editors

There are two methods with which you can edit code in an external editor:
* add `dofile('game.lua')` to the first line and place `game.lua` near TIC exe
* or use `tic cart.tic -code game.lua` [command line parameters](#command-line-arguments) to inject your code to the cartridge

[Visual Studio Code extension](https://marketplace.visualstudio.com/items?itemName=Gi972.tic80-vscode) for TIC-80 made by [@Gi972](https://github.com/Gi972)

[API user snippets for Visual Studio Code](https://gist.github.com/Viza74/40a180155049dd26af378f51a92b6033) made by [@Viza74](https://github.com/Viza74)

[Sublime Text 3 package](https://github.com/AlRado/Sublime-TIC-80) - Syntax highlighting and auto-complete TIC-80 functions in Sublime Text. By [@AlRado](https://github.com/AlRado)

## Sprite Editor

![Sprite Editor Demo](https://raw.githubusercontent.com/wiki/nesbox/tic.computer/images/sprite.gif)

## Map Editor

![Map Editor Demo](https://github.com/Redstoners/random/blob/master/tic-80/map_editor_demo.gif?raw=true)

## SFX Editor

You can define 64 sound effects which also can be used in the _Music Editor_ as instruments.

So, we can play _8 octaves_ each with _12 semitones_ using predefined **Square**, **Triangle**, **Saw** or **Noise** wave (or you can design your own wave in the **Waveform Editor**). The whole point of the editor you can change base note _frequency_, _volume_ or _wavetype_ over time, on the Wave tab you can jump from wave to wave, on the Arpeggio - jump from note to note relative to base note, on Pitch - change base note frequency.

Call `sfx(id)` to run your sound effect

## Music Editor

Track is just a table with notes, click on color circle to enable pattern and press `Z` `S` `X` `D` `C` `V` `G` `B` `H` `N` `J` `M` buttons to enter notes.

## Hotkeys

    ESC                     switch console/editor
    ALT+~                   show console
    ALT+1/F1                show code editor
    ALT+2/F2                show sprite editor
    ALT+3/F3                show map editor
    ALT+4/F4                show sfx editor
    ALT+5/F5                show music editor
    F11/ALT+ENTER           fullscreen/window mode
    CTRL+R/ENTER            run current project
    CTRL+X/C/V              cut/copy/paste in code, sprite and sfx editors
    CTRL+S                  save cart
    ARROWS                  navigate in sprite editor, move map in map editor, navigate music tracker
    CTRL                    show spritesheet in map editor
    CTRL+Z/y                undo/redo changes
    CTRL+F                  find in code editor
    CTRL+G                  go to line in code editor
    CTRL+O                  show code outline
    F7                      assign cover image
    F8                      take a screenshot
    SHIFT+ENTER             play pattern from cursor position in the music editor

## Command Line Arguments

Native versions of TIC support some arguments when call from console or other programs.  
It supports absolute and relative paths. Useful when using external editors.

    tic game.tic ==> load the cartridge and run game
    tic -code game.lua ==> load and run the code without startup animation
    tic game.tic -code game.lua ==> load cartridge, inject the code and run without startup animation
    tic > log.txt ==> all trace output is redirect to file log.txt
    tic | Out-File log.txt ==> same as upper one but in case of PowerShell
    tic cart.tic -sprites blahblah.gif ==> inject sprites to cart.tic

## Supported Platforms

TIC is developed with pure C language and with SDL, LUA libraries.
That's why all have to work on all popular platforms without problems:

    HMTL5               done
    Windows             done
    Windows 10 UWP      done
    Linux 32/64bit      done
    Android             done
    Mac OS X            done
    iOS
    Raspberry Pi
    Pocket CHIP         done

## Credits

Filippo Rivato - [Twitter @HomineLudens](https://twitter.com/HomineLudens)  
Fred Bednarski - [Twitter @level27geek](https://twitter.com/level27geek)  
Al Rado - [Twitter @alrado2](https://twitter.com/alrado2)  
Trevor Martin - [Twitter @trelemar](https://twitter.com/trelemar)  