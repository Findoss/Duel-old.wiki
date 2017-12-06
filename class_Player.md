<a name="Player"></a>

## Player
**Kind**: global class  

* [Player](#Player)
    * [new Player(name, avatar)](#new_Player_new)
    * [.name](#Player+name) : <code>String</code>
    * [.avatar](#Player+avatar) : <code>String</code>
    * [.hp](#Player+hp) : <code>Object</code>
    * [.attak](#Player+attak) : <code>Number</code>
    * [.heal](#Player+heal) : <code>Number</code>
    * [.armor](#Player+armor) : <code>Number</code>
    * [.rage](#Player+rage) : <code>Number</code>
    * [.luck](#Player+luck) : <code>Number</code>
    * [.block](#Player+block) : <code>Number</code>
    * [.runes](#Player+runes) : <code>Array</code>
    * [.runes](#Player+runes) : <code>Array</code>
    * [.damage(count)](#Player+damage) ⇒ <code>Number</code>


<a name="new_Player_new"></a>

### new Player(name, avatar)
Конструктор персонажа


| Param | Type | Default |
| --- | --- | --- |
| name | <code>String</code> |  | 
| avatar | <code>String</code> | <code>human</code> | 


***
<a name="Player+name"></a>

### player.name : <code>String</code>
Имя персонажа

**Kind**: instance property of [<code>Player</code>](#Player)  

***
<a name="Player+avatar"></a>

### player.avatar : <code>String</code>
Аватар

**Kind**: instance property of [<code>Player</code>](#Player)  

***
<a name="Player+hp"></a>

### player.hp : <code>Object</code>
Здоровье

**Kind**: instance property of [<code>Player</code>](#Player)  

***
<a name="Player+attak"></a>

### player.attak : <code>Number</code>
Урон

**Kind**: instance property of [<code>Player</code>](#Player)  

***
<a name="Player+heal"></a>

### player.heal : <code>Number</code>
Лечение

**Kind**: instance property of [<code>Player</code>](#Player)  

***
<a name="Player+armor"></a>

### player.armor : <code>Number</code>
Броня

**Kind**: instance property of [<code>Player</code>](#Player)  

***
<a name="Player+rage"></a>

### player.rage : <code>Number</code>
Ярость

**Kind**: instance property of [<code>Player</code>](#Player)  

***
<a name="Player+luck"></a>

### player.luck : <code>Number</code>
Удача

**Kind**: instance property of [<code>Player</code>](#Player)  

***
<a name="Player+block"></a>

### player.block : <code>Number</code>
Блок

**Kind**: instance property of [<code>Player</code>](#Player)  

***
<a name="Player+runes"></a>

### player.runes : <code>Array</code>
Массив накопленных рун

**Kind**: instance property of [<code>Player</code>](#Player)  

***
<a name="Player+runes"></a>

### player.runes : <code>Array</code>
Набор умений

**Kind**: instance property of [<code>Player</code>](#Player)  

***
<a name="Player+damage"></a>

### player.damage(count) ⇒ <code>Number</code>
Нанесение урона

**Kind**: instance method of [<code>Player</code>](#Player)  
**Returns**: <code>Number</code> - Здоровье  

| Param | Type | Description |
| --- | --- | --- |
| count | <code>Number</code> | Количество урона |


***
 })