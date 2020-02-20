# Visualization of clusters obtained by blockmodeling

We constructed 4 networks (on likes) for 4 time periods. Then we used Pajek for reduction (based on PS-cores) and got 4 networks with the sizes T1 = 79, T2 = 84, T3 = 87, T4 = 88 nodes. We also got partitions (.clu) for these networs, saved as separate files.    
Then we tried to use the code that Marjan send us:
```
# libraries
install.packages("blockmodeling")
install.packages("randomNames")
install.packages("igraph")
install.packages("network")
install.packages("rngtools")

library(blockmodeling)
library(randomNames)
library(igraph)
library(network)
library(rngtools)

# sample data
n <- 50
net <- matrix(data = sample(0:1, size = n*n, replace = TRUE, prob = c(.8, .2)), nrow = n, ncol = n)
rownames(net) <- colnames(net) <- randomNames(n = n, name.order = "first.last", name.sep = " ")

# visualising
plot.mat(x = net, 
         main = "a network", 
         mar = rep(5, 4), 
         print.val = TRUE, 
         plot.legend = FALSE, 
         title.line = 0.5, 
         print.x.axis.val = TRUE, 
         print.y.axis.val = TRUE)

# blockmodeling
res <- optRandomParC(M = net, # network
                     k = 4,  # number of clusters
                     rep = 500,  # number of repetitions
                     approach = "bin",  # approach (binary, valued)
                     blocks = c("null", "com"), # allowed blocks - use array for, e.g., null OR complete
                     nCores = 0) # 0 = all but one

# parition
clu(res)

# image matrix
IM(res)

library(car)
renamedPartition <- recode(clu(res), "1 = 4; 4 = 1")

# visualising
plot.mat(x = net, 
         colLabels = renamedPartition,
         clu = renamedPartition,
         main = "a network", 
         mar = rep(5, 4), 
         print.val = TRUE, 
         plot.legend = FALSE, 
         title.line = 2.5, 
         print.x.axis.val = FALSE, 
         print.y.axis.val = TRUE)

networkIM <- fun.by.blocks(res$M, clu=clu(res),FUN="mean", na.rm=TRUE, ignore.diag = TRUE)
networkIM[is.nan(networkIM)] <- 1

network <- graph_from_adjacency_matrix(networkIM, weighted=TRUE, mode="directed", diag=TRUE)

# vertex size
vertexSize <- sqrt(table(clu(res))) + 5

dev.off()
par(lwd = 5)
plot.igraph(network,  
            #loop.size = 0.25,
            #layout = layout,
            #edge.loop.angle= -1,
            vertex.size = vertexSize,
            #vertex.shape="pie", 
            #vertex.pie=values,
            #vertex.pie.color = list(myColor),#barve,
            #pie.density = 5,
            #pie.lty = 2,
            #vertex.frame.color = rep(c("blue","red"), times = c(k_raz, k_inst)), 
            vertex.label = NA,
            edge.width=E(network)$weight*5,                     
            edge.arrow.size=1,                          
            edge.arrow.width=1   
            #edge.color = barvniVektor,
            #edge.lty=c("solid")
)

# visualisation of two partitions 
# https://www.r-bloggers.com/parcats-0-0-1-released/
# https://www.rdocumentation.org/packages/bipartite/versions/2.11/topics/plotweb (I used this in my papers.)
```

