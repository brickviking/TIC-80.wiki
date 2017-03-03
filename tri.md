##tri
tri x1 y1 x2 y2 x3 y3 color

##Parameters:
* **x1** : the x [coordinate](coordinate) of the first triangle corner  
* **y1** : the y [coordinate](coordinate) of the first triangle corner  
* **x2** : the x [coordinate](coordinate) of the second triangle corner
* **y2** : the y [coordinate](coordinate) of the second triangle corner  
* **x3** : the x [coordinate](coordinate) of the third triangle corner
* **y3** : the y [coordinate](coordinate) of the third triangle corner  
* **color**: the index of the desired color in the current [palette](palette)  

##Description:
It draw a triangle filled with **color**

##Example:
```lua
-- pal: ARNE16
function TIC()
 cls()
 x=20*math.sin(time()/500)
 y=10*math.cos(time()/500)

 tri(20,116,120+x,68+y,220,116,15)
 tri(220,20,120+x,68+y,220,116,2)
 tri(20,20,120+x,68+y,20,116,8)
 tri(20,20,120+x,68+y,220,20,1)
end
```
