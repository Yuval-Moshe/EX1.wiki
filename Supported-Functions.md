# Supported Functions 
This project consists of 2 public classes, WGraph_DS (representation of the weighted graph itself) and WGraph_Algo (representations of the algorithmic queries on the graph), the classes supports the following functions: 

## WGraph_DS
getV() - returns all the vertices, in O(1) time complexity.<br/>
getV(node_id) - return all the vertices connected to the a node provided by the node_id. <br/>
hasEdge() - checks if 2 nodes are connected in the graph, in O(1) time complexity.<br/>
getEdge() - return the weight of the edge between 2 nodes (if exists).<br/>
addNode() - adds a new node to the graph, in O(1) time complexity.<br/>
conncet() - connects two vertices in the graph by an edge with a provided weight, in O(1) time complexity.<br/>
removeNode() - removes a node from the graph, in O(n) time complexity, when n is the number of vertices in the graph.<br/>
removeEdge() - removes an edge between 2 nodes in the graph in O(1) time complexity.<br/>

## WGraph_Algo
isConnected() - check if the graph is connected, meaning the is a path between every 2 nodes in the graph.<br/>
shortestPath() - returns the shortest path by weight (if exists) between 2 nodes in the graph by preforming the Dijkstra algorithm (view attaches video in links for source) <br/>
shortestPathDist() - returns the distance of the shortest path by weight (if exists) between 2 nodes in the graph by using the shortestPath() function to find the weight of the returned path.<br/>
save() - allows saving the current WGA's graph in a file that can be later loaded back. <br/>
load() - allows loading a graph from a file, and initialize them if loaded successfully to the WGA. <br/>