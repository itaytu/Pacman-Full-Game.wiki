# Calculations
  In this class, we've implemented the method to create the shortest path from a player to a fruit.
## The Algorithm is as follows:
   * First, we've created Graph Objects for every fruit, block edge, and the player. 
     These objects contain a unique ID, A point in GPS coordinates and in Pixels, and neighbors.
   * After we've created all the Graph Objects we've made an ArrayList containing a path - each path with a different fruit.
   * Each path gets checked by going over all the Objects in the list and checking each object for its neighbor.
     A neighbor is another Object in the List which has a Line Of Sight to the other object it gets checked with.
     The Line Of Sight is a Util class which helps by creating a line between 2 given points and then checks if the line collides with each block in the game. The block gets converted into a Rectangle and with a built-in function it 
     checks
     intersection with the line. In order to avoid duplicates, we've used the BFS algorithm.
   * After checking each adding the neighbors for each Object in the list, a Graph is created by using nodes and adding
     edges between the nodes and their neighbors. Only a node with neighbors gets added to the graph.
   * After a graph is created we've used the Dijkstra algorithm to find the shortest path from player to the given fruit.
   * After we've finished creating a graph and calculating the Dijkstra algorithm to each List with a different fruit, 
     we've searched for the minimal path from all the paths and made that path the final path.
   * The movement of the player goes according to the final path we've calculated.

## Class Diagram
![umlalgorryhtm_png](https://user-images.githubusercontent.com/42068756/51084657-35cfe280-1736-11e9-8b1e-69ba52a265ce.png)

 ## Project Diagram
![umldiagram_png](https://user-images.githubusercontent.com/42068756/51084285-bb03c900-172f-11e9-99a3-4ad85c5a93b9.png)
