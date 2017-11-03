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
Well 