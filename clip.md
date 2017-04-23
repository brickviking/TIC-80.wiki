## rect
rect  [x y w h]

## Parameters:
* **x** : x [coordinate](coordinate) to allow drawing to screen
* **y** : y [coordinate](coordinate) to allow drawing to screen
* **w** : the width in pixels to limit draw area 
* **h** : the height in pixels to limit draw area   

## Description:
This function will limit what is drawn to the screen by x,y,w,h.
Things drawn outside of the parameters will not be drawn to the screen.

Calling ```trim()``` with no parameters will reset the draw area.