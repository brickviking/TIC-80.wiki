# !!PAGE UNDER CONSTRUCTION!!

The next pathfinding algorithm we'll be looking at is called **GREEDY BEST FIRST** (GBF).  
It's essentially a smarter version of the [BFS Algorithm](https://github.com/nesbox/TIC-80/wiki/Pathfinding:-BFS-Algorithm) I covered in the previous tutorial. So if you haven't read that then you may get a little lost here.  
  
The thing that makes GBF smarter is it has a way of deciding what tiles to explore and which to ignore.  
And any tiles we can ignore will boost the speed of the pathfinder.  
  
But how does it make that decision?  
It uses something known as "Manhattan Distance" to guess which tiles will likely lead to the goal.  
Manhattan distance is the number of steps between two points on a graph.  
It's calculated like this:  
``` lua
start={x,y}
goal ={x,y}

distance={ (start.x-goal.x) + (start.y-goal.y) )
```
okay...that seems real smart and all but how does it work?!  
Well:  
![md_x_1](https://user-images.githubusercontent.com/32113404/32372612-9b4957e8-c063-11e7-8104-8f2859088cc0.gif)  
Here we have two points, Blue and Orange. Their coordinates are:  
``` lua
orange={23,3 }
  blue={ 7,11}
```
Their X distances are shown in red and green respectively.  
When we do:  
``` lua
orange.x-blue.x
```
We end up with the distance between them (shown in yellow):  
![md_x_2](https://user-images.githubusercontent.com/32113404/32372627-ab3dd4ee-c063-11e7-81c7-fb95fa955c43.gif)  
that is:  
``` lua
23-7=16
```
and if you count the yellow tiles, you will find that blue would have to take 16 steps to be directly below orange!
