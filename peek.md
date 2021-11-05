# peek*

_This API was extended in version 1.0._


- `peek addr [bits=8] -> value`
- `peek4 addr4 -> val4`
- `peek2 addr2 -> val2` *added in 1.0*
- `peek1 bitaddr -> bitval` *added in 1.0*

Or using `bits` argument:

- `peek addr -> byte` (default)
- `peek addr4 bits=4 -> val4`
- `peek addr2 bits=2 -> val2`
- `peek bitaddr bits=1 -> bitval`


## Parameters
* **addr** : the address of [RAM](RAM) you desire to read (segmented based on `bits`)
* **bits** : the number of bits to read (1, 2, 4, or 8) from address (default: 8)

## Returns

The range of value returned depends on the `bits` parameter:

- **byte** : a full byte (0..255) - `bits=8`
- **val4** : a nibble (4 bits) (0..15) - `bits=4`
- **val2** : two bits (0..3) - `bits=2`
- **bitval** : a single bit (0..1) - `bits=1`

## Description
This function allows you to read directly from RAM. It can be used to access resources created with the integrated tools, such as the sprite, map and sound editors, as well as cartridge data.

The requested number of bits is read from the address requested.  The address is typically specified in hexadecimal format.

See also:

- [poke](poke) - Write to a memory address


#### Addressing

Addressing is based on the `bits` parameter.

- 8 - addresses RAM byte by byte (0 to 0x18000)
  - e.g. `TILES` begins at address `0x4000`
- 4 - addresses by nibble (just as with [peek4](peek4))
  - e.g. `TILES` begins at address `0x8000`
- 2 - addresses by pairs of bits
  - e.g. `TILES` begins at address `0x10000`
- 1 - addresses memory one bit at address a time
  - e.g. `TILES` begins at address `0x20000`

#### Nibbles - peek vs peek4 / `bits=4`

Since the addressing varies with `bits`, these two calls retrieve the same exact data:

```lua
peek(0x2000,4)
-- returns the same 4-bit value as
peek4(0x2000)
```

#### Bit Pairs /  `bits=2`

Given the following contents of RAM:

```
ADDR  VALUE
...   ...
2     0b00000000
3     0b01100000
4     0b00000000
```

If you wanted to peek just the 2 set bits of address 3:

```lua
-- byte address 3
-- address by bit pairs (* 4)
-- starting with the 6th bit (+ 5)
peek(3 * 4 + 5, 2)
```


## Examples

- `peek4` - see the [spritesheet editing example](code-examples-and-snippets#setget-spritesheet-pixel) on the examples page

### Full Example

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