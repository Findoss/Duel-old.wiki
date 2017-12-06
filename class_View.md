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


***
<a name="View+linkGame"></a>

### view.linkGame : <code>Phaser.State</code>
Ссылка на игровую сцену

**Kind**: instance property of [<code>View</code>](#View)  

***
<a name="View+multiplierSpeedAnimation"></a>

### view.multiplierSpeedAnimation : <code>Number</code>
Множитель скорости анимации

**Kind**: instance property of [<code>View</code>](#View)  
**Default**: <code>1</code>  

***
<a name="View+board"></a>

### view.board : <code>Array.&lt;rune&gt;</code>
Игровое поле спрайтов-рун

**Kind**: instance property of [<code>View</code>](#View)  

***
<a name="View+tweensSuggestion"></a>

### view.tweensSuggestion : <code>Array.&lt;Phaser.Tween&gt;</code>
Массив анимаций-подсказок

**Kind**: instance property of [<code>View</code>](#View)  

***
<a name="View+groupBoard"></a>

### view.groupBoard : <code>Phaser.Group</code>
Группа спрайтов-рун

**Kind**: instance property of [<code>View</code>](#View)  

***
<a name="View+groupSuggestion"></a>

### view.groupSuggestion : <code>Phaser.Group</code>
Группа спрайтов-подсказок

**Kind**: instance property of [<code>View</code>](#View)  

***
<a name="View+marginRune"></a>

### view.marginRune : <code>Number</code>
Отступ между рунами

**Kind**: instance property of [<code>View</code>](#View)  
**Default**: <code>10</code>  

***
<a name="View+marginBoardX"></a>

### view.marginBoardX : <code>Number</code>
Отступ от края экрана по оси Х

**Kind**: instance property of [<code>View</code>](#View)  
**Default**: <code>100</code>  

***
<a name="View+marginBoardY"></a>

### view.marginBoardY : <code>Number</code>
Отступ от края экрана по оси Y

**Kind**: instance property of [<code>View</code>](#View)  
**Default**: <code>100</code>  

***
<a name="View+configSpriteRune"></a>

### view.configSpriteRune : <code>json</code>
Конфигурация спрайта-руны

**Kind**: instance property of [<code>View</code>](#View)  

***
<a name="View+blockRunes"></a>

### view.blockRunes()
Блокирует взаимодействие с рунами (`groupBoard`)

**Kind**: instance method of [<code>View</code>](#View)  

***
<a name="View+cleanRunes"></a>

### view.cleanRunes(coordRunes)
Удаляет спрайт-руны `board.rune`

**Kind**: instance method of [<code>View</code>](#View)  

| Param | Type | Description |
| --- | --- | --- |
| coordRunes | [<code>Array.&lt;coordRune&gt;</code>](#coordRune) | Координаты рун |


***
<a name="View+cleanSuggestion"></a>

### view.cleanSuggestion()
Останавливает все анимации подсказок (`tweensSuggestion`) и удаляет объкты (`groupSuggestion`)

**Kind**: instance method of [<code>View</code>](#View)  

***
<a name="View+getIndexs"></a>

### view.getIndexs(rune) ⇒ [<code>coordRune</code>](#coordRune)
Возвращает координаты руны в массиве

**Kind**: instance method of [<code>View</code>](#View)  

| Param | Type | Description |
| --- | --- | --- |
| rune | <code>Phaser.Sprite</code> | Спрайт-руны |


***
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


***
<a name="View+posXRune"></a>

### view.posXRune(j) ⇒ <code>Number</code>
Возвращает координату руны по оси X (горизонт)FORMULA `j * (this.configSpriteRune.size.width + this.marginRune) + this.marginBoardX`

**Kind**: instance method of [<code>View</code>](#View)  

| Param | Type | Description |
| --- | --- | --- |
| j | <code>Number</code> | Номер колонки |


***
<a name="View+posYRune"></a>

### view.posYRune(i) ⇒ <code>Number</code>
Возвращает координату руны по оси Y (вертикаль)FORMULA `i * (this.configSpriteRune.size.height + this.marginRune) + this.marginBoardY`

**Kind**: instance method of [<code>View</code>](#View)  

| Param | Type | Description |
| --- | --- | --- |
| i | <code>Number</code> | Номер строки |


***
<a name="View+renderAllSuggestion"></a>

### view.renderAllSuggestion(coordRunes, configSuggestionSprite) ⇒ <code>Phaser.Tween</code>
Отрисовывает все подсказки для возможных ходов

**Kind**: instance method of [<code>View</code>](#View)  
**Returns**: <code>Phaser.Tween</code> - Анимация подсказки  

| Param | Type | Description |
| --- | --- | --- |
| coordRunes | [<code>Array.Array.&lt;coordAndTypeRune&gt;</code>](#coordAndTypeRune) | Массив пар координат рун |
| configSuggestionSprite | <code>Config.Sprite</code> | Конфигурация спрайта |


***
<a name="View+renderBoard"></a>

### view.renderBoard(board) ⇒ <code>Phaser.Tween</code>
Отрисовывает игровое поле, после чего делает все руны (`groupBoard`) доступными для взаимодействияFORMULA `delay = (80 * (board.length - i + 1)) + j * -10)`

**Kind**: instance method of [<code>View</code>](#View)  
**Returns**: <code>Phaser.Tween</code> - Последняя анимация функции  

| Param | Type | Description |
| --- | --- | --- |
| board | <code>Array.Array.Number</code> | Игровое поле |


***
<a name="View+renderDeleteBoard"></a>

### view.renderDeleteBoard()
Отрисовывает удаление игрового поля (`groupBoard`) и удаляет массив `board` и вподсказки `cleanSuggestion()`

**Kind**: instance method of [<code>View</code>](#View)  
**Todo**

- [ ] доделать анимацию


***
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


***
<a name="View+renderDrop"></a>

### view.renderDrop(coordRunes) ⇒ <code>Phaser.Tween</code>
Отрисовывает падение рун

**Kind**: instance method of [<code>View</code>](#View)  
**Returns**: <code>Phaser.Tween</code> - Последняя анимация падения  

| Param | Type | Description |
| --- | --- | --- |
| coordRunes | [<code>Array.&lt;coordRune&gt;</code>](#coordRune) | Координаты рун |


***
<a name="View+renderRefull"></a>

### view.renderRefull(coordRunes) ⇒ <code>Phaser.Tween</code>
Отрисовывает пополнение поля

**Kind**: instance method of [<code>View</code>](#View)  
**Returns**: <code>Phaser.Tween</code> - Анимация пополнения  

| Param | Type | Description |
| --- | --- | --- |
| coordRunes | [<code>Array.&lt;coordRune&gt;</code>](#coordRune) | Координаты рун |


***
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

***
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


***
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


***
<a name="View+swap"></a>

### view.swap(coordRuneOne, coordRuneTwo)
Ообмен спрайт-рун**! ВАЖНО** Используется только в пределах класса

**Kind**: instance method of [<code>View</code>](#View)  
**Access**: protected  

| Param | Type | Description |
| --- | --- | --- |
| coordRuneOne | [<code>coordRune</code>](#coordRune) | Координата первой руны |
| coordRuneTwo | [<code>coordRune</code>](#coordRune) | Координата второй руны |


***
<a name="View+unBlockRunes"></a>

### view.unBlockRunes()
Рaзблокирует взаимодействие с рунами (`groupBoard`)

**Kind**: instance method of [<code>View</code>](#View)  

***
 })