# Comment net period 3
Arjuna had some problems to create reduced network on comments for the period 3. Dasa checked it:     

We have a network `AAdata3.net` of 290 nodes:     
```
29. C:\Mail.Ru Cloud\ANR HSE\Students\+ Арюна Раднаева\blockmodels\Comments_Reduction of nets\AAdata3(1).net (290)
==============================================================================
Number of vertices (n): 290
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           5625              0
Number of lines with value#1          78475              0
----------------------------------------------------------
Total number of lines                 84100              0
----------------------------------------------------------
Number of loops                         290              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 1.00000000
Average Degree = 580.00000000
```
Network - Create Vector - Generalized core - Sum - All    
Vector - Info - Look at the distribution of line weights - Choose how to cut     

```
1. All Sum Pcore of N29 (290)
==============================================================================
Dimension: 290
The lowest value:                     11403.0000
The highest value:                  1321873.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        12                1321873.0000   Victor Korb 
         2        41                1321873.0000   Elena  Chernova 
         3        71                1321873.0000   Ivan Nizgoraev 
         4       130                 749112.0000   Любовь Цой 
         5       125                 704480.0000   Сергей Петров 
         6        26                 704480.0000   Elena Grach 
         7        11                 694125.0000   Виктор Гребенников 
         8        19                 694125.0000   Timur Osmanov 
         9        68                 694125.0000   Sergey  Abashin 
        10        27                 665005.0000   Alexei Kouprianov 
--------------------------------------------------------
Sum (all values):                  32821714.0000

Arithmetic mean:                     113178.3241
Median:                               43792.0000
Standard deviation:                  195154.6817
 2.5% Quantile:                       11403.0000
 5.0% Quantile:                       11403.0000
95.0% Quantile:                      617666.8500
97.5% Quantile:                      694125.0000

       Vector Values                                 Frequency       Freq%     CumFreq  CumFreq%
------------------------------------------------------------------------------------------------
 (                       ...            11403.0000]         75     25.8621          75   25.8621
 (            11403.0000 ...            80375.1053]        121     41.7241         196   67.5862
 (            80375.1053 ...           149347.2105]         41     14.1379         237   81.7241
 (           149347.2105 ...           218319.3158]         13      4.4828         250   86.2069
 (           218319.3158 ...           287291.4211]         12      4.1379         262   90.3448
 (           287291.4211 ...           356263.5263]          7      2.4138         269   92.7586
 (           356263.5263 ...           425235.6316]          4      1.3793         273   94.1379
 (           425235.6316 ...           494207.7368]          1      0.3448         274   94.4828
 (           494207.7368 ...           563179.8421]          0      0.0000         274   94.4828
 (           563179.8421 ...           632151.9474]          2      0.6897         276   95.1724
 (           632151.9474 ...           701124.0526]          8      2.7586         284   97.9310
 (           701124.0526 ...           770096.1579]          3      1.0345         287   98.9655
 (           770096.1579 ...           839068.2632]          0      0.0000         287   98.9655
 (           839068.2632 ...           908040.3684]          0      0.0000         287   98.9655
 (           908040.3684 ...           977012.4737]          0      0.0000         287   98.9655
 (           977012.4737 ...          1045984.5789]          0      0.0000         287   98.9655
 (          1045984.5789 ...          1114956.6842]          0      0.0000         287   98.9655
 (          1114956.6842 ...          1183928.7895]          0      0.0000         287   98.9655
 (          1183928.7895 ...          1252900.8947]          0      0.0000         287   98.9655
 (          1252900.8947 ...          1321873.0000]          3      1.0345         290  100.0000
------------------------------------------------------------------------------------------------
  Total                                                    290    100.0000
```
Vector - Make partition - By intervals - Selected threshold (choose the threshold so that it the number of nodes will be manageable)    
We selected the treshold 80375.1053   
```
2. From Vector V1 [80375.1053] (290)
==============================================================================
Dimension: 290
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1       196   67.5862       196   67.5862 Mikhail Timofeev 
         2        94   32.4138       290  100.0000 Violetta Khabibulina 
 ----------------------------------------------------------------
       Sum       290  100.0000
```  
Operations - Network + Partition - Extract      
Got the network `AAdata_reduced94nodes` of 94 nodes          
```
30. Extracting N29 according to C2 [2] (94)
==============================================================================
Number of vertices (n): 94
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1           8836              0
----------------------------------------------------------
Total number of lines                  8836              0
----------------------------------------------------------
Number of loops                          94              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 1.00000000
Average Degree = 188.00000000
```


