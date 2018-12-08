## circb
circb x y radius color

## Parameters:
* **x** : the x [coordinate](coordinate) of the circumference center  
* **y** : the y [coordinate](coordinate) of the circumference center  
* **r** : the radius in pixel of the circumference
* **color**: the index of the desired color in the current [palette](palette)  

## Description:
It draws a circumference with center **x** and **y** of the **radius** requested.  
It uses the _bresenham_ algorithm.

## Example

![Example](https://imgur.com/LxXbA1H.gif)

``` lua
-- title:  circb demo
-- author: Filippo
-- desc:   circb wiki demo
-- script: lua
-- pal: arne16

a=0
space=10
function TIC()
 cls()
 for i=0,200,space do
  circb(120+80*math.sin(a),
        68+40*math.cos(a),
        i+time()/40%space,
        8)
  circb(120+80*math.sin(a/2),
        68+40*math.cos(a/2),
        i+time()/40%space,
        8) end
 a=a+math.pi/240
end

```
