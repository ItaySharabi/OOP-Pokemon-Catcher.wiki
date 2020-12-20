# *********_DWGraph_Algo class methods:_*********

### >`public directed_weighted_graph copy()` 
* This method is using a deep copy constructor that was made in the DWGraph_DS class and return a deep copy of the graph.

### >`public boolean isConnected()`
* This method returns true iff there's a valid path from any node to every other.
We do this by traversing the graph Breadt-First twice: 
First time: Regular BFS traverse on the graph from vertex V
Second time: Transpose all graph's edges and execute the same bfs from same vertex V.

### >`public int shortestPathDist(int src, int dest)` 
* Execute the *shortestPath(src, dest)* method to receive that relevant path from src to dest.
Extract and return the required value which is the current weight of the 'dest' node.
This is done by simply accessing the last element of the given list and calling element.getWeight().
* 
### >`public List<node_info> shortestPath(int src, int dest)` 
* Traverse the current class graph Breadth-First inorder to find the shortest path from node 'src' to node 'dest'.
This is done using a `Priority-Queue` data structure that prioritizes nodes by the lowest current path by weight.
This method was implemented with inspiration from Dijkstra's algorithm.
<center> 
<h3> Illustration of Dijkstra </h3>

![alt text](https://upload.wikimedia.org/wikipedia/commons/5/57/Dijkstra_Animation.gif)

</center>

### >`public boolean save(String file)/load(String file)`
* Save and load the graph into / from a file located in the path that 'file' represents
This is done by Serializing and Deserializing graphs into json formats.