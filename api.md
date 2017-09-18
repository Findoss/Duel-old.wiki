## Classes

<dl>
<dt><a href="#Board">Board</a></dt>
<dd><p>Логическое представление игрового поля</p>
</dd>
<dt><a href="#Queue">Queue</a></dt>
<dd><p>Очередь команд/анимаци
<strong> ! ВАЖНО </strong> функции могут вставать в очередь в блокирущем режиме только если возвращают <code>Phaser.Tween</code> или <code>Phaser.Animation</code> или вызывают событие <code>onComplete</code> (<code>Phaser.Signal</code>)</p>
</dd>
<dt><a href="#Rune">Rune</a></dt>
<dd><p>Типы рун
0 - пустая (удаленная) руна
1 - атакующая руна
2 - лечащая руна
3 - руна магии 1
4 - руна магии 2
5 - руна магии 3
6 - радужная руна</p>
</dd>
<dt><a href="#View">View</a></dt>
<dd><p>Визуальное представление игрового поля</p>
<table>
<thead>
<tr>
<th style="text-align:left">Префикс методов</th>
<th style="text-align:left">Назначение</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align:left">init</td>
<td style="text-align:left">создают объкты</td>
</tr>
<tr>
<td style="text-align:left">render</td>
<td style="text-align:left">отрисовывают объкты</td>
</tr>
<tr>
<td style="text-align:left">clean</td>
<td style="text-align:left">стирают объкты</td>
</tr>
</tbody>
</table>
<p><strong>Easing</strong>
Back
Bounce
Circular
Cubic
Elastic
Exponential
Linear
Quadratic
Quartic
Quintic
Sinusoidal</p>
<p><a href="http://easings.net/ru#easeOutBounce">| Шпаргалка по функциям плавности анимации </a></p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#countRunes">countRunes</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#coordAndTypeRune">coordAndTypeRune</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#coordRune">coordRune</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#cluster">cluster</a> : <code>Array.coordRune</code></dt>
<dd></dd>
</dl>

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

<a name="Board+rows"></a>

### board.rows : <code>Number</code>
Количество колонок поля

