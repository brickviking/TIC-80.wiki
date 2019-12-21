## exit
exit 

## Description:
Interrupts program execution and returns to the console when the TIC function ends.

## Example:

![Example](https://imgur.com/67HwOmp.gif)

```
-- title:  exit API Command Demo (Lua)
-- author: StinkerB06

t=0

function TIC()

	if btn(4) then exit() end

	cls(0)
	print("Press Z to exit to console.",1,1)
	t=t+1
end
```