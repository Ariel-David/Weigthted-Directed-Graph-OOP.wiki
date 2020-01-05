This class represents the set of operations applicable on a 
node (vertex) in a (directional) weighted graph.
HashMap:
The data structure that allow to perform acts on the graph at O(1), so a hasp map was the ideal option, because each node has a unique key.

The hash map contains all the edges that goes out from a specific node as values and the keys are the destination node's key.

# Methods:
`public int getKey()` - Return the key (id) associated with this node.
	
`public Point3D getLocation()` - Return the location (of applicable) of this node, if none return null.
	
`public void setLocation(Point3D p)`- Allows changing this node's location.

`public double getWeight()`-Return the weight associated with this node.

`public void setWeight(double w)`- Allows changing this node's weight.

`public String getInfo()` - return the remark (meta data) associated with this node.

`public void setInfo(String s)` - Allows changing the remark (meta data) associated with this node.

`public int getTag()` -  Temporal data (aka color: e,g, white, gray, black) ,which can be used be algorithms

`public void setTag(int t)` - Allow setting the "tag" value for temporal marking an node - common