**Kind**: instance property of [<code>Board</code>](#Board)  
<a name="Board+columns"></a>

### board.columns : <code>Number</code>
Количество строк поля

**Kind**: instance property of [<code>Board</code>](#Board)  
<a name="Board+maxTypeGenerateRunes"></a>

### board.maxTypeGenerateRunes : <code>Number</code>
Количество типов генерируемых рун на поле

**Kind**: instance property of [<code>Board</code>](#Board)  
<a name="Board+board"></a>

### board.board : [<code>Array.&lt;Rune&gt;</code>](#Rune)
Поле (логика)

**Kind**: instance property of [<code>Board</code>](#Board)  
<a name="Board+clusters"></a>

### board.clusters : [<code>Array.&lt;cluster&gt;</code>](#cluster)
Массив линий

**Kind**: instance property of [<code>Board</code>](#Board)  
<a name="Board+countRunes"></a>

### board.countRunes : [<code>countRunes</code>](#countRunes)
Объект содержащий количество удаленных рун сортировка по типам руны

**Kind**: instance property of [<code>Board</code>](#Board)  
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
<a name="Board+areTheSame"></a>

### board.areTheSame(coordRuneOne, coordRuneTwo) ⇒ <code>Boolean</code>
Проверяет совпадают ли координаты рун

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| coordRuneOne | [<code>coordRune</code>](#coordRune) | Координата первой руны |
| coordRuneTwo | [<code>coordRune</code>](#coordRune) | Координата второй руны |

<a name="Board+cleanClusters"></a>

### board.cleanClusters()
Очищает массив `clusters`

**Kind**: instance method of [<code>Board</code>](#Board)  
<a name="Board+cleanCountRunes"></a>

### board.cleanCountRunes()
Очищает объект `countRunes`

**Kind**: instance method of [<code>Board</code>](#Board)  
<a name="Board+comparisonType"></a>

### board.comparisonType(coordRuneOne, coordRuneTwo) ⇒ <code>Boolean</code>
Проверяет совпадают ли типы рун

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| coordRuneOne | [<code>coordRune</code>](#coordRune) | Координата первой руны |
| coordRuneTwo | [<code>coordRune</code>](#coordRune) | Координата второй руны |

<a name="Board+deleteBoard"></a>

### board.deleteBoard()
Очищает поле `board` и массив линий `clusters`**! ВАЖНО** не очищает количество удалленых рун `countRunes`

**Kind**: instance method of [<code>Board</code>](#Board)  
**Emits**: [<code>onDeleteClusters</code>](#Board+event_onDeleteClusters)  
<a name="Board+deleteClusters"></a>

### board.deleteClusters() ⇒ [<code>Array.&lt;coordRune&gt;</code>](#coordRune)
Удаляет руны входящие в линию, после чего очищает массив  `clusters`

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.&lt;coordRune&gt;</code>](#coordRune) - Координаты удаленных рун  
**Emits**: [<code>onDeleteClusters</code>](#Board+event_onDeleteClusters)  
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
<a name="Board+everyComparisonType"></a>

### board.everyComparisonType(coordRune, ...coordRunes) ⇒ <code>Boolean</code>
Возвращает TRUE, если тип каждой руны в массиве совпадает с типом основной руны

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| coordRune | [<code>coordRune</code>](#coordRune) | Координата основной руны |
| ...coordRunes | [<code>coordRune</code>](#coordRune) | Координата проверямой руны |

<a name="Board+filterComparisonType"></a>

### board.filterComparisonType(isFlag, coordRune, ...coordRunes) ⇒ [<code>Array.&lt;coordRune&gt;</code>](#coordRune)
**! ВАЖНО - ЭТО В РАЗРАБОТКЕ !**Возвращает массив пар координат рун совпадающие/не совпадающих с типом основной руны

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.&lt;coordRune&gt;</code>](#coordRune) - Массив пар координат совпадающих/не совпадающих рун  

| Param | Type | Description |
| --- | --- | --- |
| isFlag | <code>Boolean</code> | TRUE - вернет координаты рун совпадающие с типом основной руны                                   FALSE - вернет координаты рун НЕ совпадающие с типом основной руны |
| coordRune | [<code>coordRune</code>](#coordRune) | Координата основной руны |
| ...coordRunes | [<code>coordRune</code>](#coordRune) | Координата проверямой руны |

<a name="Board+findAllClusters"></a>

### board.findAllClusters() ⇒ <code>Array.&lt;claster&gt;</code>
Возвращает все вертикальные и горизонтальные линии поля

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.&lt;claster&gt;</code> - Массив линий (координаты рун)  
**Emits**: [<code>onFindClusters</code>](#Board+event_onFindClusters)  
<a name="Board+findClusters"></a>

### board.findClusters(coordRune) ⇒ <code>Array.&lt;claster&gt;</code>
Возвращает вертикальные и горизонтальные линии

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.&lt;claster&gt;</code> - Массив линий (координаты рун)  

| Param | Type | Description |
| --- | --- | --- |
| coordRune | [<code>coordRune</code>](#coordRune) | Координаты руны |

<a name="Board+findHorizontalClusters"></a>

### board.findHorizontalClusters(i, j) ⇒ <code>Array.&lt;claster&gt;</code>
Возвращает горизонтальные линии

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.&lt;claster&gt;</code> - Массив линий (координаты рун)  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Номер строки |
| j | <code>Number</code> | Номер столбца |

<a name="Board+findVerticalClusters"></a>

### board.findVerticalClusters(i, j) ⇒ <code>Array.&lt;claster&gt;</code>
Возвращает вертикальные линии

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Array.&lt;claster&gt;</code> - Массив линий (координаты рун)  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Номер строки |
| j | <code>Number</code> | Номер столбца |

<a name="Board+findMoves"></a>

### board.findMoves() ⇒ [<code>Array.Array.&lt;coordRune&gt;</code>](#coordRune)
**! ВАЖНО - ЭТО В РАЗРАБОТКЕ !**Возвращает массив возможных ходов1 - Первая руна2 - Вторая рунаx - Третяя рунаo - координата смещения третей руныПатерны:```  x     xx o 1 2 o x  x     x``````  xx o x  1  2x o x  x``````  x1 o 2  x``````  1x o x  2```

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.Array.&lt;coordRune&gt;</code>](#coordRune) - Массив пар координат рун для обмена  
**Emits**: [<code>onFindMoves</code>](#Board+event_onFindMoves)  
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

<a name="Board+getColumn"></a>

### board.getColumn(index) ⇒ <code>Array</code>
Возвращает колонку поля

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>Number</code> | Номер колонки |

<a name="Board+getRow"></a>

### board.getRow(index) ⇒ <code>Array</code>
Возвращает строку поля

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| index | <code>Number</code> | Номер строки |

<a name="Board+isAdjacentRune"></a>

### board.isAdjacentRune(coordRuneOne, coordRuneTwo) ⇒ <code>Boolean</code>
Проверяет являются ли руны соседними по горизонтали и вертикалиПатерн:```    x  x 0 x    x```

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| coordRuneOne | [<code>coordRune</code>](#coordRune) | Координата первой руны |
| coordRuneTwo | [<code>coordRune</code>](#coordRune) | Координата второй руны |

<a name="Board+isInRange"></a>

### board.isInRange(...coordRunes) ⇒ <code>Boolean</code>
Проверяет входят ли координаты в границы поля

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: <code>Boolean</code> - TRUE  - в поле                  FALSE - за полем  

| Param | Type | Description |
| --- | --- | --- |
| ...coordRunes | [<code>coordRune</code>](#coordRune) | Координата руны |

<a name="Board+isRuneInCluster"></a>

### board.isRuneInCluster(i, j) ⇒ <code>Boolean</code>
Проверяет создает ли руна линию (проверяет по 2 руны сверху и слева)Патерн:```     x     x x x 0 ```

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Номер строки |
| j | <code>Number</code> | Номер столбца |

<a name="Board+loadBoard"></a>

### board.loadBoard(savedBoard) ⇒ [<code>Array.&lt;Rune&gt;</code>](#Rune)
Загружает сохраненное поле

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.&lt;Rune&gt;</code>](#Rune) - Копия игрового поля `board`  
**Emits**: [<code>onLoad</code>](#Board+event_onLoad)  

| Param | Type | Description |
| --- | --- | --- |
| savedBoard | <code>Array.Number</code> | сохраненное поле |

<a name="Board+refill"></a>

### board.refill() ⇒ [<code>Array.&lt;coordAndTypeRune&gt;</code>](#coordAndTypeRune)
Пополняет поле, заменет пустые руны случайными рунами в пределах от 1 до `maxTypeGenerateRunes`

**Kind**: instance method of [<code>Board</code>](#Board)  
**Returns**: [<code>Array.&lt;coordAndTypeRune&gt;</code>](#coordAndTypeRune) - Координаты и тип новых рун  
**Emits**: [<code>onRefill</code>](#Board+event_onRefill)  
<a name="Board+someComparisonType"></a>

### board.someComparisonType(coordRune, ...coordRunes) ⇒ <code>Boolean</code>
Возвращает TRUE, если хотя бы один тип руны в массиве совпадает с типом основной руны

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| coordRune | [<code>coordRune</code>](#coordRune) | Координата основной руны |
| ...coordRunes | [<code>coordRune</code>](#coordRune) | Координата проверямой руны |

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

<a name="Board+validatorSavedBoard"></a>

### board.validatorSavedBoard(savedBoard) ⇒ <code>Boolean</code>
Проверяет сохраненное поле

**Kind**: instance method of [<code>Board</code>](#Board)  

| Param | Type | Description |
| --- | --- | --- |
| savedBoard | <code>Array.Number</code> | сохраненное поле |

<a name="Board+event_onDeleteBoard"></a>

### "onDeleteBoard"
Вызывается после удалении поля

**Kind**: event emitted by [<code>Board</code>](#Board)  
<a name="Board+event_onLoad"></a>

### "onLoad"
Вызывается после загрузки поля

**Kind**: event emitted by [<code>Board</code>](#Board)  
<a name="Board+event_preSwap"></a>

### "preSwap"
Вызывается перед обменом рун

**Kind**: event emitted by [<code>Board</code>](#Board)  
<a name="Board+event_onSwap"></a>

### "onSwap"
Вызывается после обмена рун

**Kind**: event emitted by [<code>Board</code>](#Board)  
<a name="Board+event_onDrop"></a>

### "onDrop"
Вызывается после падения рун

**Kind**: event emitted by [<code>Board</code>](#Board)  
<a name="Board+event_onRefill"></a>

### "onRefill"
Вызывается после пополнения поля

**Kind**: event emitted by [<code>Board</code>](#Board)  
<a name="Board+event_onDeleteClusters"></a>

### "onDeleteClusters"
Вызывается после удаления всех линий

**Kind**: event emitted by [<code>Board</code>](#Board)  
<a name="Board+event_onFindClusters"></a>

### "onFindClusters"
Вызывается после нахождения линии(й)

**Kind**: event emitted by [<code>Board</code>](#Board)  
<a name="Board+event_onFindMoves"></a>

### "onFindMoves"
Вызывается после нахождения возможных ходов

**Kind**: event emitted by [<code>Board</code>](#Board)  
<a name="Queue"></a>

## Queue
Очередь команд/анимаци** ! ВАЖНО ** функции могут вставать в очередь в блокирущем режиме только если возвращают `Phaser.Tween` или `Phaser.Animation` или вызывают событие `onComplete` (`Phaser.Signal`)

**Kind**: global class  
**Emits**: <code>event:Queue</code>  

* [Queue](#Queue)
    * [.isRender](#Queue+isRender) : <code>Boolean</code>
    * [.queue](#Queue+queue) : <code>Array</code>
    * [.add(context, command, isBlocking, ...args)](#Queue+add)
    * [.play()](#Queue+play)
    * ["onPlay"](#Queue+event_onPlay)
    * ["onAdd"](#Queue+event_onAdd)

<a name="Queue+isRender"></a>

### queue.isRender : <code>Boolean</code>
Состояние очередиTRUE  - исполение команд/анимацийFALSE - ожидание команд/анимаций

**Kind**: instance property of [<code>Queue</code>](#Queue)  
**Default**: <code>false</code>  
<a name="Queue+queue"></a>

### queue.queue : <code>Array</code>
Очередь

**Kind**: instance property of [<code>Queue</code>](#Queue)  
<a name="Queue+add"></a>

### queue.add(context, command, isBlocking, ...args)
Добавляет анимацию в очередь и вызывает функцию (`play()`)

**Kind**: instance method of [<code>Queue</code>](#Queue)  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>Object</code> | Контекст в котором будет исполняться анимация/команда |
| command | <code>String</code> | Название команды/анимации |
| isBlocking | <code>Boolean</code> | TRUE - блокирущий режим                             FALSE - НЕ блокирущий режим |
| ...args | <code>\*</code> | Параметры команды/анимации |

<a name="Queue+play"></a>

### queue.play()
Воспроизведение команды/анимации из очереди (рекурсия)

**Kind**: instance method of [<code>Queue</code>](#Queue)  
<a name="Queue+event_onPlay"></a>

### "onPlay"
Вызывается после запуска проигрывания очередной команды/анимации

**Kind**: event emitted by [<code>Queue</code>](#Queue)  
<a name="Queue+event_onAdd"></a>

### "onAdd"
Вызывается после добаления команды/анимации в очередь

**Kind**: event emitted by [<code>Queue</code>](#Queue)  
<a name="Rune"></a>

## Rune
Типы рун0 - пустая (удаленная) руна1 - атакующая руна2 - лечащая руна3 - руна магии 14 - руна магии 25 - руна магии 36 - радужная руна

**Kind**: global class  

* [Rune](#Rune)
    * [new Rune(type)](#new_Rune_new)
    * [.type](#Rune+type) : <code>Number</code>
    * [.oldType](#Rune+oldType) : <code>Number</code>
    * [.newRandomType(maxCountType)](#Rune+newRandomType) ⇒ <code>Number</code>
    * [.newType(type)](#Rune+newType)

<a name="new_Rune_new"></a>

### new Rune(type)
Конструктор объекта руна


| Param | Type |
| --- | --- |
| type | <code>Number</code> | 

<a name="Rune+type"></a>

### rune.type : <code>Number</code>
Тип руны

**Kind**: instance property of [<code>Rune</code>](#Rune)  
<a name="Rune+oldType"></a>

### rune.oldType : <code>Number</code>
Предыдущий тип руны

**Kind**: instance property of [<code>Rune</code>](#Rune)  
<a name="Rune+newRandomType"></a>

### rune.newRandomType(maxCountType) ⇒ <code>Number</code>
Устанавливает случайный новый тип руны (от 1 до `maxCountType`)

**Kind**: instance method of [<code>Rune</code>](#Rune)  
**Returns**: <code>Number</code> - Тип руны  

| Param | Type | Description |
| --- | --- | --- |
| maxCountType | <code>Number</code> | Максимальный допустимый тип руны |

<a name="Rune+newType"></a>

### rune.newType(type)
Текущее значение сохраняет в `oldType` и устанавливает новый тип руны

**Kind**: instance method of [<code>Rune</code>](#Rune)  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>Number</code> | Тип руны |

<a name="View"></a>

## View
Визуальное представление игрового поляПрефикс методов | Назначение:---------------|:--------------------init            | создают объктыrender          | отрисовывают объктыclean           | стирают объкты**Easing**BackBounceCircularCubicElasticExponentialLinearQuadraticQuarticQuinticSinusoidal[| Шпаргалка по функциям плавности анимации ](http://easings.net/ru#easeOutBounce)

**Kind**: global class  
**Emits**: <code>event:View</code>  

* [View](#View)
    * [new View(game, configSpriteRune, [marginRune], [marginBoardX], [marginBoardY])](#new_View_new)
    * [.linkGame](#View+linkGame) : <code>Phaser.State</code>
    * [.multiplierSpeedAnimation](#View+multiplierSpeedAnimation) : <code>Number</code>
    * [.board](#View+board) : <code>Array.&lt;rune&gt;</code>
    * [.tweensSuggestion](#View+tweensSuggestion) : <code>Array.&lt;Phaser.Tween&gt;</code>
    * [.groupBoard](#View+groupBoard) : <code>Phaser.Group</code>
    * [.groupSuggestion](#View+groupSuggestion) : <code>Phaser.Group</code>
    * [.marginRune](#View+marginRune) : <code>Number</code>
    * [.marginBoardX](#View+marginBoardX) : <code>Number</code>
    * [.marginBoardY](#View+marginBoardY) : <code>Number</code>
    * [.configSpriteRune](#View+configSpriteRune) : <code>json</code>
    * [.blockRunes()](#View+blockRunes)
    * [.cleanRunes(coordRunes)](#View+cleanRunes)
    * [.cleanSuggestion()](#View+cleanSuggestion)
    * [.getIndexs(rune)](#View+getIndexs) ⇒ [<code>coordRune</code>](#coordRune)
    * [.initRune(i, j, type)](#View+initRune) ⇒ <code>Phaser.Sprite</code>
    * [.posXRune(j)](#View+posXRune) ⇒ <code>Number</code>
    * [.posYRune(i)](#View+posYRune) ⇒ <code>Number</code>
    * [.renderAllSuggestion(coordRunes, configSuggestionSprite)](#View+renderAllSuggestion) ⇒ <code>Phaser.Tween</code>
    * [.renderBoard(board)](#View+renderBoard) ⇒ <code>Phaser.Tween</code>
    * [.renderDeleteBoard()](#View+renderDeleteBoard)
    * [.renderDeleteRunes(coordRunes)](#View+renderDeleteRunes) ⇒ <code>Phaser.Tween</code>
    * [.renderDrop(coordRunes)](#View+renderDrop) ⇒ <code>Phaser.Tween</code>
    * [.renderRefull(coordRunes)](#View+renderRefull) ⇒ <code>Phaser.Tween</code>
    * [.renderRunes(runes, [speedAnimation], [delayAnimation], [autoStart])](#View+renderRunes) ⇒ <code>Phaser.Tween</code>
    * [.renderSuggestion(coordRuneOne, coordRuneTwo, configSuggestionSprite, [delayShow])](#View+renderSuggestion) ⇒ <code>Phaser.Tween</code>
    * [.renderSwap(coordRuneOne, coordRuneTwo, [speedAnimation], [delayAnimation])](#View+renderSwap) ⇒ <code>Phaser.Tween</code>
    * [.swap(coordRuneOne, coordRuneTwo)](#View+swap)
    * [.unBlockRunes()](#View+unBlockRunes)

<a name="new_View_new"></a>

### new View(game, configSpriteRune, [marginRune], [marginBoardX], [marginBoardY])
Конструктор объекта поля (визуальное)


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| game | <code>Phaser.State</code> |  | Ссылка на игровую сцену |
| configSpriteRune | <code>Config.Sprite</code> |  | Конфигурация спрайта-руны |
| [marginRune] | <code>Number</code> | <code>10</code> | Отступ между рунами |
| [marginBoardX] | <code>Number</code> | <code>100</code> | Отступ от края экрана по оси Х |
| [marginBoardY] | <code>Number</code> | <code>100</code> | Отступ от края экрана по оси Y |

<a name="View+linkGame"></a>

### view.linkGame : <code>Phaser.State</code>
Ссылка на игровую сцену

**Kind**: instance property of [<code>View</code>](#View)  
<a name="View+multiplierSpeedAnimation"></a>

### view.multiplierSpeedAnimation : <code>Number</code>
Множитель скорости анимации

**Kind**: instance property of [<code>View</code>](#View)  
**Default**: <code>1</code>  
<a name="View+board"></a>

### view.board : <code>Array.&lt;rune&gt;</code>
Игровое поле спрайтов-рун

**Kind**: instance property of [<code>View</code>](#View)  
<a name="View+tweensSuggestion"></a>

### view.tweensSuggestion : <code>Array.&lt;Phaser.Tween&gt;</code>
Массив анимаций-подсказок

**Kind**: instance property of [<code>View</code>](#View)  
<a name="View+groupBoard"></a>

### view.groupBoard : <code>Phaser.Group</code>
Группа спрайтов-рун

**Kind**: instance property of [<code>View</code>](#View)  
<a name="View+groupSuggestion"></a>

### view.groupSuggestion : <code>Phaser.Group</code>
Группа спрайтов-подсказок

**Kind**: instance property of [<code>View</code>](#View)  
<a name="View+marginRune"></a>

### view.marginRune : <code>Number</code>
Отступ между рунами

**Kind**: instance property of [<code>View</code>](#View)  
**Default**: <code>10</code>  
<a name="View+marginBoardX"></a>

### view.marginBoardX : <code>Number</code>
Отступ от края экрана по оси Х

**Kind**: instance property of [<code>View</code>](#View)  
**Default**: <code>100</code>  
<a name="View+marginBoardY"></a>

### view.marginBoardY : <code>Number</code>
Отступ от края экрана по оси Y

**Kind**: instance property of [<code>View</code>](#View)  
**Default**: <code>100</code>  
<a name="View+configSpriteRune"></a>

### view.configSpriteRune : <code>json</code>
Конфигурация спрайта-руны

**Kind**: instance property of [<code>View</code>](#View)  
<a name="View+blockRunes"></a>

### view.blockRunes()
Блокирует взаимодействие с рунами (`groupBoard`)

**Kind**: instance method of [<code>View</code>](#View)  
<a name="View+cleanRunes"></a>

### view.cleanRunes(coordRunes)
Удаляет спрайт-руны `board.rune`

**Kind**: instance method of [<code>View</code>](#View)  

| Param | Type | Description |
| --- | --- | --- |
| coordRunes | [<code>Array.&lt;coordRune&gt;</code>](#coordRune) | Координаты рун |

<a name="View+cleanSuggestion"></a>

### view.cleanSuggestion()
Останавливает все анимации подсказок (`tweensSuggestion`) и удаляет объкты (`groupSuggestion`)

**Kind**: instance method of [<code>View</code>](#View)  
<a name="View+getIndexs"></a>

### view.getIndexs(rune) ⇒ [<code>coordRune</code>](#coordRune)
Возвращает координаты руны в массиве

**Kind**: instance method of [<code>View</code>](#View)  

| Param | Type | Description |
| --- | --- | --- |
| rune | <code>Phaser.Sprite</code> | Спрайт-руны |

<a name="View+initRune"></a>

### view.initRune(i, j, type) ⇒ <code>Phaser.Sprite</code>
Создает спрайт-руны**! ВАЖНО** Предварительно в разделе `create` надо загрузить (`this.game.load`) спрайт**! ВАЖНО** Используется только в пределах класса

**Kind**: instance method of [<code>View</code>](#View)  
**Returns**: <code>Phaser.Sprite</code> - Спрайт-руны  
**Access**: protected  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Номер строки |
| j | <code>Number</code> | Номер колонки |
| type | <code>Number</code> | Тип руны |

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>Number</code> | <code>posXRune(j)</code> | Координата по Х |
| y | <code>Number</code> | <code>posYRune(i)*-1</code> | Координата по Y |
| inputEnabled | <code>Boolean</code> | <code>false</code> | Доступность для взаимодействия |
| anchor | <code>Phaser.Point</code> | <code>0.5(середина)</code> | Точка вращения |
| width | <code>Number</code> | <code>configSpriteRune.size.width</code> | Ширина |
| height | <code>Number</code> | <code>configSpriteRune.size.width</code> | Высота |
| animations | <code>Phaser.Animation</code> | <code>configSpriteRune.animations</code> | Анимации |
| events | <code>Phaser.Event</code> | <code>configSpriteRune.events</code> | События |

<a name="View+posXRune"></a>

### view.posXRune(j) ⇒ <code>Number</code>
Возвращает координату руны по оси X (горизонт)FORMULA `j * (this.configSpriteRune.size.width + this.marginRune) + this.marginBoardX`

**Kind**: instance method of [<code>View</code>](#View)  

| Param | Type | Description |
| --- | --- | --- |
| j | <code>Number</code> | Номер колонки |

<a name="View+posYRune"></a>

### view.posYRune(i) ⇒ <code>Number</code>
Возвращает координату руны по оси Y (вертикаль)FORMULA `i * (this.configSpriteRune.size.height + this.marginRune) + this.marginBoardY`

**Kind**: instance method of [<code>View</code>](#View)  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Номер строки |

<a name="View+renderAllSuggestion"></a>

### view.renderAllSuggestion(coordRunes, configSuggestionSprite) ⇒ <code>Phaser.Tween</code>
Отрисовывает все подсказки для возможных ходов

**Kind**: instance method of [<code>View</code>](#View)  
**Returns**: <code>Phaser.Tween</code> - Анимация подсказки  

| Param | Type | Description |
| --- | --- | --- |
| coordRunes | [<code>Array.Array.&lt;coordAndTypeRune&gt;</code>](#coordAndTypeRune) | Массив пар координат рун |
| configSuggestionSprite | <code>Config.Sprite</code> | Конфигурация спрайта |

<a name="View+renderBoard"></a>

### view.renderBoard(board) ⇒ <code>Phaser.Tween</code>
Отрисовывает игровое поле, после чего делает все руны (`groupBoard`) доступными для взаимодействияFORMULA `delay = (80 * (board.length - i + 1)) + j * -10)`

**Kind**: instance method of [<code>View</code>](#View)  
**Returns**: <code>Phaser.Tween</code> - Последняя анимация функции  

| Param | Type | Description |
| --- | --- | --- |
| board | <code>Array.Array.Number</code> | Игровое поле |

<a name="View+renderDeleteBoard"></a>

### view.renderDeleteBoard()
Отрисовывает удаление игрового поля (`groupBoard`) и удаляет массив `board` и вподсказки `cleanSuggestion()`

**Kind**: instance method of [<code>View</code>](#View)  
**Todo**

- [ ] доделать анимацию

<a name="View+renderDeleteRunes"></a>

### view.renderDeleteRunes(coordRunes) ⇒ <code>Phaser.Tween</code>
Отрисовывает удаление рун

**Kind**: instance method of [<code>View</code>](#View)  
**Returns**: <code>Phaser.Tween</code> - Анимация удаления  
**Todo**

- [ ] доделать анимацию (вынести за перелы цикла)


| Param | Type | Description |
| --- | --- | --- |
| coordRunes | <code>Array.coordRune</code> | Координаты рун |

<a name="View+renderDrop"></a>

### view.renderDrop(coordRunes) ⇒ <code>Phaser.Tween</code>
Отрисовывает падение рун

**Kind**: instance method of [<code>View</code>](#View)  
**Returns**: <code>Phaser.Tween</code> - Последняя анимация падения  

| Param | Type | Description |
| --- | --- | --- |
| coordRunes | [<code>Array.&lt;coordRune&gt;</code>](#coordRune) | Координаты рун |

<a name="View+renderRefull"></a>

### view.renderRefull(coordRunes) ⇒ <code>Phaser.Tween</code>
Отрисовывает пополнение поля

**Kind**: instance method of [<code>View</code>](#View)  
**Returns**: <code>Phaser.Tween</code> - Анимация пополнения  

| Param | Type | Description |
| --- | --- | --- |
| coordRunes | [<code>Array.&lt;coordRune&gt;</code>](#coordRune) | Координаты рун |

<a name="View+renderRunes"></a>

### view.renderRunes(runes, [speedAnimation], [delayAnimation], [autoStart]) ⇒ <code>Phaser.Tween</code>
Отрисовывает руныFORMULA `y =  posYRune(i)`

**Kind**: instance method of [<code>View</code>](#View)  
**Returns**: <code>Phaser.Tween</code> - Анимация появления руны  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| runes | [<code>Array.&lt;coordAndTypeRune&gt;</code>](#coordAndTypeRune) |  | Руны |
| [speedAnimation] | <code>Number</code> | <code>500</code> | Скорость анимации |
| [delayAnimation] | <code>Number</code> | <code>0</code> | Задержка анимации |
| [autoStart] | <code>Boolean</code> | <code>true</code> | Автоматический старт анимации |

**Example**  
```js
let rune = {i: 1, j: 1, type: 3}this.renderRunes([rune])
```
<a name="View+renderSuggestion"></a>

### view.renderSuggestion(coordRuneOne, coordRuneTwo, configSuggestionSprite, [delayShow]) ⇒ <code>Phaser.Tween</code>
Отрисовывет с задержкой подсказду для возможного хода, анимация состоит из 2 частей**! ВАЖНО** предварительно в разделе `create` надо загрузить (`this.game.load`) изображение

**Kind**: instance method of [<code>View</code>](#View)  
**Returns**: <code>Phaser.Tween</code> - Анимация передвежения подсказки  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| coordRuneOne | [<code>coordRune</code>](#coordRune) |  | Координата первой руны |
| coordRuneTwo | [<code>coordRune</code>](#coordRune) |  | Координата второй руны |
| configSuggestionSprite | <code>Config.Sprite</code> |  | Конфигурация спрайта |
| [delayShow] | <code>Number</code> | <code>3500</code> | Задержка показа подсказки |

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>Number</code> | <code>posXRune(coordRuneOne.j)</code> | Координата по Х |
| y | <code>Number</code> | <code>posYRune(coordRuneOne.i)</code> | Координата по Y |
| width | <code>Number</code> | <code>configSuggestionSprite.size.width</code> | Ширина |
| height | <code>Number</code> | <code>configSuggestionSprite.size.height</code> | Высота |
| alpha | <code>Number</code> | <code>0</code> | Прозрачность |
| anchor | <code>Phaser.Point</code> | <code>0.1</code> | Точка вращения |

<a name="View+renderSwap"></a>

### view.renderSwap(coordRuneOne, coordRuneTwo, [speedAnimation], [delayAnimation]) ⇒ <code>Phaser.Tween</code>
Отрисовывет обмен рун

**Kind**: instance method of [<code>View</code>](#View)  
**Returns**: <code>Phaser.Tween</code> - Анимация обмена рун  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| coordRuneOne | [<code>coordRune</code>](#coordRune) |  | Координата первой руны |
| coordRuneTwo | [<code>coordRune</code>](#coordRune) |  | Координата второй руны |
| [speedAnimation] | <code>Number</code> | <code>500</code> | Скорость анимации |
| [delayAnimation] | <code>Number</code> | <code>0</code> | Задержка анимации |

<a name="View+swap"></a>

### view.swap(coordRuneOne, coordRuneTwo)
Ообмен спрайт-рун**! ВАЖНО** Используется только в пределах класса

**Kind**: instance method of [<code>View</code>](#View)  
**Access**: protected  

| Param | Type | Description |
| --- | --- | --- |
| coordRuneOne | [<code>coordRune</code>](#coordRune) | Координата первой руны |
| coordRuneTwo | [<code>coordRune</code>](#coordRune) | Координата второй руны |

<a name="View+unBlockRunes"></a>

### view.unBlockRunes()
Рaзблокирует взаимодействие с рунами (`groupBoard`)

**Kind**: instance method of [<code>View</code>](#View)  
<a name="countRunes"></a>

## countRunes : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| type | <code>Number</code> | Тип руны |
| count | <code>Number</code> | Количество рун |

**Example**  
```js
Object = {1: 15, 2: 3, 4:9, 5:9}
```
<a name="coordAndTypeRune"></a>

## coordAndTypeRune : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Строка руны |
| j | <code>Number</code> | Колонка руны |
| type | <code>Number</code> | Тип руны |

**Example**  
```js
Array = [{i:0, j:3, type:4}, {i:0, j:4, type:5}, {i:0, j:5, type:3}, ... ]
```
<a name="coordRune"></a>

## coordRune : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Строка руны |
| j | <code>Number</code> | Колонка руны |

**Example**  
```js
Object = {i:0, j:3}
```
<a name="cluster"></a>

## cluster : <code>Array.coordRune</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| coordRune | [<code>coordRune</code>](#coordRune) | Координаты руны |

**Example**  
```js
// clusterArray = [{i:0, j:3}, {i:0, j:4}, ... ]// clustersArray = [[{i:0, j:3}, {i:0, j:4}], [{i:3, j:2}, {i:4, j:2}, {i:5, j:2}, ... ], ... ]
```
