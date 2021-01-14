```
from GraphAlgo import *
from DiGraph import *

g = DiGraph() # create graph
ag = GraphAlgo() # create an object for complicated algorithm to add to the graph
ag.init(g) # add the graph to the algorithm object ( can do it in the constructor GraphAlgo(g))

g.add_node(0,(1,4,0)) # create a node on the graph (id,pos)
g.add_node(1,(2,3,0))
g.add_node(2,(4.6,5,0))
g.add_node(3,(3,7.8,0))

g.add_edge(0,1,0.5) #create an edge (src,dest weight)
g.add_edge(2,3,1.4)
g.add_edge(1,0,0.8)
g.add_edge(0,2,2.1)
g.add_edge(0,3,4.3)
g.add_edge(3,0,0.1)

g.remove_edge(1,0) # delete the edge from src to dest (src,dest)

g.add_edge(1,0,0.8) #recreating the edge

g.remove_node(0) #delete the node and all is egdes

g.add_node(0,(1,4,0)) # recreating the node and all is edges
g.add_edge(0,1,0.5)
g.add_edge(0,2,2.1)
g.add_edge(0,3,4.3)
g.add_edge(3,0,0.1)
g.add_edge(1,0,0.8)

print(ag.connected_components()) # print all the strongly connected components in the graph

print(ag.connected_component(0)) # print the strongly connected component of id (id)

print(ag.shortest_path(0,3)) # print the shortest path and the length from src to dest (src,dest)

ag.plot_graph() # plot the graph

ag.save_to_json('graph.json') # saves the graph in json format 

ag.load_from_json('graph.json') # load a graph from json format 

```

output:
```
[[1, 2, 3, 0]]
[1, 2, 3, 0]
(3.5, [0, 2, 3])
```

json format : 
```
{"Edges": [{"src": 1, "w": 0.8, "dest": 0}, {"src": 2, "w": 1.4, "dest": 3}, {"src": 3, "w": 0.1, "dest": 0}, {"src": 0, "w": 0.5, "dest": 1}, {"src": 0, "w": 2.1, "dest": 2}, {"src": 0, "w": 4.3, "dest": 3}], 
"Nodes": [{"pos": "2.0,3.0,0.0", "id": 1}, {"pos": "4.6,5.0,0.0", "id": 2}, {"pos": "3.0,7.8,0.0", "id": 3}, {"pos": "1.0,4.0,0.0", "id": 0}]}
```
graph:

![simplerun](https://github.com/porat-ah/assignment_3_oop/blob/main/src/simplecode.png)