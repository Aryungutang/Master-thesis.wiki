## Indirect blockmodeling
### 1. Open .net file win Pajek

### 2. Create cluster
* Cluster - Create complete cluster
>Dimention is the same number of actors

### 3. Dissimilarity calclulation
* Operations - Network + cluster - Dissimilarity* - Network based - d5 Corrected Euclidian
>For the structural equivalence, we choose d5 Corrected Euclidian
* Saving the dendrogram

### 4. Cluster selection
* Click on the magnifier - Close clusters (Ctrl+T)

### 5. Partition creating
* Hierarchy - Make partition

### 6. Drawing the network
* Change the network to the original one (not dissinilarity) 
* Draw - Network + Partition

### 7. Making permutation
* Partition - Make permutation

### 8. Saving the matrix
* File - Network - Export as Matrix to - EPS - Using Permutation + Partition

### 9. Shrinking network
* Operation - Network + Partition - Shrink Network

### 10. Making permutation with clusters
* Partition - Make permutation

### 11. Saving the matrix with clusters
* File - Network - Export as Matrix to - EPS - Using Permutation + Partition

## Direct blockmodeling
### 1. Open .net file win Pajek
### 2. Blockmodeling
* Network - Create partition - Blockmodeling - Random Start
>Optimaze partition - if you already have some partition
### 3. Blockmodeling window
* Structural equivalence in order to check indirect approach, Regular equivalence and User Defined
>Number of repetition - 1000 is better
>Number of possible blocks - depends on a equivalence and previous knowledge
### 4. Draw network
* Draw - Network + Partition
### 5. Save matrix
* Save matrix if you want


