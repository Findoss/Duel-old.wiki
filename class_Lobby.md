<a name="Lobby"></a>

## Lobby
Класс для подбора игроков

**Kind**: global class  

* [Lobby](#Lobby)
    * [.lobby](#Lobby+lobby) : <code>Array</code>
    * [.isThereAnEnemy()](#Lobby+isThereAnEnemy) ⇒ <code>Boolean</code>
    * [.addPlayer(socket, name)](#Lobby+addPlayer)
    * [.deletePlayer(socket)](#Lobby+deletePlayer)
    * [.isPlayerInLobby(socket)](#Lobby+isPlayerInLobby) ⇒ <code>Boolean</code>
    * [.pairOfPlayers()](#Lobby+pairOfPlayers) ⇒ <code>Arry</code>


<a name="Lobby+lobby"></a>

### lobby.lobby : <code>Array</code>
Массив игроков в очереди

**Kind**: instance property of [<code>Lobby</code>](#Lobby)  
**Access**: protected  

***
<a name="Lobby+isThereAnEnemy"></a>

### lobby.isThereAnEnemy() ⇒ <code>Boolean</code>
Возвращает есть ли доступный противник

**Kind**: instance method of [<code>Lobby</code>](#Lobby)  
**Returns**: <code>Boolean</code> - Возвращает, true если есть доступные игроки для создания пары, иначе false.  

***
<a name="Lobby+addPlayer"></a>

### lobby.addPlayer(socket, name)
Добавление игрока в очередь подбора

**Kind**: instance method of [<code>Lobby</code>](#Lobby)  

| Param | Type | Description |
| --- | --- | --- |
| socket | <code>Socket</code> | Сокет игрока |
| name | <code>String</code> | Имя игрока |


***
<a name="Lobby+deletePlayer"></a>

### lobby.deletePlayer(socket)
Удаление игрока из очереди подбора

**Kind**: instance method of [<code>Lobby</code>](#Lobby)  

| Param | Type | Description |
| --- | --- | --- |
| socket | <code>Socket</code> | Сокет игрока |


***
<a name="Lobby+isPlayerInLobby"></a>

### lobby.isPlayerInLobby(socket) ⇒ <code>Boolean</code>
Проверяет есть ли игрок в очереди для подбора

**Kind**: instance method of [<code>Lobby</code>](#Lobby)  
**Returns**: <code>Boolean</code> - Возвращает, true если есть игрок в очереди, иначе false.  

| Param | Type | Description |
| --- | --- | --- |
| socket | <code>Socket</code> | Сокет игрока |


***
<a name="Lobby+pairOfPlayers"></a>

### lobby.pairOfPlayers() ⇒ <code>Arry</code>
Формирует пару игроков для игры, удаляя их из очереди подбора

**Kind**: instance method of [<code>Lobby</code>](#Lobby)  
**Returns**: <code>Arry</code> - Возвращает, массив с парой игроков, удаляя их из очереди подбора  

***
