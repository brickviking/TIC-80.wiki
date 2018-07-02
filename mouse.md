## mouse
mouse -> x y left middle right

## Description:
This function returns mouse coordinates, along with the buttons' pressed states. (Finger down registers as left.)
For use this function you need to set [cartridge metadata](Home#cartridge-metadata) **input** to *mouse*.  
Be careful, activating mouse support will turn off the gamepad.

## Example

![Example 1](https://imgur.com/XIdyNN1.gif)

``` lua
-- title:  mouse demo
-- author: Raidez
-- script: lua
-- input:  mouse

t=0
x=104
y=24

function TIC()
	mx,my,md=mouse() --get x,y and pressed
	
	if md then
		x=mx
		y=my
	end

	cls(12)
	spr(1+(t%60)/30,x,y,-1,4)
	t=t+1
end
```

## Example 2

![Example 2](https://imgur.com/JTDD67u.gif)

``` lua
-- title:  demo mouse
-- author: Filippo
-- desc:   wiki demo mouse
-- script: lua
-- input:  mouse

r=0
function TIC()
 cls()
 
 --get mouse info
 x,y,p=mouse()
 
 --if pressed
 if p then r=r+2 end r=r-1
 r=math.max(0, math.min(32, r))

 --draw stuff
 line(x,0,x,136,11)
 line(0,y,240,y,11)
 circ(x,y,r,11)

 --show coordinates
 c=string.format('(%03i,%03i)',x,y)
 print(c,0,0,15,1) 
end

```