### 1. Преобразование переменных в R
```
getwd()
setwd(&quot;/Users/Admin/Desktop/Ucheba/HSE/socpoh&quot;)
.libPaths(&quot;C:/Users/Admin/Desktop/Ucheba/HSE/R/library&quot;)
load the data
post_comm&lt;-read.csv(&#39;Post-comment.csv&#39;,sep=&#39;;&#39;, header=TRUE)
library(&quot;bigmemory&quot;)
library(&quot;foreign&quot;)
library(&quot;car&quot;)
summary(post_comm)
head(post_comm)
post_comm$Text &lt;- NULL
head(post_comm)
post_comm$Post.ID&lt;-as.character(post_comm$Post.ID)
typeof(post_comm$Post.ID)
post_comm$Initial.Post.comment.ID&lt;-as.character(post_comm$Initial.Post.comment.ID)
post_comm$Initial.Post.comment.ID&lt;-as.character(post_comm$Initial.Post.comment.ID)
typeof(post_comm$Initial.Post.comment.ID)
post_comm$Date..time&lt;-as.character(post_comm$Date..time)
`typeof(post_comm$Date..time)`
`post_comm$Author.name&lt;-as.character(post_comm$Author.name)`
typeof(post_comm$Author.name)
post_comm$Author.ID&lt;-as.character(post_comm$Author.ID)
typeof(post_comm$Author.ID)
write.table(post_comm, file = &quot;post_comm1.txt&quot;, sep = &quot;\t&quot;,
row.names = TRUE, col.names = TRUE)
```
>Получаю текстовый файл с таблицей
### 2. В файле текстовом
> замена кавычек &quot; на ;
### 3. Сохранить файл как
>.net + кавычки &quot; &quot; - в начале и в конце.
### 4. Открыть файлы в Text to Pajek :
![](img width="586" alt="txt2p" src="https://user-images.githubusercontent.com/47077350/55718724-14b12200-5a05-11e9-8f93-52b11fbf4892.png")
>Выбрать separator semicolon.
>Line to ignore: 1.
>В 1 column указать - Post/comment; во 2 column - Author.
>Получается двумодальная сеть - Post-Author.
>Повторить для получения сети Post- Reaction.