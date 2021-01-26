### Cartridge Metadata

``` lua               
-- title:  game title                     -- The name of the cart.
-- author: game developer                 -- The name of the developer.
-- desc:   short description              -- Optional description of the game.
-- script: lua (or moon/wren/js/fennel)   -- Identifies the scripting language used; Lua is the default and most commonly used for TC-80 development.
-- input:  gamepad (or mouse or keyboard) -- Selects gamepad, mouse or keyboard input source. All input types are enabled by default.
-- saveid: MyAwesomeGame                  -- Allows save data to be shared within multiple games on a copy of TIC.
```
NOTES:
* The **title** and **author** tags and a **cover image** are **required** for uploading to the official website.
* If your code is in an external file, **dofile** must be placed in the very first line, **before** the metadata. 

It's good practice to declare all these tags at the top of your source code. You can use one of the other scripting languages that TIC-80 supports by adding one the following to the metadata:

* For [Moonscript](https://github.com/leafo/moonscript) support add `-- script: moon` tag  
* For [Javascript (ES5)](javascript) support add `// script: js` tag  
* For [Fennel](https://fennel-lang.org) support add `;; script: fennel` tag  
* For [Wren](http://wren.io/) support add `// script: wren` tag  

To enable [mouse input](mouse-input) only (and disable gamepad/keyboard input) add the `-- input: mouse` tag.

Using a unique saveid for your game will keep pmem instead of relying on MD5 hash.

Please see [API Reference](API-Reference) for a full list of built-in functions or to download
a quick function reference cheat sheet.

### Using an External Editor

Remember, it's also easy to use an [external editor](external-editor) to write your code.