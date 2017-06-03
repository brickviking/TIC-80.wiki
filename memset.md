## memset
 memset    addr val len

## Parameters:
* **addr** : any address of the 64k [RAM](RAM) byte you want to write
* **val** : value you want write
* **len** : the length of the memory block you want to set

## Description:
This function allow to write a continuous block of the same value to the [RAM](RAM) memory of TIC.
Address are in hexadecimal format, values are decimal.

## Example memset
``` lua
-- demo memset
function TIC()

-- alternative way to clear the screen
memset(0x0000, 0, 16320)

end
```