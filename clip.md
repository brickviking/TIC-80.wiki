## clip
`clip  [x y width height]`

## Parameters:
* **x** : x [coordinate](coordinate) of the top left of the clipping region
* **y** : y [coordinate](coordinate) of the top left of the clipping region
* **width** : width of the drawing area in pixels
* **height** : height of the drawing area in pixels

## Description:
This function limits drawing to a clipping region or 'viewport' defined by `x`,`y`, `width`, and `height`.
Items drawn outside of this area will not be visible.

Calling `clip()` with no parameters will reset the drawing area to the entire screen.

## Example:
``` lua
-- clip example
-- author: PaulR
-- script: lua

local BLACK=0
local BLUE=8
local c=false

function TIC()
	cls(BLACK)
	if c then
		-- limit drawing to a 100 pixel wide/high
		-- region, with top left at 60,20
		clip(60,20,100,100)
		-- cls() is also affected by
		-- the clipping region 
		cls(BLUE)
	else
		-- reset to entire screen
		clip()
	end
	print("Press 'Up' To Toggle",60,0)
	print("Clipping",90,20)
	if btnp(0) then c=not c end
	
end

```