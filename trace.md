## trace
trace msg [color]

## Parameters:
* **msg** : the message to print in the [console](console). Can be a 'string' or variable.
* **color** : color for the _msg_ text

## Description:
This is a service function, useful for debugging your [LUA](lua) code. It prints the message parameter to the console in the (optional) color specified. 

_tips:_   
1. The [LUA](lua) concatenator for strings is **..** (two points)   
2. Use console [cls](cls) command to clear the output from trace

## Example

![Example](https://i.imgur.com/Pk31XXa.png)

``` lua
-- trace demo
cls()
function TIC()
	trace('Hello console:'..time())
	trace('This text is blue',8)	
end
```