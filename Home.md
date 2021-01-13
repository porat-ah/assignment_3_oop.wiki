# GraphAlgo
this class implements complicated graph algorithms

### get_graph 
return the graph 

### load_from_json 
create a graph from a json file

### save_to_json 
create a json file that represents the graph

### shortest_path
return the length of the shortest path and a list of all nodes that are in that path 

this function is implemented by dijksra algorithm 

### connected_component 
return a list of all nodes that are part of the strongly connected component as the chosen node

### connected_components 
return a list of all  strongly connected component  lists 

### plot_graph
plots the graph 

# DiGraph:
this class represents a directed weighted graph 

### v_size  
return the number of nodes in the graph

### e_size 
return the number of edges in the graph

### get_all_v 
return a dict of all nodes 

### all_in_edges_of_node 
return a dict of all edges that the given node is their target

### all_out_edges_of_node 
return a dict of all edges that the given node is their source 

### get_mc 
return mode counter

### add_edge 
connect two nodes with the given weight

### add_node 
create a new node 

### remove_node 
remove the chosen node from the graph

### remove_edge 
disconnect the edge connecting the two chosen nodes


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
