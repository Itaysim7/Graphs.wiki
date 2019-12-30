This class represent a directional weighted graph.
The graph has vertices and edges,each vertex has its own unique key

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
### an empty builders.
### getNode(int key):
gets the key and returns the node. 
### getEdge(int src, int dest):
gets the source and destination of the edge and returns the edge.
### connect(int src, int dest, double w)
gets the source, destination and weight of the edge and create new edge.
if this edge already exists the function deletes it and create a new edge.
### getV():
returns all the vertices.
### getE(int node_id):
gets the node id and returns all its edges.
### removeNode(int key):
gets the key of the node, and delete and returns this node.
### removeEdge(int src, int dest):
gets the source and destination of the edge, and delete and returns this edge.
### nodeSize():
returns how many nodes there are.
### edgeSize():
returns how many edges there are.
### getMC():
returns how many changes has been done.