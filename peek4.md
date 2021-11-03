# peek4

`peek4 addr4 -> val4`

## Parameters
* **addr4** : the nibble (4-bit) address of [RAM](RAM) you desire to read (0 to 0x30000)

## Returns
* **val4** : the 4-bit integer value (0-15) read from RAM.

## Description
This function enables you to read values from TIC's RAM. The address is often specified in hexadecimal format.

See [poke4](poke4) for detailed information (and examples) on how nibble addressing compares with byte addressing.


**See also:**

- [poke4](poke4)

## Examples

See also: [Spritesheet editing example](code-examples-and-snippets#setget-spritesheet-pixel) in the examples page