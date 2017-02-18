##circ
circ x y radius color

##Parameters:
* **x** : the x [coordinate](coordinate) of the circle center  
* **y** : the y [coordinate](coordinate) of the circle center  
* **r** : the radius in pixel of the circle
* **color**: the index of the desired color in the current [palette](palette)  

##Description:
It draw a filled circle with center **x** and **y** of the **radius** requested. It use _bresenham_ algorithm.

##Example
```lua
-- title:  circ demo
-- author: Filippo
-- desc:   circ wiki demo
-- script: lua
-- pal: 0000001b2632493c2bf7e26bbe263344891a31a2f2ffffff005784a46422ffffffeb8931a3ce27b2dcefbfce72ffffff

balls={}
d=1
for i=0,150 do
 ball={x =math.random(10,220),
       y =math.random(10,126),
       dx=math.random(1,2)*d,
       dy=math.random(1,2)*d,
       r =math.random(1,10),
       c =math.random(1,6)}
 balls[i]=ball
 d=d*-1
end

function TIC() 
 cls() 
 for k,b in pairs(balls) do
  b.x=b.x+b.dx
  if b.x >= 240-b.r or b.x < b.r then
   b.dx=-b.dx
   b.x=b.x+b.dx
  end
  b.y=b.y+b.dy
  if b.y >= 136-b.r or b.y < b.r then 
   b.dy=-b.dy
   b.y=b.y+b.dy
  end 
  circ(b.x,b.y,b.r,b.c)
  circ(b.x+b.r/4,b.y-b.r/4,b.r/4,b.c+7)
 end
end
```
