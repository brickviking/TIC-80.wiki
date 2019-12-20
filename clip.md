## clip
clip  [x y w h]

## Parameters:
* **x** : x [coordinate](coordinate) of the top left of the clipping region
* **y** : y [coordinate](coordinate) of the top left of the clipping region
* **w** : width of the drawing area in pixels
* **h** : height of the drawing area in pixels

## Description:
This function limits drawing to a clipping region or 'viewport' defined by x,y,w,h.
Things drawn outside of this area will not be visible.

Calling ```clip()``` with no parameters will reset the draw area to the entire screen.