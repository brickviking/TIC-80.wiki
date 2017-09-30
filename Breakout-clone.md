# Simple Breakout clone


```lua
function init()
 -- variables
 backgroundColor = 0

 -- our player
 player = {
  x = 50,
  y = 120,
  width = 24,
  height = 4,
  color = 8,
  speed = {
   x = 0,
   max = 4
  }
 }	
end

init()

function TIC()
 cls(backgroundColor)	
end
```