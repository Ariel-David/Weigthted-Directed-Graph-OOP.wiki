This class represents a directional weighted graph. 
The interface of this class has a road-system or communication network in mind - and should support a large number of nodes (over 100,000).

# HashMap:
a data structure that will allow to perform acts on the graph at O(1), so a hasp map was the ideal option, because each node has a unique key. The hasp map contains all the nodes in the graph as values, And their keys are the hasp map keys.

## Methods:
`public node_data getNode(int key)` - return the node_data by the node_id
	
`public edge_data getEdge()` - return the data of the edge (src,dest), null if none.
	
`public void addNode(node_data n)` - add a new node to the graph with the given node_data.

`public void connect(int src, int dest, double w)`- Connect an edge with weight w between node src to node dest.
	
`public Collection<node_data> getV()` - This method return a pointer (shallow copy) for the collection 
representing all the nodes in the graph. 
	
`public Collection<edge_data> getE(int node_id)` - This method return a pointer (shallow copy) for the collection
 representing all the edges getting out of the given node (all the edges starting (source) at the given node).

`public node_data removeNode(int key)` - Delete the node (with the given ID) from the graph -and removes all edges which starts or ends at this node.

`public edge_data removeEdge(int src, int dest)`- Delete the edge from the graph,
	
`public int nodeSize()` - return the number of vertices (nodes) in the graph.
	
`public int edgeSize()` - return the number of edges (assume directional graph).

`public int getMC()` - return the Mode Count - for testing changes in the graph.

