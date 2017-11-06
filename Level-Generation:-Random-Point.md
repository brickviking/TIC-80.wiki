# PAGE UNDER CONSTRUCTION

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