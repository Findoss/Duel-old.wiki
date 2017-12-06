<a name="Board"></a>

## Board
Логическое представление игрового поля

**Kind**: global class  
**Emits**: <code>event:Board</code>  

* [Board](#Board)
    * [new Board([rows], [columns], [maxTypeGenerateRunes])](#new_Board_new)
    * [.rows](#Board+rows) : <code>Number</code>
    * [.columns](#Board+columns) : <code>Number</code>
    * [.maxTypeGenerateRunes](#Board+maxTypeGenerateRunes) : <code>Number</code>
    * [.board](#Board+board) : [<code>Array.&lt;Rune&gt;</code>](#Rune)
    * [.clusters](#Board+clusters) : [<code>Array.&lt;cluster&gt;</code>](#cluster)
    * [.countRunes](#Board+countRunes) : [<code>countRunes</code>](#countRunes)
    * [.addCountTypesRune(type)](#Board+addCountTypesRune) ⇒ [<code>countRunes</code>](#countRunes)
    * [.areTheSame(coordRuneOne, coordRuneTwo)](#Board+areTheSame) ⇒ <code>Boolean</code>
    * [.cleanClusters()](#Board+cleanClusters)
    * [.cleanCountRunes()](#Board+cleanCountRunes)
    * [.comparisonType(coordRuneOne, coordRuneTwo)](#Board+comparisonType) ⇒ <code>Boolean</code>
    * [.deleteBoard()](#Board+deleteBoard)
    * [.deleteClusters()](#Board+deleteClusters) ⇒ [<code>Array.&lt;coordRune&gt;</code>](#coordRune)
    * [.drop()](#Board+drop) ⇒ [<code>Array.Array.&lt;coordRune&gt;</code>](#coordRune)
    * [.everyComparisonType(coordRune, ...coordRunes)](#Board+everyComparisonType) ⇒ <code>Boolean</code>
    * [.filterComparisonType(isFlag, coordRune, ...coordRunes)](#Board+filterComparisonType) ⇒ [<code>Array.&lt;coordRune&gt;</code>](#coordRune)
    * [.findAllClusters()](#Board+findAllClusters) ⇒ <code>Array.&lt;claster&gt;</code>
    * [.findClusters(coordRune)](#Board+findClusters) ⇒ <code>Array.&lt;claster&gt;</code>
    * [.findHorizontalClusters(i, j)](#Board+findHorizontalClusters) ⇒ <code>Array.&lt;claster&gt;</code>
    * [.findVerticalClusters(i, j)](#Board+findVerticalClusters) ⇒ <code>Array.&lt;claster&gt;</code>
    * [.findMoves()](#Board+findMoves) ⇒ [<code>Array.Array.&lt;coordRune&gt;</code>](#coordRune)
    * [.generation([isClusters], [minMoveCount])](#Board+generation) ⇒ [<code>Array.&lt;Rune&gt;</code>](#Rune)
    * [.getColumn(index)](#Board+getColumn) ⇒ <code>Array</code>
    * [.getRow(index)](#Board+getRow) ⇒ <code>Array</code>
    * [.isAdjacentRune(coordRuneOne, coordRuneTwo)](#Board+isAdjacentRune) ⇒ <code>Boolean</code>
    * [.isInRange(...coordRunes)](#Board+isInRange) ⇒ <code>Boolean</code>
    * [.isRuneInCluster(i, j)](#Board+isRuneInCluster) ⇒ <code>Boolean</code>
    * [.loadBoard(savedBoard)](#Board+loadBoard) ⇒ [<code>Array.&lt;Rune&gt;</code>](#Rune)
    * [.refill()](#Board+refill) ⇒ [<code>Array.&lt;coordAndTypeRune&gt;</code>](#coordAndTypeRune)
    * [.someComparisonType(coordRune, ...coordRunes)](#Board+someComparisonType) ⇒ <code>Boolean</code>
    * [.swap(coordRuneOne, coordRuneTwo)](#Board+swap) ⇒ [<code>Array.&lt;coordRune&gt;</code>](#coordRune)
    * [.swapRune(coordRuneOne, coordRuneTwo)](#Board+swapRune) ⇒ [<code>Array.&lt;coordRune&gt;</code>](#coordRune)
    * [.validatorSavedBoard(savedBoard)](#Board+validatorSavedBoard) ⇒ <code>Boolean</code>
    * ["onDeleteBoard"](#Board+event_onDeleteBoard)
    * ["onLoad"](#Board+event_onLoad)
    * ["preSwap"](#Board+event_preSwap)
    * ["onSwap"](#Board+event_onSwap)
    * ["onDrop"](#Board+event_onDrop)
    * ["onRefill"](#Board+event_onRefill)
    * ["onDeleteClusters"](#Board+event_onDeleteClusters)
    * ["onFindClusters"](#Board+event_onFindClusters)
    * ["onFindMoves"](#Board+event_onFindMoves)


<a name="new_Board_new"></a>

### new Board([rows], [columns], [maxTypeGenerateRunes])
Конструктор объекта поля (логика)


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [rows] | <code>Number</code> | <code>6</code> | Количество строк поля |
| [columns] | <code>Number</code> | <code>6</code> | Количество колонок поля |
| [maxTypeGenerateRunes] | <code>Number</code> | <code>5</code> | Количество типов генерируемых рун на поле (от 1 до maxTypeGenerateRunes) |


***
<a name="Board+rows"></a>

### board.rows : <code>Number</code>
Количество колонок поля

**Kind**: instance property of [<code>Board</code>](#Board)  

***
<a name="Board+columns"></a>

### board.columns : <code>Number</code>
Количество строк поля

**Kind**: instance property of [<code>Board</code>](#Board)  

***
<a name="Board+maxTypeGenerateRunes"></a>

### board.maxTypeGenerateRunes : <code>Number</code>
Количество типов генерируемых рун на поле

**Kind**: instance property of [<code>Board</code>](#Board)  

***
<a name="Board+board"></a>

### board.board : [<code>Array.&lt;Rune&gt;</code>](#Rune)
Поле (логика)

**Kind**: instance property of [<code>Board</code>](#Board)  

***
<a name="Board+clusters"></a>

### board.clusters : [<code>Array.&lt;cluster&gt;</code>](#cluster)
Массив линий

**Kind**: instance property of [<code>Board</code>](#Board)  

***
<a name="Board+countRunes"></a>

### board.countRunes : [<code>countRunes</code>](#countRunes)
Объект содержащий количество удаленных рун сортировка по типам руны

**Kind**: instance property of [<code>Board</code>](#Board)  

***
<a name="Board+addCountTypesRune"></a>

### board.addCountTypesRune(type) ⇒ [<code>countRunes</code>](#countRunes)
Добавляет в объект `countRunes` количество удаленных рун

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>countRunes</code>](#countRunes) - Объект содержащий количество удаленных рун сортировка по типам руны  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>Number</code> | Тип руны |

**Example**  
```js
Object = {  1: 15, // 15 рун 1 типа  3: 3   // 3 руны 3 типа }
```

***
<a name="Board+areTheSame"></a>

### board.areTheSame(coordRuneOne, coordRuneTwo) ⇒ <code>Boolean</code>
Проверяет совпадают ли координаты рун

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| coordRuneOne | [<code>coordRune</code>](#coordRune) | Координата первой руны |
| coordRuneTwo | [<code>coordRune</code>](#coordRune) | Координата второй руны |


***
<a name="Board+cleanClusters"></a>

### board.cleanClusters()
Очищает массив `clusters`

**Kind**: instance method of [<code>Board</code>](#Board)  

***
<a name="Board+cleanCountRunes"></a>

### board.cleanCountRunes()
Очищает объект `countRunes`

**Kind**: instance method of [<code>Board</code>](#Board)  

***
<a name="Board+comparisonType"></a>

### board.comparisonType(coordRuneOne, coordRuneTwo) ⇒ <code>Boolean</code>
Проверяет совпадают ли типы рун

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| coordRuneOne | [<code>coordRune</code>](#coordRune) | Координата первой руны |
| coordRuneTwo | [<code>coordRune</code>](#coordRune) | Координата второй руны |


***
<a name="Board+deleteBoard"></a>

### board.deleteBoard()
Очищает поле `board` и массив линий `clusters`**! ВАЖНО** не очищает количество удалленых рун `countRunes`

**Kind**: instance method of [<code>Board</code>](#Board)  
**Emits**: [<code>onDeleteClusters</code>](#Board+event_onDeleteClusters)  

***
<a name="Board+deleteClusters"></a>

### board.deleteClusters() ⇒ [<code>Array.&lt;coordRune&gt;</code>](#coordRune)
Удаляет руны входящие в линию, после чего очищает массив  `clusters`

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.&lt;coordRune&gt;</code>](#coordRune) - Координаты удаленных рун  
**Emits**: [<code>onDeleteClusters</code>](#Board+event_onDeleteClusters)  

***
<a name="Board+drop"></a>

### board.drop() ⇒ [<code>Array.Array.&lt;coordRune&gt;</code>](#coordRune)
Опускает руны на свободные места (все пустые руны поднимает наверх)**! ВАЖНО** второй элемент в паре всегда пустая руна `coordRunes[1]`

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.Array.&lt;coordRune&gt;</code>](#coordRune) - Массив пар координат обмененых рун  
**Emits**: [<code>onDrop</code>](#Board+event_onDrop)  
**Example**  
```js
coordRunes = [  [{i: 1, j: 3}, {i: 2, j: 3}],  [{i: 5, j: 2}, {i: 5, j: 3}]]
```

***
<a name="Board+everyComparisonType"></a>

### board.everyComparisonType(coordRune, ...coordRunes) ⇒ <code>Boolean</code>
Возвращает TRUE, если тип каждой руны в массиве совпадает с типом основной руны

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| coordRune | [<code>coordRune</code>](#coordRune) | Координата основной руны |
| ...coordRunes | [<code>coordRune</code>](#coordRune) | Координата проверямой руны |


***
<a name="Board+filterComparisonType"></a>

### board.filterComparisonType(isFlag, coordRune, ...coordRunes) ⇒ [<code>Array.&lt;coordRune&gt;</code>](#coordRune)
todo filterComparisonType**! ВАЖНО - ЭТО В РАЗРАБОТКЕ !**Возвращает массив пар координат рун совпадающие/не совпадающих с типом основной руны

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.&lt;coordRune&gt;</code>](#coordRune) - Массив пар координат совпадающих/не совпадающих рун  

| Param | Type | Description |
| --- | --- | --- |
| isFlag | <code>Boolean</code> | TRUE - вернет координаты рун совпадающие с типом основной руны                                   FALSE - вернет координаты рун НЕ совпадающие с типом основной руны |
| coordRune | [<code>coordRune</code>](#coordRune) | Координата основной руны |
| ...coordRunes | [<code>coordRune</code>](#coordRune) | Координата проверямой руны |


***
<a name="Board+findAllClusters"></a>

### board.findAllClusters() ⇒ <code>Array.&lt;claster&gt;</code>
Возвращает все вертикальные и горизонтальные линии поля

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.&lt;claster&gt;</code> - Массив линий (координаты рун)  
**Emits**: [<code>onFindClusters</code>](#Board+event_onFindClusters)  

***
<a name="Board+findClusters"></a>

### board.findClusters(coordRune) ⇒ <code>Array.&lt;claster&gt;</code>
Возвращает вертикальные и горизонтальные линии

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.&lt;claster&gt;</code> - Массив линий (координаты рун)  

| Param | Type | Description |
| --- | --- | --- |
| coordRune | [<code>coordRune</code>](#coordRune) | Координаты руны |


***
<a name="Board+findHorizontalClusters"></a>

### board.findHorizontalClusters(i, j) ⇒ <code>Array.&lt;claster&gt;</code>
Возвращает горизонтальные линии

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.&lt;claster&gt;</code> - Массив линий (координаты рун)  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Номер строки |
| j | <code>Number</code> | Номер столбца |


***
<a name="Board+findVerticalClusters"></a>

### board.findVerticalClusters(i, j) ⇒ <code>Array.&lt;claster&gt;</code>
Возвращает вертикальные линии

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.&lt;claster&gt;</code> - Массив линий (координаты рун)  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Номер строки |
| j | <code>Number</code> | Номер столбца |


***
<a name="Board+findMoves"></a>

### board.findMoves() ⇒ [<code>Array.Array.&lt;coordRune&gt;</code>](#coordRune)
todo findMoves**! ВАЖНО - ЭТО В РАЗРАБОТКЕ !**Возвращает массив возможных ходов1 - Первая руна2 - Вторая рунаx - Третяя рунаo - координата смещения третей руныПатерны:```  x     xx o 1 2 o x  x     x``````  xx o x  1  2x o x  x``````  x1 o 2  x``````  1x o x  2```

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.Array.&lt;coordRune&gt;</code>](#coordRune) - Массив пар координат рун для обмена  
**Emits**: [<code>onFindMoves</code>](#Board+event_onFindMoves)  

***
<a name="Board+generation"></a>

### board.generation([isClusters], [minMoveCount]) ⇒ [<code>Array.&lt;Rune&gt;</code>](#Rune)
Генерирует случайное поле

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.&lt;Rune&gt;</code>](#Rune) - Копия игрового поля `board`  
**Emits**: [<code>onLoad</code>](#Board+event_onLoad)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [isClusters] | <code>Boolean</code> | <code>false</code> | Установите TRUE - что бы были допустимы линии при генерации |
| [minMoveCount] | <code>Number</code> | <code>3</code> | Количество минимальныо возможных ходов (**при большом значении параметра возможен бесконечный цикл**) |


***
<a name="Board+getColumn"></a>

### board.getColumn(index) ⇒ <code>Array</code>
Возвращает колонку поля

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>Number</code> | Номер колонки |


***
<a name="Board+getRow"></a>

### board.getRow(index) ⇒ <code>Array</code>
Возвращает строку поля

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>Number</code> | Номер строки |


***
<a name="Board+isAdjacentRune"></a>

### board.isAdjacentRune(coordRuneOne, coordRuneTwo) ⇒ <code>Boolean</code>
Проверяет являются ли руны соседними по горизонтали и вертикалиПатерн:```    x  x 0 x    x```

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| coordRuneOne | [<code>coordRune</code>](#coordRune) | Координата первой руны |
| coordRuneTwo | [<code>coordRune</code>](#coordRune) | Координата второй руны |


***
<a name="Board+isInRange"></a>

### board.isInRange(...coordRunes) ⇒ <code>Boolean</code>
Проверяет входят ли координаты в границы поля

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Boolean</code> - TRUE  - в поле                  FALSE - за полем  

| Param | Type | Description |
| --- | --- | --- |
| ...coordRunes | [<code>coordRune</code>](#coordRune) | Координата руны |


***
<a name="Board+isRuneInCluster"></a>

### board.isRuneInCluster(i, j) ⇒ <code>Boolean</code>
Проверяет создает ли руна линию (проверяет по 2 руны сверху и слева)Патерн:```     x     x x x 0 ```

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Номер строки |
| j | <code>Number</code> | Номер столбца |


***
<a name="Board+loadBoard"></a>

### board.loadBoard(savedBoard) ⇒ [<code>Array.&lt;Rune&gt;</code>](#Rune)
Загружает сохраненное поле

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.&lt;Rune&gt;</code>](#Rune) - Копия игрового поля `board`  
**Emits**: [<code>onLoad</code>](#Board+event_onLoad)  

| Param | Type | Description |
| --- | --- | --- |
| savedBoard | <code>Array.Number</code> | сохраненное поле |


***
<a name="Board+refill"></a>

### board.refill() ⇒ [<code>Array.&lt;coordAndTypeRune&gt;</code>](#coordAndTypeRune)
Пополняет поле, заменет пустые руны случайными рунами в пределах от 1 до `maxTypeGenerateRunes`

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.&lt;coordAndTypeRune&gt;</code>](#coordAndTypeRune) - Координаты и тип новых рун  
**Emits**: [<code>onRefill</code>](#Board+event_onRefill)  

***
<a name="Board+someComparisonType"></a>

### board.someComparisonType(coordRune, ...coordRunes) ⇒ <code>Boolean</code>
Возвращает TRUE, если хотя бы один тип руны в массиве совпадает с типом основной руны

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| coordRune | [<code>coordRune</code>](#coordRune) | Координата основной руны |
| ...coordRunes | [<code>coordRune</code>](#coordRune) | Координата проверямой руны |


***
<a name="Board+swap"></a>

### board.swap(coordRuneOne, coordRuneTwo) ⇒ [<code>Array.&lt;coordRune&gt;</code>](#coordRune)
Меняет местами руны**! ВАЖНО** Используется только в пределах класса

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.&lt;coordRune&gt;</code>](#coordRune) - Координаты обмененых рун  
**Access**: protected  

| Param | Type | Description |
| --- | --- | --- |
| coordRuneOne | [<code>coordRune</code>](#coordRune) | Координата первой руны |
| coordRuneTwo | [<code>coordRune</code>](#coordRune) | Координата второй руны |


***
<a name="Board+swapRune"></a>

### board.swapRune(coordRuneOne, coordRuneTwo) ⇒ [<code>Array.&lt;coordRune&gt;</code>](#coordRune)
Меняет местами объекты руны**! ВАЖНО** Для использования в пределах класса есть метод `swap`

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.&lt;coordRune&gt;</code>](#coordRune) - Координаты обмененых рун  
**Emits**: [<code>preSwap</code>](#Board+event_preSwap), [<code>onSwap</code>](#Board+event_onSwap)  

| Param | Type | Description |
| --- | --- | --- |
| coordRuneOne | [<code>coordRune</code>](#coordRune) | Координата первой руны |
| coordRuneTwo | [<code>coordRune</code>](#coordRune) | Координата второй руны |


***
<a name="Board+validatorSavedBoard"></a>

### board.validatorSavedBoard(savedBoard) ⇒ <code>Boolean</code>
Проверяет сохраненное поле

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| savedBoard | <code>Array.Number</code> | сохраненное поле |


***
<a name="Board+event_onDeleteBoard"></a>

### "onDeleteBoard"
Вызывается после удалении поля

**Kind**: event emitted by [<code>Board</code>](#Board)  

***
<a name="Board+event_onLoad"></a>

### "onLoad"
Вызывается после загрузки поля

**Kind**: event emitted by [<code>Board</code>](#Board)  

***
<a name="Board+event_preSwap"></a>

### "preSwap"
Вызывается перед обменом рун

**Kind**: event emitted by [<code>Board</code>](#Board)  

***
<a name="Board+event_onSwap"></a>

### "onSwap"
Вызывается после обмена рун

**Kind**: event emitted by [<code>Board</code>](#Board)  

***
<a name="Board+event_onDrop"></a>

### "onDrop"
Вызывается после падения рун

**Kind**: event emitted by [<code>Board</code>](#Board)  

***
<a name="Board+event_onRefill"></a>

### "onRefill"
Вызывается после пополнения поля

**Kind**: event emitted by [<code>Board</code>](#Board)  

***
<a name="Board+event_onDeleteClusters"></a>

### "onDeleteClusters"
Вызывается после удаления всех линий

**Kind**: event emitted by [<code>Board</code>](#Board)  

***
<a name="Board+event_onFindClusters"></a>

### "onFindClusters"
Вызывается после нахождения линии(й)

**Kind**: event emitted by [<code>Board</code>](#Board)  

***
<a name="Board+event_onFindMoves"></a>

### "onFindMoves"
Вызывается после нахождения возможных ходов

**Kind**: event emitted by [<code>Board</code>](#Board)  

***
 })