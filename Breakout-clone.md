# Simple Breakout clone

In this short tutorial we are going to create a simple breakout clone.
We will start with the following basic structure:

```lua
-- title:  game title
-- author: game developer
-- desc:   short description
-- script: lua

function init()
 -- here we initialize all our variables and game objects
end

init()

function TIC()
 -- here we will place our main game loop
 input()
 update()
 draw()
end

function input()
 -- so that the player can actually do something
end

function update()
 -- so that something is going on
end

function draw()
 -- so we can see something
end
```

This structure is general, and you can use it for every game. Be aware, that you have to call the init() function before the TIC() function.

## Our player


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