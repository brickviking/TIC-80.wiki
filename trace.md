## trace
trace msg [color]

## Parameters:
* **msg** : the message to print in the [console](console). Can be a 'string' or variable.
* **color** : color for the _msg_ text

## Description:
This is a service function useful to debug your [LUA](lua) code. It will print back in the console the parameter passed. 

_tips:_   
1. [LUA](lua) concatenator for string is **..** (two points)   
2. Use the command [cls](cls) from console to clean the output from trace   

## Example

![Example](https://imgur.com/XtAHlsK.png)

``` lua
-- trace demo
cls()
function TIC()
 trace('hello console:'..time())	
end
```