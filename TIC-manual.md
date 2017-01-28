Welcome to the tic.computer wiki!

**CODE API**
    
* print   text [x y [color [fixed] ] ] -> text width
* cls     [color]
* pix     x y [color] -> color
* line    x0 y0 x1 y1 color
* rect    x y w h color
* rectb   x y w h color
* spr     id x y [colorkey [scale [flip:0..3 [rotate:0..3] ] ] ]
* [btn](btn)     [id: 0..5 8..13] -> pressed
* [btnp](btnp)    [id: 0..5 8..13 [hold period] ] -> pressed (but wasn't pressed in previous frame)
* sfx     [id [note [channel [volume:0..15 [speed:-4..3] ] ] ] ]
* map     [cellx celly cellw cellh [sx sy [colorkey] ] ]
* mget    cellx celly -> val
* mset    cellx celly val
* peek    addr -> val
* poke    addr val
* peek4   addr -> val
* poke4   addr val
* memcpy  dst src size
* memset  dst val size
* pmem    index:0..16 [val] -> val
* trace   msg
* time    -> ticks from a game start
