# peek

`peek addr [bits=8] -> val`

## Parameters
* **addr** : the address of [RAM](RAM) you desire to read (0 to 0x18000)
* **bits** : the number of bits to read (1, 2, 4, or 8) from address

## Output
* **val** : the value read from RAM (0-255, depending on `bits`)

## Description
This function allows you to read directly from RAM.

It can be used to access resources created with the integrated tools, such as the sprite, map and sound editors, as well as cartridge data. The address is typically specified in hexadecimal format.

Regarding **bits**, this essentially just retrieved a byte from the given address and then applies a bitmask to it.

- `bits=1` applies a `0b00000001` (0x01) mask (least significant bit)
- `bits=2` applies a `0b00000011` (0x03) mask (least significant 2 bits)
- `bits=4` applies a `0b00001111` (0x0F) mask (least significant 4 bits)
- `bits=8` default, the full byte is returned

To write to a memory address, see [poke](poke).

## Example

![Example](https://imgur.com/TPRc4a7.png)

``` lua
-- lua demo peek/poke

-- use poke to create a sprite from a hexadecimal data string
img="0a0000a00a0ff0a0aaaaaaaaaaafaaa6faffaaaaaaaf6aaaaaaaaaaa33333333"
-- foreach of the 32 bytes in the sprite
for i=0,31 do
 --extract the data from the string 2 chars at time
 s = string.sub(img,i*2+1,i*2+2)
 --convert the hex string to a decimal number
 val = tonumber(s,16)
 --put the value in the RAM area dedicated to sprites, sprite number 4
 poke(0x4000+128+i,val)
end

-- read back the sprite data and print it to console
msg=''
-- foreach of the 32 bytes in the sprite
for i=0,31 do
 --read the byte value in decimal format
 val=peek(0x4000+128+i)
 -- convert the value in hexadecimal format
 s=string.format("%02x",val)
 -- concatenate the string to a final message
 msg=msg..s
end
-- print it to the console
trace(msg)
-- add sprite to TIC cartridge
sync(0,0,true)

function TIC()
 cls()
 print('Done.. have a look at the sprite editor.',0,10)
 print('And to the console also.',0,20)
end

```
This is the same as above written in Javascript. Make sure your script [cartridge metadata](https://github.com/nesbox/TIC-80/wiki#cartridge-metadata) is set to `// script: js`
``` javascript
// javascript demo peek/poke

// use poke to create a sprite from a hexadecimal data string
var img="0a0000a00a0ff0a0aaaaaaaaaaafaaa6faffaaaaaaaf6aaaaaaaaaaa33333333"
// loop over one byte at a time
// remember that 2 hex digits is 1 byte
for(var i=0; i < 64; i=i+2) {
 //extract byte and convert into a hex string
 val=parseInt(img.substring(i,i+2), 16)
 //put the value into RAM at sprite number 4
 poke(0x4080+(i/2),val)
}

// read back the sprite data and print it to console
// this is a regular expression to find a single hex digit
var regHex=/^[0-9a-fA-F]{1}$/
var msg=''
// loop over sprite #4, one byte at a time
for (var i=0; i < 64; i=i+2) {
 //extract byte and convert it to a hexadecimal
 val=(peek(0x4080+(i/2))).toString(16)
 /*pad the string with the regular expression
   if needed, and concatenate it to the message */
 msg=msg+val.replace(regHex,'0'+val)
}

// print it to the console
trace(msg)
// add sprite to TIC cartridge
sync(0,0,true)

function TIC(){
 cls()
 print('Done.. have a look at the sprite editor.',0,10)
 print('And to the console also.',0,20)
}

```