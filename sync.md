## sync
`sync [mask=0] [bank=0] [tocart=false]`

The pro version of TIC-80 contains 8 memory banks. To switch between these banks, `sync` can be used to either load contents from a memory bank to runtime, or save contents from the active runtime to a bank. The function can only be called once per frame.

## Parameters:
* **mask** : mask of sections you want to switch:
``` lua
tiles   = 1<<0 -- 1
sprites = 1<<1 -- 2
map     = 1<<2 -- 4
sfx     = 1<<3 -- 8
music   = 1<<4 -- 16
palette = 1<<5 -- 32
flags   = 1<<6 -- 64
```
`0` - will switch all the sections  
`1 | 2 | 4` - will switch _tiles_, _sprites_ and _map_ sections, for example
* **bank** : memory bank, can be 0...7.
* **toCart** : `true` - save sprites/map/sound from runtime to bank, `false` - load data from bank to runtime. 

If you have manipulated the runtime memory (e.g. by using [mset](mset)), you can reset the active state by calling `sync(0,0,false)`. This resets the whole runtime memory to the contents of bank 0.

Note that `sync` is not used to load _code_ from banks; this is done automatically.

## sync (pre-0.60)
`sync [toCart=true]`

## Parameters (pre-0.60):
* **toCart** : `true` - to move sprites/map/sound from runtime to cart, `false` - to restore data from cart (can be useful to reset all the data)

sprite/map data restores on every startup.
Call sync() api to save sprite/map data modified during runtime.

In older versions of TIC-80, calling `sync` was not required to save runtime map and sprite data. Sync should be called any time changes to the sprites and map are made during runtime if you'd like the changes to be applied.
