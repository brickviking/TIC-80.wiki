## memcpy
 memcpy    toaddr fromaddr len

## Parameters:
* **toaddr** : the address you want to write to
* **fromaddr** : the address you want to copy from
* **len** : the length of the memory block you want to copy

## Description:
This function allows you to copy a continuous block of TIC's 64k [RAM](RAM) from one address to another.
Addresses are specified are in hexadecimal format, values are decimal.

## Example memcpy

![Example](https://imgur.com/azJq4Ak.png)

``` lua
-- demo memcpy
function TIC()
	cls()

	-- draw something to the screen
	for y=1,16 do
		line(0,y,240,y,y-1)
	end

	-- copy the drawing to an another place a couple of times
	for i=1,4 do
		memcpy((i*28)*120, 0x0000, 2400)
	end

end
```