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
  
As you can see it "flood fills" the level, then returns a path.  
The blue tile is the starting point  
the orange tile is the goal  
the red tiles are the "closed" tiles (those that have already been checked)  
the green tiles are the "open" tiles (those that we're currently checking)  
The green tiles show the "frontier" of the algorithm. (the edge of the searched area)  
  
Here's the algorithm:  
1. label the starting point as the "current" tile  
2. label the current tile as "closed"  
3. label the unset tiles around "current" as "open"  
   (this means we ignore "open" tiles, "closed" tiles, and walls)
4. set their "parent" to current  
5. while the open list isn't empty and the goal hasn't been found do:  
   a. cycle through the "open" tiles in the order they were logged  
   b. log the current "open" tile as "current" (starting point is no longer the current tile)  
   c. label the current tile as "closed"  
   d. label the tiles around "current" as open  
   e. set their "parent" to current  
   f. check if the current tile is the goal  
6. while the path_end isn't at the starting point do:  
   a.path_end is goals "parent" tile  
   b.path_end is path_end's own parent  
   c.check if path_end is at the starting point  
  
Don't worry if you don't follow this exactly...we're working towards it.  
Here's some visual aids:  
**START AT THE STARTING POINT**  
![bfs1](https://user-images.githubusercontent.com/32113404/32107962-c4d5425c-baf5-11e7-846b-fb5513581881.gif)  
  
**LABEL THE SURROUNDING TILES TO OPEN**  
![bfs2](https://user-images.githubusercontent.com/32113404/32107984-d915c016-baf5-11e7-89b9-7bedab7b19b6.gif)  
  
**THE TILES ARE NOW CLOSED AND ARROWS DRAWN TO SHOW PARENT ASSIGNMENT**  
![bfs_parents](https://user-images.githubusercontent.com/32113404/32108011-eb76e0e6-baf5-11e7-8477-093def8b5e61.gif)  
  
**SEVERAL CYCLES RAN NOW**  
![bfs_parent_assignment](https://user-images.githubusercontent.com/32113404/32108050-0cc1dc10-baf6-11e7-8587-2becf99d2af4.gif)  
Notice how the parent assignment works to build a path:    
pick anywhere in the red area...  
follow the arrows...  
you will always arrive at the start!  
  
Here's the algorithm running in slow motion:  
![bfs_slow](https://user-images.githubusercontent.com/32113404/32107887-8951afb8-baf5-11e7-8d26-cfceb143ee0d.gif)  
  
## BFS in Lua  
Now let's look at how we do this in TIC-80!