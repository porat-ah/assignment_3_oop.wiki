# code time comparison 
this section shows time comparison of :
* our java implementation of directed weighted graph 
* this implementation of directed weighted graph using python
* python networkx library ( networkx does not have connected component thus he does not show in this comparison ) 

in this comparison we compared three algorithms : 
1. shortest path :  between two given nodes ( dijkstra algorithm) 
2. connected component : of a given node ( using DFS)
3. connected components : return all connected components in the graph

all the results are in seconds .

all the results contain load from json function meaning that the function runtime is lower then the results.

for more information go to the comparison folder where you can find the graphs json files , all the data base of the results and a notebook for creating the plots : 

### comparison plots:
* shortest path :  

![shortest_path](https://github.com/porat-ah/assignment_3_oop/blob/main/comparison/shortest_path.png)
* component :  

![component](https://github.com/porat-ah/assignment_3_oop/blob/main/comparison/component.png)
* components :  

![components](https://github.com/porat-ah/assignment_3_oop/blob/main/comparison/components.png)


# specs:
* i5 cpu ( 4 cores 8 logical processors 1.19Hz base speed )
* 8 GB ram 
* nvidia GeForce MX230 gpu (5.9 GB)
* Intel gpu ( 4 GB)
