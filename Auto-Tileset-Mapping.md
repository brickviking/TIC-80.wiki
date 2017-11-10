# PAGE UNDER CONSTRUCTION

So you've spent alot of time drawing you're tileset for your game...you have all the parts you need!  
Now comes the hard part...piecing your level together a tile at a time :(  
![bit_mapping_tile_by_tile](https://user-images.githubusercontent.com/32113404/32666017-c1aadd42-c5fb-11e7-8dcf-d9811c82dae5.gif)  
**AAAAAAAHHH I CAN'T TAKE THIS ANYMORE!!!**  
  
Well don't worry...I have good news for you. You can automate the whole process.  
That's right! with some binary math...and a little ♩♩Lua Lua (whoa whoa)♩♩   
We can have TIC-80 pick the correct tile for us!  
  
I've heard this process refered to as *bit mapping* or *bit masking* or *binary mapping*...  
I'm not sure which is correct...but whatever it's called, the process is still the same.  

## HOW IT WORKS  
The way this works is this:  
1. Iterate over every tile in the map  
2. for each tile:  
   a. check which adjacent cells are "walls"  
   b. for each neighbor...add a specific number  
   c. once all neighbors have been added...  
      find the tile with that matching number!  
  
Okay...maybe sounds more complex than it really is...Let's take it a step at a time.  
The first step is to convert every possible pattern of neighbors into binary.

## HOW BINARY WORKS  
If you already understand binary...then please skip ahead to avoid frustration :)  
  
Binary is a base 1 number system...  
As opposed to our usual number system...which is base 10.  
This means four digit numbers are represented as such:  
```thousands hundreds tens ones```  
and every time we reach a nine (the highest number in our system)  
we go back to 0 and add a 1 to the next column over.  observe:  
```
0000
0001
0002
0003
0004
0005
0006
0007
0008
0009
0010 --notice it's back to zero and add one to the next column
```
  
But binary only has 0 and 1...  
So it's numbers are exponents of 2 (because there's only two numbers available)  
so four digit binary numbers are represented like this:  
```eights, fours, twos, ones```  
and every time we reach 1 (the highest number in binary)  
we go back to 0 and add a 1 to the next column over. Observe:  
```
0000  --zero
0001  --one
0010  --two   (notice it's back to one and add a 1 to the next column)
0011  --three
0100  --four  (ticked over two columns here)
0101  --five
0110  --six   (ticked over one column)
0111  --seven 
1000  --eight (ticked over three columns)
1001  --nine
1010  --ten   (ticked over another column)
1011  --eleven
1100  --twelve(and two columns)
```
You get the idea...  