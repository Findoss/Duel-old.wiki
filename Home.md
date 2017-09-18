[**← HOME**](https://github.com/Findoss/Duel)  

# Техническая часть

### Платформа
Браузер

### Клиент
* Phaser.js (на рассмотрении)

### Сервер
* Node.js
* socket.io
* express.js

### Структура проекта
```
├───app
│   ├───client
│   │   ├───audio
│   │   ├───images
│   │   ├───libs
│   │   ├───scripts
│   │   │   ├───classes
│   │   │   └───states
│   │   └───styles
│   ├───libs
│   ├───node_modules
│   ├───server
│   │   └───logs
│   ├───tests
│   └───utils
├───database
├───docs
└───preview
```

### Разворачивание проекта
0. `$ cd app`
0. `$ npm install --save-dev`
0. `$ npm install --global bower`
0. `$ npm install --global gulp`
0. `$ bower install`
0. optional `$ npm install --global standard`
0. optional `$ npm install --global jsdoc-to-markdown`




### Графика
Растровая.  
Формат png.  
Цветовая схема RGBa.  

### Требование к коду 
[![JavaScript Style Guide](https://img.shields.io/badge/code_style-standard-brightgreen.svg)](https://standardjs.com)

### Именование
Именование файлов строчными буквами, разделитель - нижнее подчеркивание ( _ )  
Именование селекторов в стилях строчными буквами, разделитель - дефис ( - )  
Именование в JS по стандарту [standardjs.com](https://standardjs.com)  
Именование классов с заглавной буквы  
Именование переменных/методов/свойств и т.д. - camelecase  


Позиция (положение на экроне) → x (horizontal), y (vertical)  
Индексы (положение в массиве) → i (row), j (colomn)  
Тег недоделанных или подлежащих пересмотрению частей кода → todo  

### Утилиты
Для сборки дкументации используйте команду
`$ gulp doc`

## Документация по инструментам

[Gulp API](https://github.com/gulpjs/gulp/blob/master/docs/API.md)  
[JSdoc](http://usejsdoc.org/index.html)  
[JSdoc to markdown](https://github.com/jsdoc2md/jsdoc-to-markdown)  
[Bower](https://bower.io/docs/api/)  
[Livereload](http://livereload.com/)  
[Spritesmith](https://github.com/twolfson/gulp.spritesmith)  
[Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)  