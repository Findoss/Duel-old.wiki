<a name="Step"></a>

## Step
Класс смены хода

**Kind**: global class  

* [Step](#Step)
    * [new Step(players)](#new_Step_new)
    * [.names](#Step+names) : <code>Array</code>
    * [.step](#Step+step) : <code>String</code>
    * [.isStep(name)](#Step+isStep) ⇒ <code>Boolean</code>
    * [.getStep()](#Step+getStep) ⇒ <code>String</code>
    * [.nextStep([chance])](#Step+nextStep) ⇒ <code>String</code>
    * [.coinToss(random)](#Step+coinToss) ⇒ <code>String</code>


<a name="new_Step_new"></a>

### new Step(players)

| Param | Type | Description |
| --- | --- | --- |
| players | <code>Array</code> | Массив игроков (между кем будет меняться ход) |


***
<a name="Step+names"></a>

### step.names : <code>Array</code>
Массив имен игроков

**Kind**: instance property of [<code>Step</code>](#Step)  

***
<a name="Step+step"></a>

### step.step : <code>String</code>
Текущий ход (содержит имя игрока)

**Kind**: instance property of [<code>Step</code>](#Step)  

***
<a name="Step+isStep"></a>

### step.isStep(name) ⇒ <code>Boolean</code>
Проверяет ход игрока

**Kind**: instance method of [<code>Step</code>](#Step)  
**Returns**: <code>Boolean</code> - Возвращает, true если ход игрока, иначе false.  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>String</code> | Имя игрока |


***
<a name="Step+getStep"></a>

### step.getStep() ⇒ <code>String</code>
Возвращает текущий ход - имя игрока

**Kind**: instance method of [<code>Step</code>](#Step)  
**Returns**: <code>String</code> - Возвращает, имя игрока  

***
<a name="Step+nextStep"></a>

### step.nextStep([chance]) ⇒ <code>String</code>
Определяет следующий ход

**Kind**: instance method of [<code>Step</code>](#Step)  
**Returns**: <code>String</code> - Имя игрока  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [chance] | <code>Number</code> | <code>0</code> | Шанс игрока на удачный ход (смена хода не происходит) |


***
<a name="Step+coinToss"></a>

### step.coinToss(random) ⇒ <code>String</code>
Случайным образом определяет первый ход

**Kind**: instance method of [<code>Step</code>](#Step)  
**Returns**: <code>String</code> - Имя игрока  

| Param | Type | Description |
| --- | --- | --- |
| random | <code>function</code> | Функция псевдослучайного генератора |


***