The example data worked well. Then we decided to use our data:
```
n1 <-loadnetwork2("emo_new_79.net",useSparseMatrix = NULL, minN = 50) 
clu1 <- loadvector("partition1_79.clu")
```
We used 'n1' for all the codes, it worked. But our aim was to use the information from the 'clu1' as defined clusters in the network 'n1'. We managed to produce the picture of matrix with the blue lines marking clusters, using the following: 
```
plot.mat(x = n1,
         clu = clu1,
         main = "a network", 
         mar = rep(5, 4), 
         print.val = TRUE, 
         plot.legend = FALSE, 
         title.line = 2.5, 
         print.x.axis.val = FALSE, 
         print.y.axis.val = TRUE)
```
Matrix01![Matrix01](https://github.com/Aryungutang/Master-thesis/blob/master/Matrix01.jpeg)
But this is not what we really need. We need to somehow attach the information on clusters to our networks. But we did not manage to do it. 
We tried to use the links that Marjan gave us. 

Picture from Marjan 
![Marjan](https://github.com/Aryungutang/Master-thesis/blob/master/photo_2019-12-12_14-06-43.jpg)

## Package 'bipartite' - 'plotweb'
The pakcage that Marjan used in his visualizations.    
! We did not understand how to add the data for different time points. Even though we tried with the network for T1 and it worked (but there was no sense). We need to create file with all 4 periods, but we do not know how.)

## Package 'easyalluvial'
To use this package, we decided to make a "testing" data table with 4 time points, 10 people and their clusters (1-2-3-4) (at first we had people names there, but then we did not know how to delete them from visualization, and left just the numbers):
```
T1	T2	T3	T4
1	1	1	1
2	2	1	2
3	2	1	3
3	2	1	4
4	2	1	1
1	3	2	2
1	2	2	3
4	3	2	4
3	3	2	1
3	4	2	2
```
Then we used the code: 
```
install.packages("easyalluvial")
library("easyalluvial")
data2<-read.xlsx('check1.xlsx',colNames = TRUE)

alluvial_wide( data = data2
               ,id = NULL
               , max_variables = 4
               , bins = 4, #number of groups 
               #, order_levels = c('3', '1', '4', '2') #ordering from bottom 
               , bin_labels = c("1", "2", "3", "4") #names of the groups 
               , fill_by = 'values' )
```
We got the picture 'Plot01'![Plot01](https://github.com/Aryungutang/Master-thesis/blob/master/Rplot01.png)

## Next code
Then Marjan has sent us another code for R: 
```
library(blockmodeling)
library(randomNames)
library(igraph)
library(network)
library(rngtools)
library(easyalluvial)

getwd()

n1 <-loadnetwork2("emo_new_79.net", useSparseMatrix = NULL, minN = 50) 
clu1 <- loadvector("partition1_79.clu")

n2 <-loadnetwork2("emo2_new_84.net", useSparseMatrix = NULL, minN = 50) 
clu2 <- loadvector("partition2_84.clu")

plot.mat(x = n1,
         clu = clu1,
         main = "a network", 
         mar = rep(5, 4), 
         print.val = TRUE, 
         plot.legend = FALSE, 
         title.line = 2.5, 
         print.x.axis.val = FALSE, 
         print.y.axis.val = TRUE)

plot.mat(x = n2,
         clu = clu2,
         main = "a network", 
         mar = rep(5, 4), 
         print.val = TRUE, 
         plot.legend = FALSE, 
         title.line = 2.5, 
         print.x.axis.val = FALSE, 
         print.y.axis.val = TRUE)


TP1 <- data.frame("ids" = rownames(n1), "cluster" = clu1)
TP2 <- data.frame("ids" = rownames(n2), "cluster" = clu2)

mergedData <- merge(TP1, TP2, by ="ids", all = TRUE)

# commrcial
# http://ibmi.mf.uni-lj.si/mz/2018/no-1/Cugmas2018.pdf
library(mri)

MARI(U = mergedData[,2], V = mergedData[,3])

MAW1(U = mergedData[,2], V = mergedData[,3])
MAW2(U = mergedData[,2], V = mergedData[,3])

completeOnlyData <- na.omit(mergedData)
MARI(U = completeOnlyData[,2], V = completeOnlyData[,3])
MAW1(U = completeOnlyData[,2], V = completeOnlyData[,3])
MAW2(U = completeOnlyData[,2], V = completeOnlyData[,3])
# Your clusters are extremely unstable: there is a lot of splitting 
# and merging of clusters; the instality is high even if you not taking 
# into account the incomers and outgoers.
#

alluvial_wide(data = mergedData[,c(2:3)], NA_label = "not present")
```

### Some comments from Marjan:

`I tested my function for calculating corrected ED and it works fine. This mean that  you got different results because you cutted the tree differently. However, I think that your results and approach are OK. You could also try to use blockmodeling for valued networks, but I do not know if you would get more valid results. The stability of your obtained clusters is low which is an indicator that a lot is happening on FB. However, it can also be a consequence of the way how you reduced the network and how you selected the number of clusters. The stability measures' values could be higher if you would chose a lower number of clusters, but (I think) that not significantly. You can try.`

## Plot for 4 periods 
Added the following to the code `analysis.r`: 
```
n3 <-loadnetwork2("emo3_new_87.net", useSparseMatrix = NULL, minN = 50) 
clu3 <- loadvector("partition3_87.clu")

n4 <-loadnetwork2("emo4_new_88.net", useSparseMatrix = NULL, minN = 50) 
clu4 <- loadvector("partition4_88.clu")

plot.mat(x = n3,
         clu = clu3,
         main = "Network 3", 
         mar = rep(5, 4), 
         print.val = TRUE, 
         plot.legend = FALSE, 
         title.line = 2.5, 
         print.x.axis.val = FALSE, 
         print.y.axis.val = TRUE)

plot.mat(x = n4,
         clu = clu4,
         main = "Network 4", 
         mar = rep(5, 4), 
         print.val = TRUE, 
         plot.legend = FALSE, 
         title.line = 2.5, 
         print.x.axis.val = FALSE, 
         print.y.axis.val = TRUE)

TP3 <- data.frame("ids" = rownames(n3), "cluster" = clu3)
TP4 <- data.frame("ids" = rownames(n4), "cluster" = clu4)

mergedData <- merge(TP1, TP2, TP3, TP4, by ="ids", all = TRUE)
## did not work 

mergedData <- merge(TP1, TP2, by ="ids", all = TRUE)
mergedData1 <- merge(mergedData, TP3, by ="ids", all = TRUE)
mergedData2 <- merge(mergedData1, TP4, by ="ids", all = TRUE)

alluvial_wide(data = mergedData2[,c(2:5)], NA_label = "not present")
```
The resulting picture ![picture](https://github.com/Aryungutang/Master-thesis/blob/master/plot_zoom_png) 

Better visualization: 
```
colnames(TP1)
names(TP1)[names(TP1) == "cluster"] <- "T1"

colnames(TP2)
names(TP2)[names(TP2) == "cluster"] <- "T2"

colnames(TP3)
names(TP3)[names(TP3) == "cluster"] <- "T3"

colnames(TP4)
names(TP4)[names(TP4) == "cluster"] <- "T4"

mergedData <- merge(TP1, TP2, by ="ids", all = TRUE)
mergedData1 <- merge(mergedData, TP3, by ="ids", all = TRUE)
mergedData2 <- merge(mergedData1, TP4, by ="ids", all = TRUE)

alluvial_wide( data = mergedData2[,c(2:5)]
               , NA_label = "not present"
               ,id = NULL
               #, max_variables = 4
               #, bins = 4, #number of groups 
               #, order_levels = c('3', '1', '4', '2') #ordering from bottom 
               , bin_labels = c("1", "2", "3", "4", "5") #names of the groups 
               , fill_by = 'values' 
)
```
![](https://github.com/Aryungutang/Master-thesis/blob/master/plot_zoom_png2)

## Smaller number of clusters
We decied to look what will happen when we have smaller number of clusters. We made new partitions with 2 clusters for TP1 - TP3, and 3 clusters for TP4 (because there were only 2 people in the "real" core).      
We used the following code:       
```
n1 <-loadnetwork2("emo_new_79.net", useSparseMatrix = NULL, minN = 50) 
clu1 <- loadvector("partition1_79_2.clu")

n2 <-loadnetwork2("emo2_new_84.net", useSparseMatrix = NULL, minN = 50) 
clu2 <- loadvector("partition2_84_2.clu")

n3 <-loadnetwork2("emo3_new_87.net", useSparseMatrix = NULL, minN = 50) 
clu3 <- loadvector("partition3_87_2.clu")

n4 <-loadnetwork2("emo4_new_88.net", useSparseMatrix = NULL, minN = 50) 
clu4 <- loadvector("partition4_88_3.clu")

plot.mat(x = n1,
         clu = clu1,
         main = "a network", 
         mar = rep(5, 4), 
         print.val = TRUE, 
         plot.legend = FALSE, 
         title.line = 2.5, 
         print.x.axis.val = FALSE, 
         print.y.axis.val = TRUE)

plot.mat(x = n2,
         clu = clu2,
         main = "a network", 
         mar = rep(5, 4), 
         print.val = TRUE, 
         plot.legend = FALSE, 
         title.line = 2.5, 
         print.x.axis.val = FALSE, 
         print.y.axis.val = TRUE)

plot.mat(x = n3,
         clu = clu3,
         main = "Network 3", 
         mar = rep(5, 4), 
         print.val = TRUE, 
         plot.legend = FALSE, 
         title.line = 2.5, 
         print.x.axis.val = FALSE, 
         print.y.axis.val = TRUE)

plot.mat(x = n4,
         clu = clu4,
         main = "Network 4", 
         mar = rep(5, 4), 
         print.val = TRUE, 
         plot.legend = FALSE, 
         title.line = 2.5, 
         print.x.axis.val = FALSE, 
         print.y.axis.val = TRUE)

TP1 <- data.frame("ids" = rownames(n1), "cluster" = clu1)
TP2 <- data.frame("ids" = rownames(n2), "cluster" = clu2)
TP3 <- data.frame("ids" = rownames(n3), "cluster" = clu3)
TP4 <- data.frame("ids" = rownames(n4), "cluster" = clu4)

colnames(TP1)
names(TP1)[names(TP1) == "cluster"] <- "T1"

colnames(TP2)
names(TP2)[names(TP2) == "cluster"] <- "T2"

colnames(TP3)
names(TP3)[names(TP3) == "cluster"] <- "T3"

colnames(TP4)
names(TP4)[names(TP4) == "cluster"] <- "T4"

mergedData <- merge(TP1, TP2, by ="ids", all = TRUE)
mergedData1 <- merge(mergedData, TP3, by ="ids", all = TRUE)
mergedData2 <- merge(mergedData1, TP4, by ="ids", all = TRUE)

MARI(U = mergedData2[,2], V = mergedData2[,3])

MAW1(U = mergedData2[,2], V = mergedData2[,3])
MAW2(U = mergedData2[,2], V = mergedData2[,3])

completeOnlyData2 <- na.omit(mergedData2)
MARI(U = completeOnlyData2[,2], V = completeOnlyData2[,3])
MAW1(U = completeOnlyData2[,2], V = completeOnlyData2[,3])
MAW2(U = completeOnlyData2[,2], V = completeOnlyData2[,3])
```
The indices are: 
```
> MARI(U = mergedData2[,2], V = mergedData2[,3])
[1] 0.01680306
> MAW1(U = mergedData2[,2], V = mergedData2[,3])
[1] 0.01695166
> MAW2(U = mergedData2[,2], V = mergedData2[,3])
[1] 0.01718737
> completeOnlyData2 <- na.omit(mergedData2)
> MARI(U = completeOnlyData2[,2], V = completeOnlyData2[,3])
[1] 0.3047541
> MAW1(U = completeOnlyData2[,2], V = completeOnlyData2[,3])
[1] 0.2794555
> MAW2(U = completeOnlyData2[,2], V = completeOnlyData2[,3])
[1] 0.3319466
```
Looks like now they are better.   
We produce the picture with the code: 
```
alluvial_wide( data = mergedData2[,c(2:5)]
               , NA_label = "NA"
               ,id = NULL
               #, max_variables = 4
               , bins = 3, #number of groups 
               #, order_levels = c('3', '1', '4', '2') #ordering from bottom 
               , bin_labels = c("1", "2", "3") #names of the groups 
               , fill_by = 'all_flows' 
)
```
Looks like everything is correct, according to the code. But on the picture, we have our clusters 1 and 2 "merged" - they are not separate. Even though fot TP4 we have 3 clusters, as it should be. 
![Plot](https://github.com/Aryungutang/Master-thesis/blob/master/Rplot02.png)

Marjan helped us:
```
# You do not have to rename columns in seperate lines, because you can do this when defining a data frame.
# You have to tell the alluvial_wide that the values (NA, 1, 2) are not numerical but factors.
# You can do this by as.factor() function.
```
### The code (1, where Partition 4 has 3 clusters) 
```
setwd("C:/Mail.Ru Cloud/ANR HSE/Students/+ Арюна Раднаева/blockmodels/Nets 4 periods")
getwd()

library(blockmodeling)
library(randomNames)
library(igraph)
library(network)
library(rngtools)
library(easyalluvial)

n1 <-loadnetwork2("emo_new_79.net", useSparseMatrix = NULL, minN = 50) 
clu1 <- loadvector("partition1_79_2.clu")
n2 <-loadnetwork2("emo2_new_84.net", useSparseMatrix = NULL, minN = 50) 
clu2 <- loadvector("partition2_84_r.clu")
n3 <-loadnetwork2("emo3_new_87.net", useSparseMatrix = NULL, minN = 50) 
clu3 <- loadvector("partition3_87_r.clu")
n4 <-loadnetwork2("emo4_new_88.net", useSparseMatrix = NULL, minN = 50) 
clu4 <- loadvector("partition4_88_3_r.clu")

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
```
The indices are: 
```
> library(mri)
Warning message:
пакет ‘mri’ был собран под R версии 3.5.2 
> MARI(U = mergedData2[,2], V = mergedData2[,3])
[1] 0.01675569
> MAW1(U = mergedData2[,2], V = mergedData2[,3])
[1] 0.01661856
> MAW2(U = mergedData2[,2], V = mergedData2[,3])
[1] 0.01687041
> completeOnlyData <- na.omit(mergedData2)
> MARI(U = completeOnlyData[,2], V = completeOnlyData[,3])
[1] 0.3107821
> MAW1(U = completeOnlyData[,2], V = completeOnlyData[,3])
[1] 0.281517
> MAW2(U = completeOnlyData[,2], V = completeOnlyData[,3])
[1] 0.33641
```
![Picture 1.1.](https://github.com/Aryungutang/Master-thesis/blob/master/Rplot1.png)
![Picture 1.2.](https://github.com/Aryungutang/Master-thesis/blob/master/Rplot2_all%20flows.png)

### The code (2, where Partition 4 has 2 clusters) 
```
n4 <-loadnetwork2("emo4_new_88.net", useSparseMatrix = NULL, minN = 50) 
clu41 <- loadvector("partition4_88_2_r.clu")

TP10 <- data.frame("ids" = rownames(n1), "T1" = as.factor(clu1))
TP20 <- data.frame("ids" = rownames(n2), "T2" = as.factor(clu2))
TP30 <- data.frame("ids" = rownames(n3), "T3" = as.factor(clu3))
TP40 <- data.frame("ids" = rownames(n4), "T4" = as.factor(clu41))

mergedData0 <- merge(TP10, TP20, by ="ids", all = TRUE)
mergedData10 <- merge(mergedData0, TP30, by ="ids", all = TRUE)
mergedData20 <- merge(mergedData10, TP40, by ="ids", all = TRUE)

head(mergedData20)

alluvial_wide( data = mergedData20[,c(2:5)], 
               NA_label = "NA",
               id = NULL,
               fill_by = 'all_flows'
)
```
The indices are: 
```
> MARI(U = mergedData20[,2], V = mergedData20[,3])
[1] 0.01720355
> MAW1(U = mergedData20[,2], V = mergedData20[,3])
[1] 0.01676295
> MAW2(U = mergedData20[,2], V = mergedData20[,3])
[1] 0.01653354
> completeOnlyData1 <- na.omit(mergedData20)
> MARI(U = completeOnlyData1[,2], V = completeOnlyData1[,3])
[1] 0.3049281
> MAW1(U = completeOnlyData1[,2], V = completeOnlyData1[,3])
[1] 0.2842353
> MAW2(U = completeOnlyData1[,2], V = completeOnlyData1[,3])
[1] 0.3344325
```
![Picture 2.1](https://github.com/Aryungutang/Master-thesis/blob/master/Rplot2.png)
![Picture 2.2.](https://github.com/Aryungutang/Master-thesis/blob/master/Rplot2_all%20flows.png)