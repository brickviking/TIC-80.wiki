# !!!PAGE UNDER CONSTRUCTION!!!
![columns](https://user-images.githubusercontent.com/32113404/32440645-b87e3bc8-c2b9-11e7-9e37-0e21414d6b70.gif)  
This Level Generator is one I wrote myself.  
The goal was to end up with a "braid" maze.  
Which is just a maze without any dead-ends.  
  
Here's how it works:  
1. pick a **random point** in the level  
2. evaluate it by certain rules  
3. then decide wether to build a wall there or leave it blank  
  
This is opposite from the Drunk Walk Generator in that it starts with a blank room and adds the walls.  
So the first step will be to make the blank room.  
  
We need to fill the level with floor tiles.  
We'll use nested for loops to do that:  
``` lua
--map size constants
MAXX=29
MAXY=16
MINX=0
MINY=0

--fill the screen with floor tiles
function floor()
 for x=MINX,MAXX do
  for y=MINY,MAXY do
   mset(x,y,TILE)
  end 
 end
end
```
This is simple...iterate over every map cell and make it a floor.  
  
Next we'll add the perimeter wall.
``` lua
--create a perimeter wall
function perimeter()
 for x=MINX,MAXX do
  for y=MINY,MAXY do
   
   --if x is 0 or 29 then it's a side wall
   --and we want to put walls there
   if x==MINX or x==MAXX then
    mset(x,y,WALL)

   --if y is 0 or 16 then it's a top or bottom wall
   --and we want to put walls there too
   elseif y==MINY or y==MAXY then
    mset(x,y,WALL)
   end
  end
 end
end
```
Here's the result of these two functions:  
![blank_room](https://user-images.githubusercontent.com/32113404/32466867-0cfaf25a-c30e-11e7-9ebb-8fbebf881f07.gif)  
  
Now we'll code the rules the generator uses to decide wether or not to build a wall.  
It works by checking certain tiles around the given cell.  
That pattern is:  
![rules_01](https://user-images.githubusercontent.com/32113404/32440735-0f17490c-c2ba-11e7-9d56-907e5d58789c.gif)  
Here the red "X" shows the areas that must be clear if it will build a wall.  
In the first rule it's:  
Three above and Three below  
In the second rule it's:  
Three to the left and three to the right.  
  
if either of these rules are true then a wall is built.  
The tiles without an "X" are ignored completely.  
Here's the code to do this:  
``` lua
--check tile for buildability
function tile_is_good(n)
 --extract the (x,y) coors from the given cell.
 local x=n[1]
 local y=n[2]

 if --top three are clear and
    mget(x  ,y-1)<WALL and --top
    mget(x+1,y-1)<WALL and --top right
    mget(x-1,y-1)<WALL and --top left
    --bottom three are clear or
    mget(x  ,y+1)<WALL and --bottom
    mget(x+1,y+1)<WALL and --bottom right
    mget(x-1,y+1)<WALL or  --bottom left

    --left three are clear and
    mget(x-1,y  )<WALL and --left
    mget(x-1,y-1)<WALL and --left top  
    mget(x-1,y+1)<WALL and --left bottom
    --right three are clear then
    mget(x+1,y  )<WALL and --right
    mget(x+1,y-1)<WALL and --right top
    mget(x+1,y+1)<WALL then--right bottom
  return true
 else
  return false
 end
end

```

Now you could have the generator randomly pick any tile to build on...  
but it would be repeatedly checking the same tiles.  
This is inefficient and will end up making the generator take longer than necessary.  
The way to get around this is to build a list of all available tiles:  
``` lua
--first declare the empty tile list
tiles={}

--now more nested for loops to
--build a table of available tiles
function log_all_tiles()
 for x=MINX,MAXX do
  for y=MINY,MAXY do
   --if the current cell is a floor tile then
   if mget(x,y)==TILE then
    --log it into the tiles list
    table.insert(tiles,#tiles+1,{x,y})
   end
  end
 end
end
```
And now we can randomly pick tiles from the list...then remove them as we use them.  
In this way we will never check the same tile twice!  
  




``` lua
-- title:  braid
-- author: Bear Thorne
-- desc:   Braid Maze Algorithm
-- script: lua

TILE=1
WALL=17
DUDE=33

MAXX=29
MAXY=16
MINX=0
MINY=0

tiles={}
--fill the screen with floor tiles
function floor()
 for x=MINX,MAXX do
  for y=MINY,MAXY do
   mset(x,y,TILE)
  end 
 end
end

--create a perimeter wall
function perimeter()
 for x=MINX,MAXX do
  for y=MINY,MAXY do
   if x==MINX or x==MAXX then
    mset(x,y,WALL)
   elseif y==MINY or y==MAXY then
    mset(x,y,WALL)
   end
  end
 end
end

--build a table of available tiles
function log_all_tiles()
 for x=MINX,MAXX do
  for y=MINY,MAXY do
   if mget(x,y)==TILE then
    table.insert(tiles,#tiles+1,{x,y})
   end
  end
 end
end

--check tile for buildability
function tile_is_good(n)
 local x=n[1]
 local y=n[2]

 if --top three are clear and
    mget(x  ,y-1)<WALL and --top
    mget(x+1,y-1)<WALL and --top right
    mget(x-1,y-1)<WALL and --top left
    --bottom three are clear
    mget(x  ,y+1)<WALL and --bottom
    mget(x+1,y+1)<WALL or  --bottom right
    mget(x-1,y+1)<WALL or  --bottom left

    --left three are clear and
    mget(x-1,y  )<WALL and --left
    mget(x-1,y-1)<WALL and --left top  
    mget(x-1,y+1)<WALL and --left bottom
    --right three are clear
    mget(x+1,y  )<WALL and --right
    mget(x+1,y-1)<WALL then--right top
    mget(x+1,y+1)<WALL then--right bottom
  return true
 else
  return false
 end
end

--lay a wall at a random point
function lay_wall()
 local index=math.random(1,#tiles)
 local cell=tiles[index]
 local x=cell[1]
 local y=cell[2]
 if tile_is_good(cell) then
  mset(x,y,WALL)
 end
 table.remove(tiles,index)
end

--draw screen
function draw()
 cls()
 map(MINX,MINY,MAXX+1,MAXY+1)
end

function init()
 floor()
 perimeter()
 log_all_tiles()
end

init()
function TIC()

 if #tiles>0 then
  lay_wall()
 end
 draw()
 if btnp(4) then
  init()
 end
end
```