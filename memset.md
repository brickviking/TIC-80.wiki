## memset
 memset    addr val len

## Parameters:
* **addr** : the address of the first byte of 64k [RAM](RAM) you want to write to
* **val** : the value you want to write
* **len** : the length of the memory block you want to set

## Description:
This function allows you to set a continuous block of any part of TIC's [RAM](RAM) to the same value.
The address is specified in hexadecimal format, the value in decimal.

## Example memset
``` lua
-- demo memset
function TIC()

-- alternative way to clear the screen
memset(0x0000, 0, 16320)

end
```