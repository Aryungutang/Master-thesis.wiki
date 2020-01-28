# Reactions (=Likes)     

Posts-Authors: 12 855 posts and comments which got likes and their 818 authors    
Posts-Actors: 12 855 posts and comments which got likes and 1484 acthors that gave likes    
We replaced "posts" to "authors" and got 1-mode network **[AA_like]** consisted of 1539 nodes (authors and actors)    

# AA_like 
Info on network - multiple lines:
```
==============================================================================
2. C:\Mail.Ru Cloud\ANR HSE\Students\Арюна Раднаева\Nets\AA_like.net (1539)
==============================================================================
Number of vertices (n): 1539
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 43991              0
----------------------------------------------------------
Number of loops                         128              0
Number of multiple lines              26741              0
----------------------------------------------------------

Density [loops allowed] = 0.01857319
Average Degree = 57.16829110
```
Line values 
```
All line values are equal to 1.0000
```
! This means that we need to remove multiple lines and make the line weight as the number of these lines:    
Create new network - Transform - Remove - Multiple lines - Number of lines
```
==============================================================================
3. Simplification (NUM) of N2 (1539)
==============================================================================
Number of vertices (n): 1539
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          11601              0
Number of lines with value#1           5649              0
----------------------------------------------------------
Total number of lines                 17250              0
----------------------------------------------------------
Number of loops                          45              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00728303
Average Degree = 22.41715400
```
## Vectors
### Degree   
Normalize with the number of comments and posts the author made (?). We know the number of posts for each author. We need to count the degree \ weighted degree and save it as vector. Then we insert the column of authors from the .net file to Excel, put the degree, and then using VLOOP (ВПР) we add the number of posts. Then we count the proportion and find the people whose posts are more "liked" (no matter how many of them were).    

The same for other metrics, as for AA_com 

### Line cut 
[40]
```
==============================================================================
7. Extracting N6 according to C6 [1-*] (53)
==============================================================================
Number of vertices (n): 53
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1             86              0
----------------------------------------------------------
Total number of lines                    86              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.03061588
Density2 [no loops allowed] = 0.03120464
Average Degree = 3.24528302
```
Draw: try to show hierarchy on picture (see the comment for AA_com)   

## Partition 
### Islands
```
==============================================================================
2. Islands [Line Weights] in N3 [2,100] (1539, Islands=2)
==============================================================================
Dimension: 1539
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1441   93.6322      1441   93.6322 Ignat Bogdan
         1        96    6.2378      1537   99.8700 Дмитрий Фролов
         2         2    0.1300      1539  100.0000 Любовь Цой
 ----------------------------------------------------------------
       Sum      1539  100.0000
```
Draw   
