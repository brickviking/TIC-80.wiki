## cls
cls[**color**]

## Parameters:
* **color** : the index (0 to 15) of the color in the current [palette](palette).

## Description:
This function clears the entire screen using the **color** argument. If no parameter is passed, index 0 of the palette is used.  

The function is usually called inside TIC(), but isn't mandatory.  If you're drawing to the entire screen, for example with sprites, the map or primitive shapes, there's no need to clear the screen with cls() beforehand. 

_Tip: You can create some interesting effects by not calling cls() or calling it repeatedly it to "flash" the screen when some special event occurs. You can also supply a color index above 15 to see some interesting fill patterns!

## Example:

![Example](https://imgur.com/IoKDAi0.gif)

``` lua
-- cls demo
c=0
function TIC()
	--Use Up/Down to change color
	if btnp(0) then c=c+1 end
	if btnp(1) then c=c-1 end

	--Clear with the color 
	cls(c)
	
	--Make a background for the text 
	rect(0,0,240,8,0)
	--Ouput a text with function call
	print('cls('..c..')  --Use Up/Down to change color')
end
```