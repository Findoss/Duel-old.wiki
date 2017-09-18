<a name="Rune"></a>

## Rune
Типы рун0 - пустая (удаленная) руна1 - атакующая руна2 - лечащая руна3 - руна магии 14 - руна магии 25 - руна магии 36 - радужная руна

**Kind**: global class  
***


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

***

<a name="Rune+type"></a>

### rune.type : <code>Number</code>
Тип руны

**Kind**: instance property of [<code>Rune</code>](#Rune)  
***

<a name="Rune+oldType"></a>

### rune.oldType : <code>Number</code>
Предыдущий тип руны

**Kind**: instance property of [<code>Rune</code>](#Rune)  
***

<a name="Rune+newRandomType"></a>

### rune.newRandomType(maxCountType) ⇒ <code>Number</code>
Устанавливает случайный новый тип руны (от 1 до `maxCountType`)

**Kind**: instance method of [<code>Rune</code>](#Rune)  
**Returns**: <code>Number</code> - Тип руны  

| Param | Type | Description |
| --- | --- | --- |
| maxCountType | <code>Number</code> | Максимальный допустимый тип руны |

***

<a name="Rune+newType"></a>

### rune.newType(type)
Текущее значение сохраняет в `oldType` и устанавливает новый тип руны

**Kind**: instance method of [<code>Rune</code>](#Rune)  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>Number</code> | Тип руны |

***

 })