### 1. Post-comment network
>In text to pajek
* Allow loops
* Allow empty cells
* 1 line from the top to ignore

### 2. Post-author network
>In text to pajek
* Allow loops
* 1 line from the top to ignore

### 3.Open pajek
1. Транспонирование сети Post – Author (РА), получается  Author – Post (AP)
2. Умножение сети Author – Post (AP) на сеть Post – Comment (PA), получается двумодальная сеть Author – Comment (AC)
3. Транспонирование сети Author – Comment (AC), получается Comment – Author (AC) Comment – Author (AC)
4. Умножение сети Author – Comment (AC) на транспонированную сеть Comment – Author (CА).
>(PA)T * PC = AP * PC = AC 
>AC * (AC)T = AC * CA = AA(com)

### 4. Save the network
>Delete loops
* Network > Create new network > Transform > Remove > Loops
