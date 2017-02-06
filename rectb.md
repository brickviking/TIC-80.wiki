##rectb
rectb  x y w h color 

##Parameters:
* **x** : x [coordinate](coordinate) of the top left corner of the rectangle   
* **y** : y [coordinate](coordinate) of the top left corner of the rectangle   
* **w** : the width in pixel of the rectangle   
* **h** : the height in pixel of the rectangle  
* **color** : the index of the color in the [palette](palette) that will be used to fill the rectangle area.    

##Description:
This function draw a rectangle border of one pixel size at the position request.  
If you need to fill the rectangle with a color see [rect](rect) instead.  

##Example
```lua
-- 'rectb' demo
x=104
y=60

function TIC()
 cls()
 for s=280,0,-4 do
  s2=s/2
  sd=500/s
  x=sd*math.sin(time()/1000)
  y=sd*math.cos(time()/1000)
  rectb(120+x-s2,68+y-(s2/2),s,s2,8)
 end 
end
```