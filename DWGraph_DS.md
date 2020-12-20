# DWGraph_DS classes methods:

We Have used three HashMaps that represent the graph. nodes: This HashMap represents the nodes on the graph by key and value(node_data). outEdges: This HashMap represents the outgoing edges from each node (by key) to all of it's neighbors. inEdges: This HashMap represents the incoming edges from each node (by key) to all of it's neighbors.

### `Public DWGraph_DS(directed_weighted_graph g)`

Was made for making a deep copied graph. Main reason for this constructor is for the copy() method of DWGraph_Algo class. Using deep copy constructor of node_data and edge_data classes.

### `public void connect(int src, int dest, double w)`

First need to ask if those nodes exist on this graph, no--> do nothing. Second, need to ask if the edge's weight is greater than or equal to 0 (due to the requirement of the interface), no--> do nothing. Next need to ask if those two nodes are same nodes, yes --> break this function , else continue connecting those node. Next we'll connect those nodes on both hashmaps(in/outEdges). Note: If this node is already connected their weight will be updated according to the last connection

### `public node_data removeNode(int key)`

First we need to ask if our graph contains this key node, no--> return null. Second, we delete all outGoing edges from the key node, and then all incoming edges into key node with an iterator. We delete the node from the nodes hashmap and return the deleted node.

### `public void removeEdge(int src, int dest)`

First we check if there is an edge between src and dest, and src != dest. If so --> remove from both incoming and outgoing edge maps. Otherwise --> return null.