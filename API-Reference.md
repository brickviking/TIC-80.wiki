You can download a quick API reference sheet suitable for viewing or printing here: [PDF](https://cdn.discordapp.com/attachments/290475506875367424/504321039732310031/tic80_reference.pdf) or [PNG](https://wow.thanos.church/i/9hx9.png)

### Callbacks

Callbacks are functions that your game defines and that TIC-80 calls automatically.  Every game at a minimum must define a `TIC()` function.

* [TIC()](tic) - The main update/draw callback. Called 60 times per second (60 FPS). **Required.**
* [SCN(line)](SCN) - Called before each scanline is painted (allowing for things like per line palette swaps, etc). _Optional._
* [OVR()](OVR) - Called on every frame. You can draw things like a HUD on a separate layer (with a separate palette) _Optional._

### Functions

#### Drawing

* [circ](circ) - Draw filled circle
* [circb](circb) - Draw circle border
* [clip](clip) - Set screen clipping region
* [cls](cls) - Clear the screen
* [font](font) - Print string with font defined in foreground sprites
* [line](line) - Draw line
* [map](map) - Draw map region on the screen
* [pix](pix) - Set/Get pixel color on the screen
* [print](print) - Print string with system font
* [rect](rect) - Draw filled rectangle
* [rectb](rectb) - Draw rectangle border
* [spr](spr) - Draw sprite by ID, can be rotated or flipped
* [tri](tri) - Draw filled triangle
* [textri](textri) - Draw triangle filled with texture


#### Input

* [btn](btn) - Get gamepad button state in current frame
* [btnp](btnp) - Get gamepad button state according to previous frame
* [key](key) - Get keyboard button state in current frame
* [keyp](keyp) - Get keyboard button state relative to previous frame
* [mouse](mouse) - Get XY and press state of mouse/touch

#### Sound

* [music](music) - Play music track by ID
* [sfx](sfx) - Play SFX by ID on specific channel

#### Memory

* [memcpy](memcpy) - Copy bytes in RAM
* [memset](memset) - Set byte values in RAM
* [pmem](pmem) - Save integer value to persistent memory
* [peek](peek) - Read a byte value from RAM
* [peek4](peek4) - Read a half byte value from RAM
* [poke](poke) - Write a byte value to RAM
* [poke4](poke4) - Write a half byte value to RAM
* [sync](sync) - Copy modified sprites/map to the cartridge

#### Utilities

* [fget](fget) - Returns sprite flag (0.80)
* [fset](fset) - Set sprite flag (0.80)
* [mget](mget) - Retrieve a map tile at given coordinates
* [mset](mset) - Update a map tile at given coordinates
* [time](time) - Returns how many milliseconds have passed since game started
* [tstamp](tstamp) - Returns the current Unix timestamp in seconds (0.80)

#### System

* [reset](reset) - Reset game to initial state (0.60)
* [exit](exit) - Interrupt program and return to console
* [trace](trace) - Trace string to the Console
