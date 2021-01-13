Dijkstra's shortest path algorithm, is an algorithm for finding the shortest path between two given nodes in a directed weighted graph.

Pseudocode:

```

fun Dijkstra (src , dest) -> list
q = priorityqueue  
q.put((src,0))
parent = hashmap 
 // a map for storing the path from src to dest
parent.put(src,src)
weight = hashmap 
// a map for storing node's weight
weight.put(src,0)
visited = set 
// a set for keeping every node that was visited for stopping loops in the graph 
visited.add(src)

while( q is not empty) 
id = q.pop

if(id not in visited)
visited.add(id)
// mark the id as visited for avoiding loops

if(id == dest)
path = list
path.add(id)
while(id != src)
id = parent.get(id)
path.add(id)
path.reverse()
return path
// constructing the path from src to dest


edges = graph.get_edges(id)
for _id in edges
if (_id in visited )
continue

w = weight.get(id)
w += graph.get_weight(_id)
if(weight[_id] > w)
weight[_id] = w
q.push((_id,w))
parnet.put(_id,id)
// updating a new weight for lower length
``` 

for more information : 
https://www.youtube.com/watch?v=pSqmAO-m7Lk&feature=emb_logo