# !!PAGE UNDER CONSTRUCTION!!

While the gamepad is the go to thing for games...some games like match-3 or card games, can become a hassle with a controller. Enter Touch/Mouse logic!!!  
  
Getting mouse events is TIC-80 is ridiculously easy!
It's all handled with the the mouse() function.  
If you read the TIC-80 api then you'll see mouse() returns three values:   
``` lua
{mouse_x_coordinate, mouse_y_coordinate, mouse_pressed_state}
```
in that order.  
  
The mouse_pressed_state return true if the mouse button is pressed, and false if the mouse button isn't pressed.  
The way to catch all these values is to do a multiple variable declaration:  
``` lua
var1, var2, var3= val1, val2, val3
```
This is the same as typing:  
``` lua
var1=val1
var2=val2
var3=val3
```
In this way we'll catch all three values:  
``` lua
mx,my,md=mouse()
```
this assigns the mouse_x_coordinate to mx, the mouse_y_coordinate to my and the mouse_pressed_state to md.  
A common thing to do with this is to assign mx and my to variables when the mouse is clicked, or the screen is touched:  
``` lua
mx,my,md=mouse()

if md then
 x=mx
 y=my
end
```
From here you would do what you needed to with the (x,y) returned from the mouse click.
Although you could use the current mx and my directly:
``` lua
if md then
 pix(mx,my,15)
end
```
This code is a rudimentary paint program. It will place a white pixel anywhere you touch.  
![rudi_paint](https://user-images.githubusercontent.com/32113404/32138875-7ce974ac-bc00-11e7-814f-955f40d33c27.gif)  
