## exit
exit 

## Description:
Interrupts program execution and returns to the console when the TIC function ends.

## Example:

![Example](https://imgur.com/67HwOmp.gif)

```lua
-- title:  exit API Command Demo (Lua)
-- author: StinkerB06

function TIC()
	cls(0)
	print("Press Z to exit to console.",1,1)
	if btn(4) then exit() end
end
```