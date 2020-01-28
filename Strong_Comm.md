### 1.Open comment network in Pajek
* Delete loops
* Network - Create partition - Components - Strong. Choose 1 
* Operations - Network+Partition - Shrink network
* Delete loops again
* Network - Create partition - Degree - Input/ Output 
* Operations - Network+Partition - Extract - (The upper) ... selected clusters. Choose 0
> This meams that we choose from the new network to calculate the graph with indegree = 0, so giving comments/reaction is equal to 0.
* Macro - Choose "LAYERS.MCR" - Double click - 'Reordering' name
* Options - Transform - Rotate 2D - 90 write