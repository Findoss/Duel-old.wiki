<a name="ViewBoard"></a>

## ViewBoard
**Kind**: global class  

* [ViewBoard](#ViewBoard)
    * [new ViewBoard(game, configSpriteRune, [marginRune], [marginBoardX], [marginBoardY])](#new_ViewBoard_new)
    * [.board](#ViewBoard+board) : <code>Array.&lt;rune&gt;</code>
    * [.tweensSuggestion](#ViewBoard+tweensSuggestion) : <code>Array.&lt;Phaser.Tween&gt;</code>
    * [.groupBoard](#ViewBoard+groupBoard) : <code>Phaser.Group</code>
    * [.groupSuggestion](#ViewBoard+groupSuggestion) : <code>Phaser.Group</code>
    * [.marginRune](#ViewBoard+marginRune) : <code>Number</code>
    * [.marginBoardX](#ViewBoard+marginBoardX) : <code>Number</code>
    * [.marginBoardY](#ViewBoard+marginBoardY) : <code>Number</code>
    * [.configSpriteRune](#ViewBoard+configSpriteRune) : <code>json</code>
    * [.configSuggestion](#ViewBoard+configSuggestion) : <code>json</code>
    * [.cleanRunes(coordRunes)](#ViewBoard+cleanRunes)
    * [.cleanSuggestion()](#ViewBoard+cleanSuggestion)
    * [.initRune(i, j, type)](#ViewBoard+initRune) ⇒ <code>Phaser.Sprite</code>
    * [.posXRune(j)](#ViewBoard+posXRune) ⇒ <code>Number</code>
    * [.posYRune(i)](#ViewBoard+posYRune) ⇒ <code>Number</code>
    * [.renderAllSuggestion(coordRunes)](#ViewBoard+renderAllSuggestion) ⇒ <code>Phaser.Tween</code>
    * [.renderBoard(board)](#ViewBoard+renderBoard) ⇒ <code>Phaser.Tween</code>
    * [.renderDeleteBoard()](#ViewBoard+renderDeleteBoard)
    * [.renderDeleteRunes(coordRunes)](#ViewBoard+renderDeleteRunes) ⇒ <code>Phaser.Tween</code>
    * [.renderDrop(coordRunes)](#ViewBoard+renderDrop) ⇒ <code>Phaser.Tween</code>
    * [.renderRefill(coordRunes)](#ViewBoard+renderRefill) ⇒ <code>Phaser.Tween</code>
    * [.renderRunes(runes, [speedAnimation], [delayAnimation], [autoStart])](#ViewBoard+renderRunes) ⇒ <code>Phaser.Tween</code>
    * [.renderSuggestion(coordRuneOne, coordRuneTwo, [delayShow])](#ViewBoard+renderSuggestion) ⇒ <code>Phaser.Tween</code>
    * [.renderSwap(coordRuneOne, coordRuneTwo, [speedAnimation], [delayAnimation])](#ViewBoard+renderSwap) ⇒ <code>Phaser.Tween</code>
    * [.swap(coordRuneOne, coordRuneTwo)](#ViewBoard+swap)
    * [.unblockBoard()](#ViewBoard+unblockBoard)
    * [.blockBoard()](#ViewBoard+blockBoard)


<a name="new_ViewBoard_new"></a>

### new ViewBoard(game, configSpriteRune, [marginRune], [marginBoardX], [marginBoardY])
Конструктор объекта поля (визуальное)


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| game | <code>Phaser.State</code> |  | Ссылка на игровую сцену |
| configSpriteRune | <code>Config.Sprite</code> |  | Конфигурация спрайта-руны |
| [marginRune] | <code>Number</code> | <code>10</code> | Отступ между рунами |
| [marginBoardX] | <code>Number</code> | <code>100</code> | Отступ от края экрана по оси Х |
| [marginBoardY] | <code>Number</code> | <code>100</code> | Отступ от края экрана по оси Y |


***
<a name="ViewBoard+board"></a>

### viewBoard.board : <code>Array.&lt;rune&gt;</code>
Игровое поле спрайтов-рун

**Kind**: instance property of [<code>ViewBoard</code>](#ViewBoard)  

***
<a name="ViewBoard+tweensSuggestion"></a>

### viewBoard.tweensSuggestion : <code>Array.&lt;Phaser.Tween&gt;</code>
Массив анимаций-подсказок

**Kind**: instance property of [<code>ViewBoard</code>](#ViewBoard)  

***
<a name="ViewBoard+groupBoard"></a>

### viewBoard.groupBoard : <code>Phaser.Group</code>
Группа спрайтов-рун

**Kind**: instance property of [<code>ViewBoard</code>](#ViewBoard)  

***
<a name="ViewBoard+groupSuggestion"></a>

### viewBoard.groupSuggestion : <code>Phaser.Group</code>
Группа спрайтов-подсказок

**Kind**: instance property of [<code>ViewBoard</code>](#ViewBoard)  

***
<a name="ViewBoard+marginRune"></a>

### viewBoard.marginRune : <code>Number</code>
Отступ между рунами

**Kind**: instance property of [<code>ViewBoard</code>](#ViewBoard)  
**Default**: <code>10</code>  

***
<a name="ViewBoard+marginBoardX"></a>

### viewBoard.marginBoardX : <code>Number</code>
Отступ от края экрана по оси Х

**Kind**: instance property of [<code>ViewBoard</code>](#ViewBoard)  
**Default**: <code>100</code>  

***
<a name="ViewBoard+marginBoardY"></a>

### viewBoard.marginBoardY : <code>Number</code>
Отступ от края экрана по оси Y

**Kind**: instance property of [<code>ViewBoard</code>](#ViewBoard)  
**Default**: <code>100</code>  

***
<a name="ViewBoard+configSpriteRune"></a>

### viewBoard.configSpriteRune : <code>json</code>
Конфигурация спрайта-руны

**Kind**: instance property of [<code>ViewBoard</code>](#ViewBoard)  

***
<a name="ViewBoard+configSuggestion"></a>

### viewBoard.configSuggestion : <code>json</code>
Конфигурация спрайта-руки

**Kind**: instance property of [<code>ViewBoard</code>](#ViewBoard)  

***
<a name="ViewBoard+cleanRunes"></a>

### viewBoard.cleanRunes(coordRunes)
Удаляет спрайт-руны `board.rune`

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  

| Param | Type | Description |
| --- | --- | --- |
| coordRunes | <code>Array.&lt;coordRune&gt;</code> | Координаты рун |


***
<a name="ViewBoard+cleanSuggestion"></a>

### viewBoard.cleanSuggestion()
Останавливает все анимации подсказок (`tweensSuggestion`) и удаляет объкты (`groupSuggestion`)

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  

***
<a name="ViewBoard+initRune"></a>

### viewBoard.initRune(i, j, type) ⇒ <code>Phaser.Sprite</code>
Создает спрайт-руны
**! ВАЖНО** Предварительно в разделе `create` надо загрузить (`this.game.load`) спрайт
**! ВАЖНО** Используется только в пределах класса

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  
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


***
<a name="ViewBoard+posXRune"></a>

### viewBoard.posXRune(j) ⇒ <code>Number</code>
Возвращает координату руны по оси X (горизонт)
FORMULA `j * (this.configSpriteRune.size.width + this.marginRune) + this.marginBoardX`

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  

| Param | Type | Description |
| --- | --- | --- |
| j | <code>Number</code> | Номер колонки |


***
<a name="ViewBoard+posYRune"></a>

### viewBoard.posYRune(i) ⇒ <code>Number</code>
Возвращает координату руны по оси Y (вертикаль)
FORMULA `i * (this.configSpriteRune.size.height + this.marginRune) + this.marginBoardY`

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Номер строки |


***
<a name="ViewBoard+renderAllSuggestion"></a>

### viewBoard.renderAllSuggestion(coordRunes) ⇒ <code>Phaser.Tween</code>
Отрисовывает все подсказки для возможных ходов

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  
**Returns**: <code>Phaser.Tween</code> - Анимация подсказки  

| Param | Type | Description |
| --- | --- | --- |
| coordRunes | <code>Array.Array.&lt;coordAndTypeRune&gt;</code> | Массив пар координат рун |


***
<a name="ViewBoard+renderBoard"></a>

### viewBoard.renderBoard(board) ⇒ <code>Phaser.Tween</code>
Отрисовывает игровое поле, после чего делает все руны (`groupBoard`) доступными для взаимодействия
FORMULA `delay = (80 * (board.length - i + 1)) + j * -10)`

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  
**Returns**: <code>Phaser.Tween</code> - Последняя анимация функции  

| Param | Type | Description |
| --- | --- | --- |
| board | <code>Array.Array.Number</code> | Игровое поле |


***
<a name="ViewBoard+renderDeleteBoard"></a>

### viewBoard.renderDeleteBoard()
Отрисовывает удаление игрового поля (`groupBoard`) и удаляет массив `board` и вподсказки `cleanSuggestion()`

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  
**Todo**

- [ ] доделать анимацию


***
<a name="ViewBoard+renderDeleteRunes"></a>

### viewBoard.renderDeleteRunes(coordRunes) ⇒ <code>Phaser.Tween</code>
Отрисовывает удаление рун

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  
**Returns**: <code>Phaser.Tween</code> - Анимация удаления  
**Todo**

- [ ] доделать анимацию (вынести за перелы цикла)


| Param | Type | Description |
| --- | --- | --- |
| coordRunes | <code>Array.coordRune</code> | Координаты рун |


***
<a name="ViewBoard+renderDrop"></a>

### viewBoard.renderDrop(coordRunes) ⇒ <code>Phaser.Tween</code>
Отрисовывает падение рун

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  
**Returns**: <code>Phaser.Tween</code> - Последняя анимация падения  

| Param | Type | Description |
| --- | --- | --- |
| coordRunes | <code>Array.&lt;coordRune&gt;</code> | Координаты рун |


***
<a name="ViewBoard+renderRefill"></a>

### viewBoard.renderRefill(coordRunes) ⇒ <code>Phaser.Tween</code>
Отрисовывает пополнение поля

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  
**Returns**: <code>Phaser.Tween</code> - Анимация пополнения  

| Param | Type | Description |
| --- | --- | --- |
| coordRunes | <code>Array.&lt;coordRune&gt;</code> | Координаты рун |


***
<a name="ViewBoard+renderRunes"></a>

### viewBoard.renderRunes(runes, [speedAnimation], [delayAnimation], [autoStart]) ⇒ <code>Phaser.Tween</code>
Отрисовывает руны
FORMULA `y =  posYRune(i)`

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  
**Returns**: <code>Phaser.Tween</code> - Анимация появления руны  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| runes | <code>Array.&lt;coordAndTypeRune&gt;</code> |  | Руны |
| [speedAnimation] | <code>Number</code> | <code>500</code> | Скорость анимации |
| [delayAnimation] | <code>Number</code> | <code>0</code> | Задержка анимации |
| [autoStart] | <code>Boolean</code> | <code>true</code> | Автоматический старт анимации |

**Example**  
```js
let rune = {i: 1, j: 1, type: 3}
this.renderRunes([rune])
```

***
<a name="ViewBoard+renderSuggestion"></a>

### viewBoard.renderSuggestion(coordRuneOne, coordRuneTwo, [delayShow]) ⇒ <code>Phaser.Tween</code>
Отрисовывет с задержкой подсказду для возможного хода, анимация состоит из 2 частей
**! ВАЖНО** предварительно в разделе `create` надо загрузить (`this.game.load`) изображение

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  
**Returns**: <code>Phaser.Tween</code> - Анимация передвежения подсказки  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| coordRuneOne | <code>coordRune</code> |  | Координата первой руны |
| coordRuneTwo | <code>coordRune</code> |  | Координата второй руны |
| [delayShow] | <code>Number</code> | <code>3500</code> | Задержка показа подсказки |

**Properties**

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| x | <code>Number</code> | <code>posXRune(coordRuneOne.j)</code> | Координата по Х |
| y | <code>Number</code> | <code>posYRune(coordRuneOne.i)</code> | Координата по Y |
| width | <code>Number</code> | <code>configSuggestion.size.width</code> | Ширина |
| height | <code>Number</code> | <code>configSuggestion.size.height</code> | Высота |
| alpha | <code>Number</code> | <code>0</code> | Прозрачность |
| anchor | <code>Phaser.Point</code> | <code>0.1</code> | Точка вращения |


***
<a name="ViewBoard+renderSwap"></a>

### viewBoard.renderSwap(coordRuneOne, coordRuneTwo, [speedAnimation], [delayAnimation]) ⇒ <code>Phaser.Tween</code>
Отрисовывет обмен рун

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  
**Returns**: <code>Phaser.Tween</code> - Анимация обмена рун  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| coordRuneOne | <code>coordRune</code> |  | Координата первой руны |
| coordRuneTwo | <code>coordRune</code> |  | Координата второй руны |
| [speedAnimation] | <code>Number</code> | <code>500</code> | Скорость анимации |
| [delayAnimation] | <code>Number</code> | <code>0</code> | Задержка анимации |


***
<a name="ViewBoard+swap"></a>

### viewBoard.swap(coordRuneOne, coordRuneTwo)
Ообмен спрайт-рун
**! ВАЖНО** Используется только в пределах класса

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  
**Access**: protected  

| Param | Type | Description |
| --- | --- | --- |
| coordRuneOne | <code>coordRune</code> | Координата первой руны |
| coordRuneTwo | <code>coordRune</code> | Координата второй руны |


***
<a name="ViewBoard+unblockBoard"></a>

### viewBoard.unblockBoard()
Рaзблокирует взаимодействие с рунами (`groupBoard`)

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  

***
<a name="ViewBoard+blockBoard"></a>

### viewBoard.blockBoard()
Блокирует взаимодействие с рунами (`groupBoard`)

**Kind**: instance method of [<code>ViewBoard</code>](#ViewBoard)  

***
