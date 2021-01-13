# GraphAlgo

This class is implementing complicated graph algorithms.

## Parameters:
 
1. **DiGraph g** - The graph on whom we will perform all the algorithms.

## Methods:

* **get_graph**- Method which returns a graph that this algorithmic class's functions will work on.

* **load_from_json**- Loads a graph from a JSON file, returns True if the loading was successful, False o.w .

* **save_to_json**- Saves the graph in JSON format to a file, returns True if the save was successful, False o.w.

* **shortest_path** - Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm, returns the distance of the path, and a list of the ids of the nodes that the path goes through. this function is implemented by Dijkstra's algorithm .

* **connected_components** - Finds all the Strongly Connected Component(SCC) in the graph, returns a list with all of the SCC lists.

	* **connected_component** - Finds the Strongly Connected Component(SCC) that node id1 is a part of, using DFS algorithm, then a transposition for the vertices, and then performing another DFS algorithm, returns a list of all nodes that are part of the strongly connected component as the chosen node .
		* **DFS**- Implementation of DFS algorithm on a weighted directed graph using several helper functions :

			* **hasNext** - Tells if the received node has an unvisited child during the runtime of the DFS algorithm.

			* **getNext** - Returns the unvisited child of the received node.

			* **fCc** - After performing the first DFS algorithm run, we need to make sure that in the next running of the DFS algorithm we will check only the components that were declared as "somehow connected" to the received node .

			* **setAllNodeComponentsToDefaultValue** - Sets all the status and info parameters of each node to its default value.

			* **listOfConnectedComponent** - Returns a list of all the connected component.

* **plot_graph** - Plots the graph, if the nodes have a position, the nodes will be placed there, otherwise, they will be placed in a random but elegant manner. 

	* **getPos**- Generates a pos in a shape of a square.

	* **distance** - Calculates the distance an arrow needs to be for connecting between two nodes.

	* **des** - Finds the correct distance.

# DiGraph:
This class represents a directed weighted graph.

## Parameters:
 
1. **Integer mc** - Number of changes we performed on the graph.
2. **Integer edgeSize** - Number of edges in this graph .
3. **Dictionary nodes** - Data structure the contains all of the nodes in the graph .
4. **Boolean transpose**- Binary value which tells if the graph is transposed.

## Methods:
 
* **getTranspose** - Returns transposition status .

* **setTranspose** - Set transposition status .

* **v_size** - Returns the number of nodes in the graph.

* **e_size** - Returns the number of edges in the graph.

* **get_all_v** - Returns a dict of all nodes.

* **all_in_edges_of_node** - Return a dict of all edges that the given node is their target .

* **all_out_edges_of_node** - Return a dict of all edges that the given node is their source .

* **get_mc** - Returns mode counter . 

* **add_edge** -Adds an edge to the graph, returns True if the edge was added successfully, False o.w. .

* **add_node** -Adds a node to the graph, returns True if the node was added successfully, False o.w. .

* **remove_node** - Removes the chosen node from the graph .

* **remove_edge** -Removes an edge from the graph, returns true if the edge was removed successfully, False o.w. .

* **get_node** -Returns a node which key is the received node_id.

# Node
this class represent a node 

### setPos 
set the position of the node

### getPos 
return the position of the node

### getId 
return the id of the node

### setSrc 
add a new edge that the object is their source

### setDest 
add a new edge that the object is their target

### getSrc 
return a dict of all edges that the object is their source

### getDest 
return a dict of all edges that the object is their target
 
### toJson
return a dict for creating json file
