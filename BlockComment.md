# Blockmodeling steps in Pajek
We have networks for 4 periods, and each network is large (from ~300  to ~500 nodes). Vlado proposed to make network on reduced networks. Here we already had reduced networks.  

### Delete loops and multiple lines
```
Network – Create new network – Transform – Remove- Multiple lines (SUM)/ Loops
```
### Make a line cut in respect to ps-core 
```
Network - Create Vector - Generalized core - Sum - All
Vector - Info - Look at the distribution of line weights
##choose the threshold so that it the number of nodes will be manageable;

Vector - Make partition - By intervals - Selected threshold 
Operations - Network + Partition - Extract
```

### Normalization of line weights 
Approach with logarithms - make a rounding - to corresponding values (it will give 3 - 4 values):
```
Transform - line values - ln 
Transform - line values - add constant (1) 
```
Then we got different values, looked at them and recoded
```
Transform - .. - line values - recode [0 1 2]*
```
in the 3rd period [4 7 11]  and in the 4th period [0 3 6] 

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

#Picture in R

```
setwd("C:/Mail.Ru Cloud/ANR HSE/Students/+ Арюна Раднаева/blockmodels/Comments_Reduction of nets/Final")
getwd()

library(blockmodeling)
library(randomNames)
library(igraph)
library(network)
library(rngtools)
library(easyalluvial)

n1 <-loadnetwork2("RedComm1.net", useSparseMatrix = NULL, minN = 50) 
clu1 <- loadvector("partition1_79.clu")
n2 <-loadnetwork2("RedComm2_72.net", useSparseMatrix = NULL, minN = 50) 
clu2 <- loadvector("partition2_72.clu")
n3 <-loadnetwork2("RedComm3_94.net", useSparseMatrix = NULL, minN = 50) 
clu3 <- loadvector("partition_3_94.clu")
n4 <-loadnetwork2("RedComm_4_75.net", useSparseMatrix = NULL, minN = 50) 
clu4 <- loadvector("partition_4_75.clu")

TP1 <- data.frame("ids" = rownames(n1), "T1" = as.factor(clu1))
TP2 <- data.frame("ids" = rownames(n2), "T2" = as.factor(clu2))
TP3 <- data.frame("ids" = rownames(n3), "T3" = as.factor(clu3))
TP4 <- data.frame("ids" = rownames(n4), "T4" = as.factor(clu4))

mergedData <- merge(TP1, TP2, by ="ids", all = TRUE)
mergedData1 <- merge(mergedData, TP3, by ="ids", all = TRUE)
mergedData2 <- merge(mergedData1, TP4, by ="ids", all = TRUE)

head(mergedData2)

alluvial_wide( data = mergedData2[,c(2:5)], 
               NA_label = "NA",
               id = NULL, 
               fill_by = 'all_flows'
)

alluvial_wide( data = mergedData2[,c(2:5)], 
               NA_label = "NA",
               id = NULL
)
```
Indices are: 
```
> library(mri)
> MARI(U = mergedData2[,2], V = mergedData2[,3])
[1] 0.005221376
> MAW1(U = mergedData2[,2], V = mergedData2[,3])
[1] 0.003266425
> MAW2(U = mergedData2[,2], V = mergedData2[,3])
[1] 0.002969562
> completeOnlyData <- na.omit(mergedData2)
> MARI(U = completeOnlyData[,2], V = completeOnlyData[,3])
[1] 0.0885934
> MAW1(U = completeOnlyData[,2], V = completeOnlyData[,3])
[1] 0.08399098
> MAW2(U = completeOnlyData[,2], V = completeOnlyData[,3])
[1] 0.08914683
```
![Pic1](https://github.com/Aryungutang/Master-thesis/blob/master/Comm_Rplot1.png)
![Pic2](https://github.com/Aryungutang/Master-thesis/blob/master/Comm_Rplot1_all%20flows.png)