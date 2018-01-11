<a name="Board"></a>

## Board
Логическое представление игрового поля (основная механика игры)

**Kind**: global class  

* [Board](#Board)
    * [new Board(runes, generationKey, [rows], [columns])](#new_Board_new)
    * [.runes](#Board+runes) : <code>Array.&lt;runes&gt;</code>
    * [.rows](#Board+rows) : <code>Number</code>
    * [.columns](#Board+columns) : <code>Number</code>
    * [.board](#Board+board) : <code>Array.Number</code>
    * [.activeRune](#Board+activeRune) : [<code>coord</code>](#coord)
    * [.clusters](#Board+clusters) : [<code>Array.&lt;cluster&gt;</code>](#cluster)
    * [.seedRandom](#Board+seedRandom) : <code>function</code>
    * [.signal](#Board+signal) : <code>Object</code>
    * [.loadBoard(savedBoard)](#Board+loadBoard) ⇒ <code>Array.Number</code>
    * [.isEqualCoords(coordOne, coordTwo)](#Board+isEqualCoords) ⇒ <code>Boolean</code>
    * [.pickActiveRune(coord)](#Board+pickActiveRune) ⇒ [<code>coord</code>](#coord)
    * [.isActiveRune()](#Board+isActiveRune) ⇒ <code>Boolean</code>
    * [.deActiveRune()](#Board+deActiveRune) ⇒ [<code>coord</code>](#coord)
    * [.isAdjacent(coordOne, coordTwo)](#Board+isAdjacent) ⇒ <code>Boolean</code>
    * [.swap(coordOne, coordTwo)](#Board+swap) ⇒ [<code>Array.&lt;coord&gt;</code>](#coord)
    * [.isInBoard(coordRunes)](#Board+isInBoard) ⇒ <code>Boolean</code>
    * [.isEqualType(coord, ...coords)](#Board+isEqualType) ⇒ <code>Boolean</code>
    * [.findHorizontalClusters(i, j)](#Board+findHorizontalClusters) ⇒ <code>Array.&lt;claster&gt;</code>
    * [.findVerticalClusters(i, j)](#Board+findVerticalClusters) ⇒ <code>Array.&lt;claster&gt;</code>
    * [.findClusters(coord)](#Board+findClusters) ⇒ <code>Array.&lt;claster&gt;</code>
    * [.deleteClusters()](#Board+deleteClusters) ⇒ [<code>Array.&lt;coord&gt;</code>](#coord)
    * [.drop()](#Board+drop) ⇒ [<code>Array.Array.&lt;coord&gt;</code>](#coord)
    * [.isClusters()](#Board+isClusters) ⇒ <code>Boolean</code>
    * [.findAllClusters()](#Board+findAllClusters) ⇒ <code>Array.&lt;claster&gt;</code>
    * [.refill()](#Board+refill) ⇒ <code>Array.&lt;coordAndType&gt;</code>
    * [.isInRegion(i, j, type)](#Board+isInRegion) ⇒ <code>Boolean</code>
    * [.isInLimit(Тип)](#Board+isInLimit) ⇒ <code>Boolean</code>
    * [.isInNewCluster(i, j, type)](#Board+isInNewCluster) ⇒ <code>Boolean</code>
    * [.generationRune()](#Board+generationRune) ⇒ <code>Number</code>
    * [.generationBoard()](#Board+generationBoard) ⇒ <code>Array</code>
    * [.findMoves()](#Board+findMoves) ⇒ <code>Array.Array.&lt;coordRune&gt;</code>


<a name="new_Board_new"></a>

### new Board(runes, generationKey, [rows], [columns])
Конструктор объекта поля


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| runes | [<code>Array.&lt;rune&gt;</code>](#rune) |  | Список генерируемых рун |
| generationKey | <code>String</code> |  | Ключ для генерации поля |
| [rows] | <code>Number</code> | <code>6</code> | Количество строк поля |
| [columns] | <code>Number</code> | <code>6</code> | Количество колонок поля |


***
<a name="Board+runes"></a>

### board.runes : <code>Array.&lt;runes&gt;</code>
Список генерируемых рун

**Kind**: instance property of [<code>Board</code>](#Board)  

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
<a name="Board+board"></a>

### board.board : <code>Array.Number</code>
Поле

**Kind**: instance property of [<code>Board</code>](#Board)  

***
<a name="Board+activeRune"></a>

### board.activeRune : [<code>coord</code>](#coord)
Координаты выбранной руны

**Kind**: instance property of [<code>Board</code>](#Board)  

***
<a name="Board+clusters"></a>

### board.clusters : [<code>Array.&lt;cluster&gt;</code>](#cluster)
Массив линий

**Kind**: instance property of [<code>Board</code>](#Board)  

***
<a name="Board+seedRandom"></a>

### board.seedRandom : <code>function</code>
Функция для генерации псевдослучайных чисел

**Kind**: instance property of [<code>Board</code>](#Board)  

***
<a name="Board+signal"></a>

### board.signal : <code>Object</code>
sadf

**Kind**: instance property of [<code>Board</code>](#Board)  

***
<a name="Board+loadBoard"></a>

### board.loadBoard(savedBoard) ⇒ <code>Array.Number</code>
Загружает сохраненное поле

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.Number</code> - Возвращает, игровое поле `this.board`  

| Param | Type | Description |
| --- | --- | --- |
| savedBoard | <code>Array.Number</code> | сохраненное поле |


***
<a name="Board+isEqualCoords"></a>

### board.isEqualCoords(coordOne, coordTwo) ⇒ <code>Boolean</code>
Выполняет сравнение между двумя координатами рун, чтобы определить, эквивалентны ли они.

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Boolean</code> - Возвращает, true если координаты эквивалентны, иначе false.  

| Param | Type | Description |
| --- | --- | --- |
| coordOne | [<code>coord</code>](#coord) | Координата первой руны |
| coordTwo | [<code>coord</code>](#coord) | Координата второй руны |


***
<a name="Board+pickActiveRune"></a>

### board.pickActiveRune(coord) ⇒ [<code>coord</code>](#coord)
Делает руну активной.

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>coord</code>](#coord) - Возвращает, координаты активной руны  

| Param | Type | Description |
| --- | --- | --- |
| coord | [<code>coord</code>](#coord) | Координата выбранной руны |


***
<a name="Board+isActiveRune"></a>

### board.isActiveRune() ⇒ <code>Boolean</code>
Проверяет есть ли активная руна

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Boolean</code> - Возвращает, true если есть активная руна, иначе false.  

***
<a name="Board+deActiveRune"></a>

### board.deActiveRune() ⇒ [<code>coord</code>](#coord)
Удаляет активную руну.

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>coord</code>](#coord) - Возвращает, координаты удаленной активной руны  

***
<a name="Board+isAdjacent"></a>

### board.isAdjacent(coordOne, coordTwo) ⇒ <code>Boolean</code>
Проверяет являются ли руны соседними по горизонтали или вертикалиПатерн:```    x  x 0 x    x```

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Boolean</code> - Возвращает, true если руны соседние по горизонтали или вертикали, иначе false.  

| Param | Type | Description |
| --- | --- | --- |
| coordOne | [<code>coord</code>](#coord) | Координата первой руны |
| coordTwo | [<code>coord</code>](#coord) | Координата второй руны |


***
<a name="Board+swap"></a>

### board.swap(coordOne, coordTwo) ⇒ [<code>Array.&lt;coord&gt;</code>](#coord)
Меняет местами руны

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.&lt;coord&gt;</code>](#coord) - Координаты обмененых рун  

| Param | Type | Description |
| --- | --- | --- |
| coordOne | [<code>coord</code>](#coord) | Координата первой руны |
| coordTwo | [<code>coord</code>](#coord) | Координата второй руны |


***
<a name="Board+isInBoard"></a>

### board.isInBoard(coordRunes) ⇒ <code>Boolean</code>
Проверяет входят ли координата руны в границы поля

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Boolean</code> - Возвращает true, если координата руны входит в границы поля, иначе false.  

| Param | Type | Description |
| --- | --- | --- |
| coordRunes | <code>Array</code> | Координаты рун |


***
<a name="Board+isEqualType"></a>

### board.isEqualType(coord, ...coords) ⇒ <code>Boolean</code>
Выполняет сравнение между типом основной руны и типом каждой руны в массиве, чтобы определить, эквивалентны ли они.

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Boolean</code> - Возвращает, true если тип каждой руны в массиве эквивалентен типу основной руны, иначе false.  

| Param | Type | Description |
| --- | --- | --- |
| coord | [<code>coord</code>](#coord) | Координата основной руны |
| ...coords | [<code>coord</code>](#coord) | Координаты проверямых рун |


***
<a name="Board+findHorizontalClusters"></a>

### board.findHorizontalClusters(i, j) ⇒ <code>Array.&lt;claster&gt;</code>
Проверяет по координате руны на наличие горизонтальных линий

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.&lt;claster&gt;</code> - Возвращает, массив координат рун (линии), иначе пустой массив.  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Номер строки |
| j | <code>Number</code> | Номер столбца |


***
<a name="Board+findVerticalClusters"></a>

### board.findVerticalClusters(i, j) ⇒ <code>Array.&lt;claster&gt;</code>
Проверяет по координате руны на наличие вертикальных линий

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.&lt;claster&gt;</code> - Возвращает, массив координат рун (линии), иначе пустой массив.  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Номер строки |
| j | <code>Number</code> | Номер столбца |


***
<a name="Board+findClusters"></a>

### board.findClusters(coord) ⇒ <code>Array.&lt;claster&gt;</code>
Проверяет по координате руны на наличие вертикальных и горизонтальных линий

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.&lt;claster&gt;</code> - Возвращает, массив координат рун (`this.clusters`).  

| Param | Type | Description |
| --- | --- | --- |
| coord | [<code>coord</code>](#coord) | Координаты руны |


***
<a name="Board+deleteClusters"></a>

### board.deleteClusters() ⇒ [<code>Array.&lt;coord&gt;</code>](#coord)
Разрушает руны (задает руне новый тип = -1) входящие в линию, количество разрушенных рун по типам добавляет в объект `destroyedRunes`,очищает массив `clusters`

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.&lt;coord&gt;</code>](#coord) - Возвращает, массив координат разрушенных рун  

***
<a name="Board+drop"></a>

### board.drop() ⇒ [<code>Array.Array.&lt;coord&gt;</code>](#coord)
Опускает руны на места разрушенных рун (все разрушенные руны поднимает наверх)**! ВАЖНО** второй элемент (`coordDropedRunes[1]`) в паре всегда разрушенная руна

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.Array.&lt;coord&gt;</code>](#coord) - Возвращает, массив пар координат обмененых рун  
**Example**  
```js
Array = [  [{i: 1, j: 3}, {i: 2, j: 3}],  [{i: 5, j: 2}, {i: 5, j: 3}]]
```

***
<a name="Board+isClusters"></a>

### board.isClusters() ⇒ <code>Boolean</code>
Проверяет есть ли линии

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Boolean</code> - Возвращает, true если есть линии, иначе false.  

***
<a name="Board+findAllClusters"></a>

### board.findAllClusters() ⇒ <code>Array.&lt;claster&gt;</code>
Проверяет поле на наличие вертикальных и горизонтальных линий

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.&lt;claster&gt;</code> - Возвращает, массив координат рун `this.clusters`, иначе пустой массив.  

***
<a name="Board+refill"></a>

### board.refill() ⇒ <code>Array.&lt;coordAndType&gt;</code>
TODO что если нет возможных ходов ?Пополняет поле, заменет пустые руны случайными рунами с учетом их шанса и региона

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.&lt;coordAndType&gt;</code> - Возвращает, массив координаты и тип новых рун  

***
<a name="Board+isInRegion"></a>

### board.isInRegion(i, j, type) ⇒ <code>Boolean</code>
Проверяет имеет ли возможность руна данного типа входить в данный регион

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Boolean</code> - Возвращает, true если руне можно входить в регион, иначе false.  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Номер строки |
| j | <code>Number</code> | Номер столбца |
| type | <code>Number</code> | Тип руны |


***
<a name="Board+isInLimit"></a>

### board.isInLimit(Тип) ⇒ <code>Boolean</code>
Проверяет не привышает ли руна данного типа лимиты (% от общего числа рун)

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Boolean</code> - Возвращает, true если руна не привышает лимит, иначе false.  

| Param | Type | Description |
| --- | --- | --- |
| Тип | <code>Number</code> | руны |


***
<a name="Board+isInNewCluster"></a>

### board.isInNewCluster(i, j, type) ⇒ <code>Boolean</code>
Проверяет создает ли руна линию (проверяет по 2 руны сверху и слева)Патерн:```     x     x x x 0 ```

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Boolean</code> - Возвращает true, если руна создает линию, иначе false.  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Номер строки |
| j | <code>Number</code> | Номер столбца |
| type | <code>Number</code> | Тип руны |


***
<a name="Board+generationRune"></a>

### board.generationRune() ⇒ <code>Number</code>
Генерирует случайное целое число в диапозоне [0, `this.runes.length`]

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Number</code> - Возвращает случайное целое число  

***
<a name="Board+generationBoard"></a>

### board.generationBoard() ⇒ <code>Array</code>
Генерирует случайное игровое поле

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array</code> - Возвращает, массив `this.board`  

***
<a name="Board+findMoves"></a>

### board.findMoves() ⇒ <code>Array.Array.&lt;coordRune&gt;</code>
TODO **! ВАЖНО - ЭТО В РАЗРАБОТКЕ !, не оптимально !!!**Возвращает массив возможных ходов1 - Первая руна2 - Вторая рунаx - Третяя рунаo - координата смещения третей руныПатерны:```  x     xx o 1 2 o x  x     x``````  xx o x  1  2x o x  x``````  x1 o 2  x``````  1x o x  2```

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.Array.&lt;coordRune&gt;</code> - Массив пар координат рун для обмена  

***
