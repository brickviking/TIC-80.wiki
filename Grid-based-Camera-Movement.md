I know there's already another tutorial on a scrolling camera...  
https://github.com/nesbox/TIC-80/wiki/Camera-tutorial  
  
the above tutorial is really good, and even shows you how to make a "passive" camera!  
but I prefer Grid-based Movement for my games. and it didn't work well for me to use a smooth moving camera when my character simply jumps from one tile to the next. So Here's a quick tutorial on camera movement for a Grid-based game.  

## You can play the Complete Demo here: https://tic.computer/play?cart=250  
  
``` lua
-- title:  Grid-Based Camera
-- author: Bear Thorne
-- desc:   Scrolling Camera demo
-- script: lua

MAXX=30
MAXY=17

c={x=0,y=0}      --cam
p={x=8,y=10}     --player
e={x=64+7,y=23-2}--stationary object
function TIC()

 if btnp(0,6,6) and mget(p.x,p.y-1)<1 then 
  p.y=p.y-1
  c.y=c.y-1
 end
 if btnp(1,6,6) and mget(p.x,p.y+1)<1 then
  p.y=p.y+1
  c.y=c.y+1
 end
 if btnp(2,6,6) and mget(p.x-1,p.y)<1 then
  p.x=p.x-1
  c.x=c.x-1
 end
 if btnp(3,6,6) and mget(p.x+1,p.y)<1 then
  p.x=p.x+1
  c.x=c.x+1
 end

 cls(3)

 map(p.x-15,p.y-8,MAXX,MAXY)
 spr(256,15*8,8*8,0)
 spr(272,(e.x-c.x)*8,(e.y-c.y)*8,0)
end
```
  
Here's how it works...notice our player object: 
``` lua
p={x=0,y=0}
```
  
This keeps track of our player...sure that's normal. but look at the spr() function in charge of drawing the player to the screen:
```lua
spr(256,15*8,8*8,0)
```
It doesn't change to show the players current position! it just draws the player floating in the center of the screen! (30x17 visible map area...half is about 15x8...multiply by 8 for cell size to get the pixel coordinates)
  
now look at the map function:  
```lua
map(p.x-15,p.y-8,MAXX,MAXY)
```
  
this is where the magic happens. The map() function is told to draw the map starting at 15 cells to the left of the player, and 8 cells above the player. since that agrees with our player sprite's position...the "static" sprite always floats over our hero,
  
but what about items, and NPCs and bad guys?! How do we draw them so they move with the map?  
unfortunately, the drawing functions in TIC-80 draw things in screen coordinates, not map coordinates, so if you draw them on a portion of the map that's off-screen, they'll never be seen because they're actually drawn off the screen!  

That's 
feel free to use any of the above code in your own projects, and if you're feeling generous, leave a credit for me at the top of your file!

if you have questions, or requests for future tutorials, you can email me at bearknucklesketching@gmail.com