# Code time comparison 
This section shows a time comparison of :
* Our java implementation of a directed weighted graph 
* This implementation of the directed weighted graph using python
* Python NetworkX library ( NetworkX does not have connected component thus he does not show in this comparison ) 

In this comparison we compared three algorithms : 
1. Shortest path:  between two given nodes (Dijkstra's algorithm) 
2. Connected component: of a given node ( using DFS)
3. Connected components: return all connected components in the graph

All the results are in seconds.

All the results contain load from JSON function meaning that the function runtime is lower than the results.

for more information go to the comparison folder where you can find the graphs JSON files, all the database of the results, and a notebook for creating the plots : 

### Comparison plots:
* Shortest path :  

![shortest_path](https://github.com/porat-ah/assignment_3_oop/blob/main/comparison/shortest_path.png)
* Component :  

![component](https://github.com/porat-ah/assignment_3_oop/blob/main/comparison/component.png)
* Components :  

![components](https://github.com/porat-ah/assignment_3_oop/blob/main/comparison/components.png)


# Specs:
* Intel i5 cpu ( 4 cores 8 logical processors 1.19Hz base speed )
* 8 GB ram 
* Nvidia GeForce MX230 gpu (5.9 GB)
* Intel GPU ( 4 GB)
