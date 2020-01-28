# Full networks 
**Clustering based on dissimilarity**
Tried to follow the Pajek [seminar](https://github.com/Daria-Maltseva/pajek/wiki/Equivalence).    
Weak component of 784 nodes. Counted dissimilarity (d5), tried to open the hierarchy, but it was to much for the computer, Pajek closed. 
We need to understand how to reduce the number of nodes. It`s not right to use Largest island, as it is already the island with the nodes more connected to each other then to others.   

## Indirect blockmodeling
1. Open .net file win Pajek
2. Create cluster
```
Cluster - Create complete cluster #Dimention is the same as the number of actors
```
3. Dissimilarity calclulation
```
Operations - Network + cluster - Dissimilarity* - Network based - d5 Corrected Euclidian
#For the structural equivalence, we choose d5 Corrected Euclidian
Saving the dendrogram
```
4. Cluster selection
```
Click on the magnifier - Close clusters (Ctrl+T)
```
5. Partition creating
```
Hierarchy - Make partition
```
6. Drawing the network
```
Change the network to the original one (not dissinilarity) 
Draw - Network + Partition
```
7. Making permutation
```
Partition - Make permutation
```
8. Saving the matrix
```
File - Network - Export as Matrix to - EPS - Using Permutation + Partition
```
9. Shrinking network
```
Operation - Network + Partition - Shrink Network
```
10. Making permutation with clusters
```
Partition - Make permutation
```
11. Saving the matrix with clusters
```
File - Network - Export as Matrix to - EPS - Using Permutation + Partition
```
## Direct blockmodeling
1. Open .net file win Pajek
2. Blockmodeling
```
Network - Create partition - Blockmodeling - Random Start
# Optimaze partition - if you already have some partition
```
3. Blockmodeling window
```
Structural equivalence in order to check indirect approach, Regular equivalence and User Defined
>Number of repetition - 1000 is better
>Number of possible blocks - depends on a equivalence and previous knowledge
```
4. Draw network
```
Draw - Network + Partition
```
5. Save matrix
```
Save matrix if you want
```

# The approach with network reduction: 
First: Recode the names in your network to Latin.     
Remove loops and multiple lines.        
At first we looked at the whole network. We thought that the reduction is needed.       

## How to reduce:     
0) Make blockmodeling (indirect) - take several groups (cores) to explore.     
But: this approachof reduction is not good, as we do not take into account the nodes from other clusters which can be strongly connected.     
1) Preserve the links with large weights: cores approach, OR       
2) Number of neighbours: **ps-cores** - the criterion is the sum of the weights (we choose this)     
- make a cut in respect to ps-core     
- look to the structure     
We selected this approach: 
```
Network - Create Vector - Generalized core - Sum - All
Vector - Info - Look at the distribution of line weights - Choose how to cut (we selected 45) 
Vector - Make partition - By intervals - Selected threshold (choose the threshold so that it the number of nodes will be manageable) 
Operations - Network + Partition - Extract
```
We got the network of 79 nodes, need to **normalize**: 

### Normalization:    
**1st approach**     
```
Network: Create new network - Transform - Line values - Normalize - Sum (this is important when we have the raw data – values on the line weights)
``` 
Count dissimilarity: 
```
- Complete cluster
- Operations - Network + Cluster - Dissimilarity - d5 Euclidean 
```
Get the dendrogram - look at the amount of subgroups 
```
Hierarchy: close clusters  (we close not by the same threshold, but according to the groups that we see – so the cut is done on different level) 
Hierarchy - Make partition 
File - Network - Export as Matrics - Using Partition + Permutation 
```

**2nd approach**     
OR we can **binarize** the network to have better pictures:
``` 
Set all line values to 1 
```
Count dissimilarity (d5) and do the same 

**3rd approach**     
OR **recode** the line values to other (1 - 2 - 3) according to line values distribution (1-10 = 1, 11 – 50 = 2, etc.)     
And then count dissimilarity
    
**4th approach**     
OR **logarithms** - make a rounding - to corresponding values (it will give 3 - 4 values)
**We used this 4th approach**
Network (79 nodes): 
```
transform - line values - ln + transform - line values - add constant (1) 
```
Then we got different values, looked at them and recoded: 
```
Transform - .. - line values - recode [2 3 4]
```
Count dissimilarity among the recoded values (don’t need to normalize)     
_! This approach is better than binary, but binary is better than using just raw values._
Some comments:     
- Picture: The colors of vertices are according to partition colors. Can be changed: 
- If we want to change the order of the obtained clusters, we can make it in Hierarchy:
```
select the cluster – edit - push up, push down
```
Then: 
```
Hierarchy – Make Partition 
Hierarchy – Make Permutation 
```
Then we can save obtain networks (central, according to ps-cores) as matrixes and make the analysis in R (Marjan’s code) – we would not take into consideration those who was not included to the main clusters.  