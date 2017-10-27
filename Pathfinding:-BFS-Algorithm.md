### THIS PAGE IS UNDER CONSTRUCTION

The Idea of pathfinding is simpler than it might seem.  
  
**Here's the problem:**  
you have a starting point (e.g. a player)  
you know what you want to get to (e.g. a key)  
you don't know where it is  
you want the shortest path between the two  
there may be obstacles that must be avoided  

the solution is to use an **ALGORITHM** (a set of steps) to find the path.  
the algorithm we'll be looking at is the **BREADTH FIRST SEARCH**  (BFS)
It looks like this:  
![bfs_search](https://user-images.githubusercontent.com/32113404/32105181-2e52b7c2-baed-11e7-848d-3c2bd2b689c5.gif)  
  
As you can see it "flood" fills the level, then returns a path.