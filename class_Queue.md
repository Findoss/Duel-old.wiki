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

***
<a name="Queue+queue"></a>

### queue.queue : <code>Array</code>
Очередь

**Kind**: instance property of [<code>Queue</code>](#Queue)  

***
<a name="Queue+add"></a>

### queue.add(context, command, isBlocking, ...args)
Добавляет анимацию в очередь и вызывает функцию (`play()`)

**Kind**: instance method of [<code>Queue</code>](#Queue)  

| Param | Type | Description |
| --- | --- | --- |
| context | <code>Object</code> | Контекст в котором будет исполняться анимация/команда |
| command | <code>String</code> | Название команды/анимации |
| isBlocking | <code>Boolean</code> | TRUE - блокирущий режим                             FALSE - НЕ блокирущий режим (запускает сразу следущюю анимацию) |
| ...args | <code>\*</code> | Параметры команды/анимации |


***
<a name="Queue+play"></a>

### queue.play()
Воспроизведение команды/анимации из очереди (рекурсия)

**Kind**: instance method of [<code>Queue</code>](#Queue)  

***
<a name="Queue+event_onPlay"></a>

### "onPlay"
Вызывается после запуска проигрывания очередной команды/анимации

**Kind**: event emitted by [<code>Queue</code>](#Queue)  

***
<a name="Queue+event_onAdd"></a>

### "onAdd"
Вызывается после добаления команды/анимации в очередь

**Kind**: event emitted by [<code>Queue</code>](#Queue)  

***
 })