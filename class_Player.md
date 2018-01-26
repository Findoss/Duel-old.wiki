<a name="Player"></a>

## Player
Класс игрока

**Kind**: global class  

* [Player](#Player)
    * [new Player(name, avatar)](#new_Player_new)
    * [.name](#Player+name) : <code>String</code>
    * [.avatar](#Player+avatar) : <code>String</code>
    * [.hp](#Player+hp) : <code>Object</code>
    * [.attak](#Player+attak) : <code>Number</code>
    * [.energy](#Player+energy) : <code>Number</code>
    * [.heal](#Player+heal) : <code>Number</code>
    * [.armor](#Player+armor) : <code>Number</code>
    * [.rage](#Player+rage) : <code>Number</code>
    * [.luck](#Player+luck) : <code>Number</code>
    * [.block](#Player+block) : <code>Number</code>
    * [.runes](#Player+runes) : <code>Array</code>
    * [.runes](#Player+runes) : <code>Array</code>
    * [.getPlayer()](#Player+getPlayer) ⇒ [<code>Player</code>](#Player)
    * [.getHp()](#Player+getHp) ⇒ <code>Number</code>
    * [.setHp(count)](#Player+setHp)
    * [.isLife()](#Player+isLife) ⇒ <code>Boolean</code>


<a name="new_Player_new"></a>

### new Player(name, avatar)

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| name | <code>String</code> | <code>name</code> | Имя игрока |
| avatar | <code>String</code> | <code>human</code> | Название изображения игрока |


***
<a name="Player+name"></a>

### player.name : <code>String</code>
Имя игрока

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
<a name="Player+energy"></a>

### player.energy : <code>Number</code>
Энергия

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
<a name="Player+getPlayer"></a>

### player.getPlayer() ⇒ [<code>Player</code>](#Player)
Возвращает объект игрока

**Kind**: instance method of [<code>Player</code>](#Player)  
**Returns**: [<code>Player</code>](#Player) - Возвращает, объект игрока  

***
<a name="Player+getHp"></a>

### player.getHp() ⇒ <code>Number</code>
Возвращает текущее здоровье игрока

**Kind**: instance method of [<code>Player</code>](#Player)  
**Returns**: <code>Number</code> - Возвращает, текущее здоровье игрока  

***
<a name="Player+setHp"></a>

### player.setHp(count)
Устанавливает текущее здоровье игрока, значение может бытиь отрицательным

**Kind**: instance method of [<code>Player</code>](#Player)  

| Param | Type | Description |
| --- | --- | --- |
| count | <code>Number</code> | Количество добавляемых едениц здоровья |


***
<a name="Player+isLife"></a>

### player.isLife() ⇒ <code>Boolean</code>
Проверяет жив ли игрок (hp > 0)

**Kind**: instance method of [<code>Player</code>](#Player)  
**Returns**: <code>Boolean</code> - Возвращает, true если игрок жив, иначе false.  

***
