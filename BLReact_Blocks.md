# Blockmodeling steps in Pajek
We have networks for 4 periods, and each network is large (from ~700 to ~1000 nodes). Vlado proposed to make network on reduced networks. Here we already had reduced networks.  

### Delete loops and multiple lines
```
Network – Create new network – Transform – Remove- Multiple lines (SUM)/ Loops
```
### Make a line cut in respect to ps-core 
```
Network - Create Vector - Generalized core - Sum - All
Vector - Info - Look at the distribution of line weights
##choose the threshold so that it the number of nodes will be manageable;
## we selected 45 in the 1 period 
Vector - Make partition - By intervals - Selected threshold 
Operations - Network + Partition - Extract
```
we got the network for the first period of **79 nodes** 

### Normalization of line weights 
Approach with logarithms - make a rounding - to corresponding values (it will give 3 - 4 values)
`Network (79 nodes)`:
```
Transform - line values - ln 
Transform - line values - add constant (1) 
```
Then we got different values, looked at them and recoded
```
Transform - .. - line values - recode [2 3 4]
```

### Count dissimilarity
```
Cluster- Create complete cluster
Operations - Network + Cluster - Dissimilarity - d5 Euclidean 
```
Get the dendrogram - look at the amount of subgroups, and have chosen 5 clusters. 
```
Hierarchy: close clusters  
Hierarchy - Make partition 
File - Network - Export as Matrics - Using Partition + Permutation 
```
Then we saved the network `emo_new_79.net`, and the partition `partition_79.clu`. The same for 3 other periods.    
Then we tried to make a plot in R. 