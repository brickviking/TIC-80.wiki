## clip
clip  [x y w h]

## Parameters:
* **x** : x [coordinate](coordinate) the drawing area should start on
* **y** : y [coordinate](coordinate) the drawing area should start on
* **w** : the drawing area's width in pixels
* **h** : the drawing area's height in pixels

## Description:
This function will limit what is drawn to the screen by x,y,w,h.
Things drawn outside of the parameters will not be drawn to the screen.

Calling ```clip()``` with no parameters will reset the draw area.