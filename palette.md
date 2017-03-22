#Palette

**TIC** standard palette is DB16:

![DB16](https://raw.githubusercontent.com/geoffb/dawnbringer-palettes/master/DB16/db16.png)

|Color Name |Index|Hex   |
|:---------:|:---:|:----:|
|Black      |0    |140C1C|
|Dark Red   |1    |442434|
|Dark Blue  |2    |30346D|
|Dark Gray  |3    |4E4A4F|
|Brown      |4    |854C30|
|Dark Green |5    |346524|
|Red        |6    |D04648|
|Light Gray |7    |757161|
|Light Blue |8    |597DCE|
|Orange     |9    |D27D2C|
|Blue/Gray  |10   |8595A1|
|Light Green|11   |6DAA2C|
|Peach      |12   |D2AA99|
|Cyan       |13   |6DC2CA|
|Yellow     |14   |DAD45E|
|White      |15   |DEEED6|


You can customize the palette using [poke](poke) command or using [config.lua](config.lua).

As of 0.18.0, you can also set a game's palette with Cartridge [Metadata](Metadata):

``` lua
--pal: DB16
```

You can even define a completely custom palette by setting the metadata as a concatenated hex color string:

``` lua
--pal: 00000057420040318d5050508b542955a0498839327878788b3f967869c49f9f9f94e089b8696267b6bdbfce72ffffff
```

An exposition of the palettes already included with TIC:

![TIC palettes](https://raw.githubusercontent.com/wiki/nesbox/tic.computer/images/palette.png)