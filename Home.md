# Техническая часть

## Структура проекта
`│  ├─  └─  •••`

```
├─client
│	├─audio
│	├─images
│	├─scripts
│	│	├─classes
│	│	│	├─queue.js
│	│	│	├─stroke.js
│	│	│	├─view.js
│	│	│	└─view_player.js
│	│	├─states
│	│	│	├─main_menu.js
│	│	│	├─play_game.js
│	│	│	├─preloader.js
│	│	│	└─sandbox.js
│	│	├─config.js
│	│	│	└─debug.js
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
│	├─•••
│	└─Home.md
├─media
│	├─battle_gameplay.png
│	├─core_gameplay.png
│	├─graphic.png
│	└─last_result.gif
├─node_modules
│	└─•••
├─server
│	├─configs
│	│	└─debug.js
│	├─classes
│	│	├─board.js
│	│	├─player.js
│	│	└─rune.js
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
Клонируем проект  
```
$ git clone https://github.com/Findoss/Duel.git Duel
```
```
$ cd duel
```

Создем все удаленные ветки локально и обновим их  
```
$ for b in `git branch -r | grep -v -- '->'`; do git branch --track ${b##origin/} $b; done
```
```
$ git fetch --all
```

Установим все зависимости  
```
$ npm i
```

Запускаем проект для dev  
```
$ npm start 
```
```
$ npm run client 
```
```
open broswer localhost:8000  
```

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
[![Airbnb JavaScript Style Guide](https://img.shields.io/badge/code%20style-airbnb-green.svg)](https://github.com/airbnb/javascript)

### Именование
Именование файлов строчными буквами, разделитель - нижнее подчеркивание ( _ )  
Именование селекторов в стилях строчными буквами, разделитель - дефис ( - )  

Позиция (положение на экроне) → x (horizontal), y (vertical)  
Индексы (положение в массиве) → i (row), j (colomn)  

Теги  

| тип  | описание |
| :--- | :--- |  
| TODO     | доделать |  
| FIXME    | исправить |  
| CHANGED  | todo |  
| IDEA     | обратить внимание |  
| HACK     | todo |  
| REVIEW   | оптимизировать |  
| TEMP     | временно |  
| COMBAK   | вернуться |  
| BUG      | ошибка |  
| QUESTION | вопрос |  

## Утилиты
Сборка дкументации  
`$ npm run doc`  

Отпрака данных покрытия тестами  
`$ npm run coveralls`  

Запуск тестов и отчет покрытия тестами  
`$ npm run test`  

Запуск тестов с перезагрузкой  
`$ npm run test-w`  

## Вклад
| шаг | действие                             | подсказка                           |
|:--- |:------------------------------------ |:----------------------------------- |
| 1   | Создайте ответвление проекта         | fork                                |
| 2   | Клонируйте проект                    | `$ git <you-fork> clone`            |
| 3   | Создайте свою ветку функциональности | `$ git checkout -b my-new-feature`  |
| 4   | Напишите тесты                       |                                     |
| 5   | Внесите изменения                    |                                     |
| 6   | Зафиксируйте свои изменения          | `$ git commit -am 'Add some feature'` |
| 7   | Загрузите изменения                  | `$ git push origin my-new-feature`    |
| 8   | Создать новый запрос на добавление   | Create new Pull Request             |

## Документация по инструментам  
[ESlint](https://eslint.org)  
[JSdoc](http://usejsdoc.org/index.html)  
[JSdoc to markdown](https://github.com/jsdoc2md/jsdoc-to-markdown)  
[Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)  
