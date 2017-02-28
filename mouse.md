##mouse
mouse -> x y pressed

##Description:
This function return mouse coordinate and pressed state.  
For use this function you need to set [cartridge metadata](Home#cartridge-metadata) **input** to *mouse*.  
Be careful, activate mouse support will turn off gamepad.

##Example
```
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