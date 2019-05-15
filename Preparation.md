## Строим динамическую двумодальную сеть постов-авторов
### Подготовка данных в экселе
* 1.Открыть новый файл эксель, нужно переслать данные : Date, Post ID, Author name
* 2.Переменную Date, time копируем рядом. Выделяем данные, затем Данные - Текст по столбцам - с разделителями, далее- символ-разделитель: другой - (тире), далее-готово.
* 3.Удаляем третий столбец со временем (он нам не нужен). Оставляем столбцы с годом и с месяцами.
* 4.=12*(год-2011)+месяц - получаем данные по периоду. Начинается с октября 10 месяца.
* 5.В новый лист копируем переменные: Date new, Post ID, Author name. Сохраняем в текстовом формате (сохранить как - название.txt)

### Создание файла в формате .paj
* 1.Txt to pajek. 
* 2.Post-comment network.
* Separator- semicolon, 1st column - post ID, 2nd column - initial post, line values - Date, Line to ignore - 1, 1-mode network - directed, allow empty cells, allow loops.
* 3.Post-author network. 
* Separator- semicolon, 1st column - post ID, 2nd column - author name, line values - Date, Line to ignore - 1, 2-mode network, allow loops.

### Подготовка данных в текстовом формате
> Важно! убедиться что Configure - Block select mode включен!
* 1.От *Edges: Search - Replace - Find (space), Replace with [ (space, bracket, space). Выделяем с шифтом и мышкой от *Edges до конца перед числом периода захватив один space!
* 2.Так же От *Edges: Search - Replace - Find \n , Replace with [1-*]\n. Выделяем с шифтом и мышкой от *Edges до конца после числа периода захватив один space
* 3 Вернуться в эксель и напротив данных добавить столбец с [1-*], затем в текстовом файле создать новый документ: File-New, скопировать туда весь столбец и добавить на основной файл к Vertices. Важно! убедиться что Configure - Block select mode включен!


