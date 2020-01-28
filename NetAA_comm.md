# Comments 

[PA_com] Post-Authors: 2-mode network of 34 305 posts and 818 authors who contributed with a post or comment   
[PC] Posts-Comments: 1-mode network of post connected to comments (1) and comments (2) connected to comments (1)     

(PA_com)T x PC = AC_com (by this, we added the info on authors of posts and comments)    
AC_com x (AC_com)T = AA_com (by this, we connected authors through the links of commenting posts and comments)     
**[AA_com]**: 1-mode networks of authors commenting each other    

# AA_com analysis 

## Vectors 
Make a table with authors and all the metrics. It can be done in such a way: you count vectors and save them as separate files. Then you open Excel and insert the list of vertices (from net file) and all the counted vectors, one by one. Then you sort by some metric and take +30 people.    

```
==============================================================================
11. AA_com [1-Mode] (818)
==============================================================================
Number of vertices (n): 818
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           2595              0
Number of lines with value#1           2941              0
----------------------------------------------------------
Total number of lines                  5536              0
----------------------------------------------------------
Number of loops                         353              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00827350
Average Degree = 13.53545232
```
Mind the density and av. degree (for futher comparison) 

### Indegree / Outdegree
### Weighted Indegree
```
==============================================================================
15. Weighted Input Degree of N11 (818)
==============================================================================
Dimension: 818
The lowest value:                         0.0000
The highest value:                     6652.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1         4                   6652.0000   Ivan Nizgoraev
         2        29                   1545.0000   Igor Zadorin
         3        69                   1455.0000   Victor Korb
         4        70                   1420.0000   Trilena Koneva
         5        39                   1239.0000   Владимир Звоновский
         6         8                    937.0000   Alexey  Alexeev
         7       107                    844.0000   Timur Osmanov
         8       104                    596.0000   Alexei Titkov
         9        77                    504.0000   Елена Князева
        10       297                    469.0000   Elena  Chernova
--------------------------------------------------------
Sum (all values):                     31714.0000
```
There is a difference on how many people are commenting \ commented (not weighted) and how intensively the person is commenting \ being commented (weighted) 
### Weighted Outdegree
### Closeness (Input\Output) 
### Betweenenness 
### Loops 
How much the person is involved into commenting of herself\himself (Network - Vector - Get loops) 

## Line cut 
Info on line values:
```
==============================================================================
11. AA_com [1-Mode] (818)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:           2237.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]         2595     46.8750         2595   46.8750
 (                1.0000 ...               58.3333]         2876     51.9509         5471   98.8259
 (               58.3333 ...              115.6667]           44      0.7948         5515   99.6207
 (              115.6667 ...              173.0000]            8      0.1445         5523   99.7652
 (              173.0000 ...              230.3333]            5      0.0903         5528   99.8555
 (              230.3333 ...              287.6667]            4      0.0723         5532   99.9277
 (              287.6667 ...              345.0000]            2      0.0361         5534   99.9639
 (              345.0000 ...              402.3333]            1      0.0181         5535   99.9819
 (              402.3333 ...              459.6667]            0      0.0000         5535   99.9819
 (              459.6667 ...              517.0000]            0      0.0000         5535   99.9819
 (              517.0000 ...              574.3333]            0      0.0000         5535   99.9819
 (              574.3333 ...              631.6667]            0      0.0000         5535   99.9819
 (              631.6667 ...              689.0000]            0      0.0000         5535   99.9819
 (              689.0000 ...              746.3333]            0      0.0000         5535   99.9819
 (              746.3333 ...              803.6667]            0      0.0000         5535   99.9819
 (              803.6667 ...              861.0000]            0      0.0000         5535   99.9819
 (              861.0000 ...              918.3333]            0      0.0000         5535   99.9819
 (              918.3333 ...              975.6667]            0      0.0000         5535   99.9819
 (              975.6667 ...             1033.0000]            0      0.0000         5535   99.9819
 (             1033.0000 ...             1090.3333]            0      0.0000         5535   99.9819
 (             1090.3333 ...             1147.6667]            0      0.0000         5535   99.9819
 (             1147.6667 ...             1205.0000]            0      0.0000         5535   99.9819
 (             1205.0000 ...             1262.3333]            0      0.0000         5535   99.9819
 (             1262.3333 ...             1319.6667]            0      0.0000         5535   99.9819
 (             1319.6667 ...             1377.0000]            0      0.0000         5535   99.9819
 (             1377.0000 ...             1434.3333]            0      0.0000         5535   99.9819
 (             1434.3333 ...             1491.6667]            0      0.0000         5535   99.9819
 (             1491.6667 ...             1549.0000]            0      0.0000         5535   99.9819
 (             1549.0000 ...             1606.3333]            0      0.0000         5535   99.9819
 (             1606.3333 ...             1663.6667]            0      0.0000         5535   99.9819
 (             1663.6667 ...             1721.0000]            0      0.0000         5535   99.9819
 (             1721.0000 ...             1778.3333]            0      0.0000         5535   99.9819
 (             1778.3333 ...             1835.6667]            0      0.0000         5535   99.9819
 (             1835.6667 ...             1893.0000]            0      0.0000         5535   99.9819
 (             1893.0000 ...             1950.3333]            0      0.0000         5535   99.9819
 (             1950.3333 ...             2007.6667]            0      0.0000         5535   99.9819
 (             2007.6667 ...             2065.0000]            0      0.0000         5535   99.9819
 (             2065.0000 ...             2122.3333]            0      0.0000         5535   99.9819
 (             2122.3333 ...             2179.6667]            0      0.0000         5535   99.9819
 (             2179.6667 ...             2237.0000]            1      0.0181         5536  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     5536    100.0000
```
This distribution helps us to determine the treshold to make a link cut. We choose 58.    
Network - Transform - Remove lines with value - Lower than [58]    
Network - Create partition - Centrality - Degree - All    
Operations - Network + Partition - Extract ... 
```
==============================================================================
37. Extracting N36 according to C16 [1-*] (35)
==============================================================================
Number of vertices (n): 35
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1             66              0
----------------------------------------------------------
Total number of lines                    66              0
----------------------------------------------------------
Number of loops                          27              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.05387755
Average Degree = 3.77142857
```
Draw    

