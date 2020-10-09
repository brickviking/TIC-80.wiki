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
## 4 Bit:
![image](https://user-images.githubusercontent.com/71924055/95568916-76ab7700-0a42-11eb-8b66-f265d7e765f9.png)

![image](https://user-images.githubusercontent.com/71924055/95569236-ea4d8400-0a42-11eb-86db-e852b0cb7dab.png)

## 2 Bit:
![image](https://user-images.githubusercontent.com/71924055/95569027-9cd11700-0a42-11eb-9de6-d6467804d0de.png)

![image](https://user-images.githubusercontent.com/71924055/95569315-09e4ac80-0a43-11eb-8c82-3f8579939d26.png)

## 1 Bit:
![image](https://user-images.githubusercontent.com/71924055/95569119-c25e2080-0a42-11eb-8ee3-08fe3ae01e5a.png)

![image](https://user-images.githubusercontent.com/71924055/95569395-28e33e80-0a43-11eb-8284-210934cce7f7.png)


### Link
***
Here there's is link: [Bit Per Pixel](https://www.tutorialspoint.com/dip/concept_of_bits_per_pixel.htm)
### Upcoming Features
***
* 5 Bit Mode - _**(32 Palette Per Bit)**_

_**TIC-80 new features BPP will be soon.
On the future release, On next version...**_