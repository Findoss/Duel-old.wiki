<a name="Changes"></a>

## Changes
Класс для сохранения промежуточных состояний игры

**Kind**: global class  

* [Changes](#Changes)
    * [.events](#Changes+events) : <code>Array</code>
    * [.add(event, data)](#Changes+add)
    * [.release()](#Changes+release) ⇒ <code>Array</code>
    * [.clean()](#Changes+clean)


<a name="Changes+events"></a>

### changes.events : <code>Array</code>
Массив промежуточных состояний игры

**Kind**: instance property of [<code>Changes</code>](#Changes)  
**Access**: protected  

***
<a name="Changes+add"></a>

### changes.add(event, data)
Добавление изменений

**Kind**: instance method of [<code>Changes</code>](#Changes)  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>String</code> | Событие игры |
| data | <code>Any</code> | Данные события |


***
<a name="Changes+release"></a>

### changes.release() ⇒ <code>Array</code>
Возвращает все накопленные промежуточные состояния игры и очищает массив

**Kind**: instance method of [<code>Changes</code>](#Changes)  
**Returns**: <code>Array</code> - Возвращает все накопленные промежуточные состояния игры  

***
<a name="Changes+clean"></a>

### changes.clean()
Очищает массив промежуточных состояний игры

**Kind**: instance method of [<code>Changes</code>](#Changes)  
**Access**: protected  

***
