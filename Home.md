# Preliminary data analysis 

### 1. Преобразование переменных в R
```
getwd()
setwd("/Users/Admin/Desktop/Ucheba/HSE/socpoh")
.libPaths("C:/Users/Admin/Desktop/Ucheba/HSE/R/library")

load the data
post_comm<-read.csv('Post-comment.csv',sep=';', header=TRUE)

library("bigmemory")
library("foreign")
library("car")

summary(post_comm)

head(post_comm)
post_comm$Text <- NULL
head(post_comm)

post_comm$Post.ID<-as.character(post_comm$Post.ID)
typeof(post_comm$Post.ID)
post_comm$Initial.Post.comment.ID<-as.character(post_comm$Initial.Post.comment.ID)

post_comm$Initial.Post.comment.ID<-as.character(post_comm$Initial.Post.comment.ID)
typeof(post_comm$Initial.Post.comment.ID)

post_comm$Date..time<-as.character(post_comm$Date..time)
`typeof(post_comm$Date..time)`

`post_comm$Author.name<-as.character(post_comm$Author.name)`
typeof(post_comm$Author.name)

post_comm$Author.ID<-as.character(post_comm$Author.ID)
typeof(post_comm$Author.ID)

write.table(post_comm, file = "post_comm1.txt", sep = "\t",
row.names = TRUE, col.names = TRUE)
```
 ### 2. в файле текстовом 
> замена кавычек " на ;
### 3. Сохранить файл как 
>.net + кавычки " " - в начале и в концу
### 4. Открыть файлы в Text to Pajek :
``` separator - semicolon; line from the top to ignore : 1;
 1 column - 2 column
 Post-Author, Post- Reaction
```
### 5. Открыть в Pajek 
> Network - файл post-actor1.net
### 6. show info
``` 
Info on 2-Mode Network 1. C:\Users\Admin\Desktop\Ucheba\HSE\socpoh\post_actor1.net [2-Mode] (14339)
==============================================================================
Number of vertices (n): 14339
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0          43991
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=12855, Cols=1484
Density [2-Mode] = 0.00230599
Average Degree = 6.13585327
``` 
> Значит 14339 авторов и 43991 постов
### 7. Transpose:
```
Network - 2-mode network - Transpose 2 mode

2-Mode Network Transpose
==============================================================================
 Time spent:  0:00:00

==============================================================================
Info on 2-Mode Network 2. Transpose of N1 [2-Mode] (14339)
==============================================================================
Number of vertices (n): 14339
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0          43991
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1484, Cols=12855
Density [2-Mode] = 0.00230599
Average Degree = 6.13585327
```
> Ничего не поменялось
### 8. Открыть post-like1.net
```
Info on 2-Mode Network 3. C:\Users\Admin\Desktop\Ucheba\HSE\socpoh\post_like1.net [2-Mode] (12861)
==============================================================================
Number of vertices (n): 12861
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0          43991
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0          30757
----------------------------------------------------------

2-Mode Network: Rows=12855, Cols=6
Density [2-Mode] = 0.57034876
Average Degree = 6.84099215
> Значит 12861 эмоций и 43991 постов
```
### 9. Transpose again:
> Network - 2-mode network - Transpose 2 mode
```
Info on 2-Mode Network 5. Transpose of N3 [2-Mode] (12861)
==============================================================================
Number of vertices (n): 12861
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0          43991
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0          30757
----------------------------------------------------------

2-Mode Network: Rows=6, Cols=12855
Density [2-Mode] = 0.57034876
Average Degree = 6.84099215
```
> Ничего не поменялось

### 10. А потом не получилось сделать мультипликейшн
> Networks - Multiply Networks

### 10. Получилось 
>если сделать мультипликейшн из первой транспонированной и второй оригинальной
> получается было Post-Actor -> transpose Actor-Post
>Залила Post-Like
>Мультиплай Actor-Post * Post-Like = Actor - Like
```
==============================================================================
Multiplying networks
==============================================================================
 Working...
 Lines around vertices in input networks sorted in ascending order.
 Sorting lines........ 100.00% finished. Time spent: 0:00:06
 Sorting lines........ 100.00% finished. Time spent: 0:00:00
  100.00% finished.
 Time spent:  0:00:07

==============================================================================
Info on 2-Mode Network 6. Multiplying N2 * N3 [2-Mode] (1490)
==============================================================================
Number of vertices (n): 1490
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0            689
Number of lines with value#1              0           3329
----------------------------------------------------------
Total number of lines                     0           4018
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1484, Cols=6
Density [2-Mode] = 0.45125786
Average Degree = 5.39328859
```
### 11. В одномодальную сеть
> Network -> 2-mode network to 1 -mode -> Rows
```
6. Network from ROWS in affiliation network N5 (1484)
==============================================================================
Number of vertices (n): 1484
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0            120
Number of lines with value#1              0        1100266
----------------------------------------------------------
Total number of lines                     0        1100386
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.99932615
Density2 [no loops allowed] = 1.00000000
Average Degree = 1483.00000000
```
> 1484 актора 

### 12. Сохранила двумодальную сеть Actor-Like
### 13. Transform obtained network
>Delete loops
>Make network symmetric:
>Network - Transform - Arcs -> Edges - Bdirected only [MIN]

```
Removing loops
==============================================================================
 Working...
 100.00% finished.
 Time spent:  0:00:00

==============================================================================
Converting bidirectional Arcs to Edges
==============================================================================
 Working...
 100.00% finished.
 Time spent:  0:00:00

==============================================================================
Info on 2-Mode Network 4. Bidirected Arcs to Edges (MIN) of N1 (1490)
==============================================================================
Number of vertices (n): 1490
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0            689
Number of lines with value#1              0           3329
----------------------------------------------------------
Total number of lines                     0           4018
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1484, Cols=6
Density [2-Mode] = 0.45125786
Average Degree = 5.39328859
```
### 14. Из двумодальной в одномодальную : 
>Network - 2-mode network - 2-Mode to 1-Mode - Rows

```
5. Network from ROWS in affiliation network N4 (1484)
==============================================================================
Number of vertices (n): 1484
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0            120
Number of lines with value#1              0        1100266
----------------------------------------------------------
Total number of lines                     0        1100386
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.99932615
Density2 [no loops allowed] = 1.00000000
Average Degree = 1483.00000000
```
### 15. Сохранить одномодальную сеть - AA1-emo
