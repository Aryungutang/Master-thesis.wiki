### 1. Выбор нужных данных в экселе
>Нажимаю на фильтр в шапочке: Date, time -> Текстовые фильтры : начинается с - и так по месяцам : 2011-09, 2011-10...


### 2. Преобразование переменных в R
```
getwd()
setwd("/Users/Admin/Desktop/Ucheba/HSE/socpoh")

.libPaths("C:/Users/Admin/Desktop/Ucheba/HSE/R/library") 

###load the data

data11<-read.xlsx('2011_sep.xlsx',colNames = TRUE)

library("bigmemory")
library("foreign")
library("car")
install.packages("openxlsx")
library("openxlsx")

summary(data11)

head(data11)
data11$Text <- NULL
head(data11)
data11$`Link.to.resource.(if.any)` <- NULL

data11$`Date,.time`<-as.character(data11$`Date,.time`)
typeof(data11$`Date,.time`)

data11$`Post.(1)./.comment.to.post.(2)./.comment.to.comment.(3)` <-as.character(data11$`Post.(1)./.comment.to.post.(2)./.comment.to.comment.(3)`)
typeof(data11$`Post.(1)./.comment.to.post.(2)./.comment.to.comment.(3)`)

data11$Post.ID <-as.character(data11$Post.ID)
typeof(data11$Post.ID)

data11$`Initial.Post|comment.ID` <-as.character(data11$`Initial.Post|comment.ID`)
typeof(data11$`Initial.Post|comment.ID`)

data11$Author.name<-as.character(data11$Author.name)
typeof(data11$Author.name)

data11$Author.ID<-as.character(data11$Author.ID)
typeof(data11$Author.ID)


write.table(data11, file = "3data11.txt", sep = "\t",
            row.names = TRUE, col.names = TRUE)

data11$N <-NULL
data11$`Date,.time` <-NULL
data11$`Post.(1)./.comment.to.post.(2)./.comment.to.comment.(3)` <-NULL
data11$`Initial.Post|comment.ID` <-NULL
data11$Author.ID <-NULL
data11$Like.N <-NULL
data11$Love.N <-NULL
data11$Wow.N <-NULL
data11$Haha.N <-NULL
data11$Sad.N <-NULL
data11$Angry.N <-NULL
data11$Thankful.N <-NULL
data11$Comments.N<-NULL

head(data11)

write.table(data11, file = "PAdata11.txt", sep = "\t",
            row.names = TRUE, col.names = TRUE)

```
>Получаю текстовый файл с таблицей 2-mode!!!!
### 3. В файле текстовом
> замена кавычек " на ;
### 4. Сохранить файл как
>.net + кавычки "_" - в начале и в конце.
### 5. Открыть файлы в Text to Pajek :
![](img width="586" alt="txt2p" src="https://user-images.githubusercontent.com/47077350/55718724-14b12200-5a05-11e9-8f93-52b11fbf4892.png")
>Выбрать separator semicolon.
>Line to ignore: 1.
>В 1 column указать - Post/comment; во 2 column - Author.
>Получается двумодальная сеть - Post-Author.
>Повторить для получения сети Post- Reaction.