Some of these 35 nodes are separate on the picture - they have loops to themselves, and the line weight is > 58.   
Try to drow in a way to show the hierarchy - nodes citing on the top, cited and citing in the center and cited in the bottom.    

## Partitions
However, the link cut is not the best option, as it cannot show some nodes which are strongly connected to each other but which line weights are not larger than treshold. Thats why we use Islands approach. 

### Islands 
Network - Partition - Islands - Generate networks with islands 
... - Islands - General [2, 100]
Partition - Canonical partition - Decreasing frequences 
```
==============================================================================
23. Canonized [Decreasing frequencies] C22 (818)
==============================================================================
Dimension: 818
The lowest value:  0
The highest value: 7

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       708   86.5526       708   86.5526 German Safonov
         1        98   11.9804       806   98.5330 Дмитрий Фролов
         2         2    0.2445       808   98.7775 Varvara Kobyshcha
         3         2    0.2445       810   99.0220 Tatyana Drozdova
         4         2    0.2445       812   99.2665 Alexander Bgk
         5         2    0.2445       814   99.5110 Алексей Алексеевич Карякин
         6         2    0.2445       816   99.7555 Andrey Fesenko
         7         2    0.2445       818  100.0000 Rumia Romashkina
 ----------------------------------------------------------------
       Sum       818  100.0000
```
Operations - Network + Partition - Extract ....    
Draw 

### Strong components 
Minimum size [2]   
```
==============================================================================
25. Strong Components of N11 [>=2] (818, comp.=3)
==============================================================================
Dimension: 818
The lowest value:  0
The highest value: 3

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0       376   45.9658       376   45.9658 German Safonov
         1       437   53.4230       813   99.3888 Дмитрий Фролов
         2         3    0.3667       816   99.7555 Tatyana Drozdova
         3         2    0.2445       818  100.0000 Kristina Popova
 ----------------------------------------------------------------
       Sum       818  100.0000
```
Read about strong components in networks and interprete these results

### Weak components 
Minimum size [2]
```
==============================================================================
27. Weak Components of N11 [>=2] (818, comp.=1)
==============================================================================
Dimension: 818
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        34    4.1565        34    4.1565 Мариям Бельдеубаева
         1       784   95.8435       818  100.0000 Дмитрий Фролов
 ----------------------------------------------------------------
       Sum       818  100.0000
```

### k-Cores 
Partition - k-Cores - Input \ Output    
I do not actually understand the results...