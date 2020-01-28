# Comments from blockmodeling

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
Matrix01![Matrix01](https://github.com/Daria-Maltseva/socpokh/blob/master/Matrix01.jpeg)
But this is not what we really need. We need to somehow attach the information on clusters to our networks. But we did not manage to do it. 
We tried to use the links that Marjan gave us. 

Picture from Marjan 
![Marjan](https://github.com/Daria-Maltseva/socpokh/blob/master/photo_2019-12-12_14-06-43.jpg)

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
We got the picture 'Plot01'![Plot01](https://github.com/Daria-Maltseva/socpokh/blob/master/Rplot01.png)


