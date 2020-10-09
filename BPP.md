### BPP **_(Bits Per Pixel)_**
***
![bpp us](https://user-images.githubusercontent.com/71924055/95566559-562ded80-0a3f-11eb-9b48-90cdf260da95.gif)

**TIC-80** has been available **BPP** tool on the Sprite Editor.

Have a BPP Bits:
* 1 Bit - **_(1 Palette Per Bit)_**
* 2 Bit - **_(4 Palette Per Bit)_**
* 4 Bit - **_(16 Palette Per Bit)_**

Can you draw a different BPP bit.

### NOTE
***
* When selected different BPP bit cause like **stretched out sprites** using low BPP.
* When selected different BPP bit editing the sprites cause like **Bit Corruption sprites** and **Invalid Bit Color**.
* When selected different BPP bit copy and paste form original sprites cause like **stretched in/out sprites**.
### Address List
***
Here, There's is found BPP address list.
* Required using `poke()` and `poke4()`

**List:**
```
0000 SYS GFX
0001 FONT

0010 4bpp BG Page 0
0011 4bpp FG Page 0

0100 2bpp BG Page 0
0101 2bpp BG Page 1
0110 2bpp FG Page 0
0111 2bpp FG Page 1

1000 1bpp BG Page 0
1001 1bpp BG Page 1
1010 1bpp BG Page 2 
1011 1bpp BG Page 3
1100 1bpp FG Page 0
1101 1bpp FG Page 1
1110 1bpp FG Page 2
1111 1bpp FG Page 3
```
### BPP View
***

