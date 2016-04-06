BASCOM-AVR, это интегрированная среда разработки программ для микроконтроллеров, в том числе семейства AVR.

В качестве языка программирования используется диалект языка BASIC, знакомый многим как со школьной скамьи, так и по работе, например в MS Office.

Благодаря тому, что BASCOM-AVR поддерживает чип ATmega8 и программатор USBAsp, работа с ARCAdaptor в ней является довольно комфортной. Не требуется ни дополнительных адаптаций, ни отдельного программатора и результат можно получить немедленно.

Ниже описан пошаговый процесс работы с BASCOM-AVR в связке с ARCAdaptor.

1\. После старта программа сообщает, что работает в DEMO-режиме. Будет доступно лишь 4кб для программы. В терминах embedded-программирования это немало.

![][1]

2\. Дальше можно загрузить проект или начать новый.

![][2]

3\. Загружаем старый проект. Обратите внимание на выделенные строчки. Первая - определяет микросхему ATmega8a, вторая - частоту. Это обязательные параметры, без них "работать не будет". И они неизменны для ARCAdaptor.

![][3]

4\. Несмотря на то, что в проекте уже есть настройки - покажем, как сделать их для нового проекта. Переходим в меню Options->Compiler->Chip

![][4]

5\. Сразу выставим наш программатор - USBAsp.

![][5]

6\. Дальше перейдем к выбору и настройке микроконтроллера.

![][6]

7\. Также выставим частоту. ARCAdaptor работает на 12MHz.

![][7]

8\. Вернемся в меню чипа. Там есть кнопка - добавление настроек в проект. Для нового проекта это лучше сделать сразу. После нажатия в коде появятся настройки (как в пункте 3)

![][8]

9\. Компилируем проект

![][9]

10\. Перед записью в микроконтроллер ATmega8 проверим, что программатор определился правильно. Не забываем, что ARCAdaptor должен быть в режиме программирования! (см. [Руководство пользователя][10])

![][11]

11\. Можно переходить к записи программы в чип.

![][12]

12\. Появляется новое окно, где нужно выбрать "красную кнопку" - запись в чип. Если все настроено правильно, программа будет записана в ARCAdaptor.

![][13]

Необходимо помнить, что установка FUSE-битов производиться НЕ должна. Программа записывается загрузчиком, fuse-биты либо будут проигнорированы, либо запись вернет ошибку. Другими словами, делать этого при работе со стандартным загрузчиком ARCAdaptor не нужно.

В этом видео можно посмотреть весь процесс в динамике. [Видео "ARCAdaptor via BASCOM-AVR" на YouTube][14]

[1]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/1-bascom-avr-start.jpg
[2]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/2-bascom-avr-load.jpg
[3]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/3-loaded-file.jpg
[4]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/4-chipmenuselect.jpg
[5]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/5-programmer-options.jpg
[6]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/6-atmega8aselection.jpg
[7]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/7-select-frequency.jpg
[8]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/8-add_to_code_optional.jpg
[9]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/9-compile.jpg
[10]: http://adapto.rs/arc/doc/
[11]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/10-devmanager.jpg
[12]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/11-program-menu.jpg
[13]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/12-save_to_chip.jpg
[14]: http://www.youtube.com/watch?v=5et3vZy2Tto