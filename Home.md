# Preliminary data analysis 

1. Преобразование переменных в R

`getwd()` 
`setwd("/Users/Admin/Desktop/Ucheba/HSE/socpoh")` 
`.libPaths("C:/Users/Admin/Desktop/Ucheba/HSE/R/library")`

`load the data`
`post_comm<-read.csv('Post-comment.csv',sep=';', header=TRUE)`

`library("bigmemory")`
`library("foreign")`
`library("car")`

`summary(post_comm)`

`head(post_comm)`
`post_comm$Text <- NULL`
`head(post_comm)`

`post_comm$Post.ID<-as.character(post_comm$Post.ID)`
`typeof(post_comm$Post.ID)`

`post_comm$Initial.Post.comment.ID<-as.character(post_comm$Initial.Post.comment.ID)`

`post_comm$Initial.Post.comment.ID<-as.character(post_comm$Initial.Post.comment.ID)`
`typeof(post_comm$Initial.Post.comment.ID)`

`post_comm$Date..time<-as.character(post_comm$Date..time)`
`typeof(post_comm$Date..time)`

`post_comm$Author.name<-as.character(post_comm$Author.name)`
`typeof(post_comm$Author.name)`

`post_comm$Author.ID<-as.character(post_comm$Author.ID)`
`typeof(post_comm$Author.ID)`

`write.table(post_comm, file = "post_comm1.txt", sep = "\t",`
`row.names = TRUE, col.names = TRUE)`

2. в файле текстовом замена кавычек " на ;
3. Сохранить файл как .net + кавычки " " - в начале и в концу
4. Открыть файлы в Text to Pajek :
`separator - semicolon; line from the top to ignore : 1;`
`1 column - 2 column`
`Post-Author, Post- Reaction`
