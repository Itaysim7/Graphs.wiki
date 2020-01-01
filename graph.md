This class represent a directional weighted graph.
The graph has vertices and edges,each vertex has its own unique key,and each edge has source vertex and a destination vertex(the source and the dest verteices must be in the graph.
The class of graph represent the interface and Dgraph implements graph.

### variables:
HashMap<Integer,node_data> vertices 
represents the vertices.
HashMap<Integer, HashMap<Integer,edge_data> > edges; 
the outer Integer represents the source and the inner represent the destination.
int count:
represents the number of edges.
int mc:
represents the number of changes of the graph.

## functions:
### constructor.
### getNode(int key):
gets the key of the vertex and returns the node,if the key is not represent a vertex return null. 
this method run in O(1) time.
### getEdge(int src, int dest):
gets the source and destination of the edge and returns the edge,if one of the vertex not exist or the edge not exist the function return null. this method run in O(1) time.
### connect(int src, int dest, double w)
gets the source, destination and weight of the edge and create new edge.
if this edge already exists the function deletes it and create a new edge.
this method run in O(1) time.
### getV():
returns all the vertices.
this method run in O(1) time.
### getE(int node_id):
gets the node id and returns all its edges.
This method run in O(1) time.
### removeNode(int key):
Delete the node (with the given ID) from the graph, and removes all edges which starts or ends at this node.
This method run in O(n), |V|=n, as all the edges should be removed.
The function return the data of the removed node (null if none). 
### removeEdge(int src, int dest):
gets the source and destination of the edge, and delete and returns this edge.
### nodeSize():
return the number of vertices (nodes) in the graph.
This method run in O(1) time.
### edgeSize():
return the number of edges (assume directional graph).
This method run in O(1) time.
### getMC():
return the Mode Count - for testing changes in the graph.
This method run in O(1) time.