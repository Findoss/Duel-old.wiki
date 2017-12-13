# Техническая часть

## Платформа
Браузер

## Клиент
Phaser.js (на рассмотрении)

## Сервер
Node.js  
Socket.io  
Express.js

## Структура проекта
`│  ├─  └─`

```
├─client
│	├─audio
│	├─images
│	├─scripts
│	│	├─classes
│	│	│	├─board.js
│	│	│	├─player.js
│	│	│	├─queue.js
│	│	│	├─rune.js
│	│	│	├─stroke.js
│	│	│	├─view.js
│	│	│	└─view_player.js
│	│	├─states
│	│	│	├─main_menu.js
│	│	│	├─play_game.js
│	│	│	├─preloader.js
│	│	│	└─sandbox.js
│	│	├─config.js
│	│	├─debug.js
│	│	├─main.js
│	│	├─textures.js
│	│	└─utils.js
│	├─styles
│	│	└─main.css
│	├─favicon.png
│	├─humans.txt
│	└─index.html
├─database
│	└─?
├─docs
│	├─class_*.md
│	└─Home.md
├─media
│	├─battle_gameplay.png
│	├─core_gameplay.png
│	├─graphic.png
│	└─last_result.gif
├─node_modules
├─server
│	├─configs
│	├─logs
│	└─index.js
├─tests
├─utils
│	├─docs_template
│	│	└─members.hbs
│	└─docs_build.js
├─.gitignore
├─package.json
├─README.md
├─setting.md
└─todo.md
```

## Разворачивание проекта
0. `install node.js`
0. `$ npm i`

## Графика
Растровая.  
Формат png.  
Цветовая схема RGBa.  

## Требование к GIT
![branches](https://habrastorage.org/storage/4bf7e68c/49e29c35/3a01bd6b/782a1be3.png)

### Главная ветвь (master)
Мы считаем ветку origin/master главной. То есть, исходный код в ней должен находиться в состоянии production-ready в любой произвольный момент времени.

### Ветвь разработки (develop)
Ветвь origin/develop мы считаем главной ветвью для разработки. Хранящийся в ней код в любой момент времени должен содержать самые последние изданные изменения, необходимые для следующего релиза.

### Ветви функциональностей (feature branches)
Могут порождаться от: **develop**  
Должны вливаться в: **develop**  
Возможность удаления: true  
Соглашение о наименовании: всё, за исключением **master**, **develop**, **release-\*** или **hotfix-\***

`$ git checkout -b myfeature develop`

`$ git checkout develop`  
`$ git merge --no-ff myfeature`  
`$ git branch -d myfeature`  
`$ git push origin develop`  

### Ветви релизов (release branches)
Могут порождаться от: **develop**  
Должны вливаться в: **develop** и **master**  
Возможность удаления: true  
Соглашение о наименовании: **release-***

`$ git checkout -b release-1.2 develop`  
`$ ./bump-version.sh 1.2`  
`$ git commit -a -m "Bumped version number to 1.2"`  

`$ git checkout master`  
`$ git merge --no-ff release-1.2`  
`$ git tag -a 1.2`

`$ git checkout develop`  
`$ git merge --no-ff release-1.2`

### Ветви исправлений (hotfix branches)
Могут порождаться от: **master**  
Должны вливаться в: **develop** и **master**  
Возможность удаления: true  
Соглашение о наименовании: **hotfix-***

`$ git checkout -b hotfix-1.2.1 master`  
`$ ./bump-version.sh 1.2.1`  
`$ git commit -a -m "Bumped version number to 1.2.1"`  

`$ git commit -m "Fixed severe production problem"`  

update master  
`$ git checkout master`  
`$ git merge --no-ff hotfix-1.2.1`  
`$ git tag -a 1.2.1`  

update develop  
`$ git checkout develop`  
`$ git merge --no-ff hotfix-1.2.1`  

`$ git branch -d hotfix-1.2.1`  

### Коммиты
Указываем тип коммита и область действия (scope)  

| тип  | описание |
| :--- | :--- |  
| feature  | используется при добавлении новой функциональности уровня приложения |  
| fix      | если исправили какую-то серьезную багу |  
| docs     | всё, что касается документации |  
| style    | исправляем опечатки, исправляем форматирование |  
| refactor | рефакторинг кода приложения |  
| test     | всё, что связано с тестированием |  
| chore    | обычное обслуживание кода |  

Пример: `chore (Gruntfile.js) add watch task`


## Требование к коду
[![JavaScript Style Guide](https://img.shields.io/badge/code_style-standard-brightgreen.svg)](https://standardjs.com)

### Именование
Именование файлов строчными буквами, разделитель - нижнее подчеркивание ( _ )  
Именование селекторов в стилях строчными буквами, разделитель - дефис ( - )  
Именование в JS по стандарту [standardjs.com](https://standardjs.com)  

Позиция (положение на экроне) → x (horizontal), y (vertical)  
Индексы (положение в массиве) → i (row), j (colomn)  

Теги `┌( ಠ_ಠ)┘`
| тип  | описание |
| :--- | :--- |  
| TODO     | todo |  
| FIXME    | todo |  
| CHANGED  | todo |  
| IDEA     | todo |  
| HACK     | todo |  
| REVIEW   | todo |  
| TEMP     | todo |  
| COMBAK   | todo |  
| BUG      | todo |  
| QUESTION | todo |  

## Утилиты
Для сборки дкументации используйте команду  
`$ npm run doc` 

`$ npm start`


## Документация по инструментам  
[JSdoc](http://usejsdoc.org/index.html)  
[JSdoc to markdown](https://github.com/jsdoc2md/jsdoc-to-markdown)  
[Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)  