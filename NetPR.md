### 1. Open excel file with the specific year data
* Copy file "Emotions" to the second list

### 2. Сеть Актор-Реакция
* Добавляем столбец рядом с ID постов
* Чтобы сократить список постов во вкладке Emotions используем ВПР
> ==ВПР(B671;Лист1!D:D;1;0)
* Искомое значение - 1 значение в постах в эмоциях
* Таблица - Лист 1 - Вся таблица постов
* 1;0)
* Сохранить как значения в новый файл excel

### 3. Сеть Автор-Пост
* В первой вкладке, добавляем столбец рядом с с ID постов
>=ВПР(D2;Лист2!B:B;1;0)
* Искомое значение - 1 значение в постах в основном файле
* Таблица - Лист 2 - Таблица постов в эмоциях
* 1;0)
* Сохранить как значения в новый файл excel

### 3. Сеть Автор-Актор
* На одном листе акторы-посты и посты-авторы
>==ВПР(A2;F:G;2;0)
* Искомое значение - 1 значение в постах вместе с авторами
* Таблица - посты-акторы рядом
* 2;0) , нас интересуют имена, поэтому 2
* Сохранить как значения в новый файл excel


### R part 
>Для создания текстового файла
```
#Post-author net 12
PostAuth12 <-read.xlsx('post_author12.xlsx',colNames = TRUE)

head(PostAuth12)


write.table(PostAuth12 , file = "post_author12.txt", sep = "\t",
            row.names = TRUE, col.names = TRUE)

#author-like net 12
emo12 <-read.xlsx('emotions12.xlsx',colNames = TRUE)

emo12$N<-NULL
emo12$X3<-NULL
emo12$Author.ID<-NULL
emo12$`Reaction.type.(1.-.6)`<-NULL

head(emo12)

write.table(emo12, file = "Emo12.txt", sep = "\t",
            row.names = TRUE, col.names = TRUE)
```
### 3. В файле текстовом
*  замена кавычек " на ;
* Добавление названия нового столбца N > ;N;

### 4. Открыть файлы в Text to Pajek :

* Выбрать separator semicolon.
* Line to ignore: 1.
* Allow loops.
* В 1 column указать - Actors Name; во 2 column - Author name
* 1-mode network: directed (Arcs)

### 5. Открыть файл в  Pajek 
