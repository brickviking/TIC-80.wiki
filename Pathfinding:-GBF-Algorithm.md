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
Here we have two points, **Orange** and **Blue**. Their coordinates are:  
``` lua
orange={23,3 }
  blue={ 7,11}
```
Their X distances are shown in red and green respectively.  
When we do:  
``` lua
orange.x-blue.x
```
We end up with the horizontal distance between them (shown in yellow):  
![md_x_2](https://user-images.githubusercontent.com/32113404/32372627-ab3dd4ee-c063-11e7-81c7-fb95fa955c43.gif)  
that is:  
``` lua
23-7=16
```
and if you count the yellow tiles, you will find that blue *would* have to take 16 steps to be directly below orange!  
  
And then we do the same with the Y coordinates:  
![md_y_1](https://user-images.githubusercontent.com/32113404/32372638-b831054a-c063-11e7-98bf-4f43769d33b5.gif)  
Here the Y coordinates are shown in red and green.  
  
And again we subtract one from the other:  
``` lua
orange.y-blue.y
```  
![md_y_2](https://user-images.githubusercontent.com/32113404/32372647-c1a70944-c063-11e7-900a-da6b8f495991.gif)  
to end up with the vertical distance between the two:  
``` lua
3-11=-8
```
but to make this work properly we have to ignore positive and negative numbers so we end up with the *absolute value*. this is done with the **math.abs()** function:  
``` lua
math.abs(3-11)=8
```
Now we add them together to end up with the Manhattan Distance:  
``` lua
math.abs(23-7)=16
math.abs(3-11)=8
8+16=24
```
![md_full_1](https://user-images.githubusercontent.com/32113404/32372660-cf73feec-c063-11e7-8427-9acb65a771b6.gif)  
And if you start at blue and count every tile you have to move on to get to orange...  
You'll find it does in fact take 24 steps to get there.  
And it doesn't matter if you do it in a direct path:  
![md_full_2](https://user-images.githubusercontent.com/32113404/32372664-d74ecd0e-c063-11e7-9672-5bf1f7629abd.gif)  
This is how Manhattan Distance works.  
