Как правило, пользователи Windows не совсем уверенно чувствуют себя при работе в командной строке.

Для того, чтобы упростить прошивку ARCAdaptor в Windows, ниже приведены 2 скрипта.

Скрипт для установки конфигурации дефолтной прошивки (та, что генерируется через [онлайн-редактор][1])

#### flashconfig.bat

    @echo File %1 will be flashed to eeprom area...
    @echo CTRL-C to exit now...
    @pause
    @echo avrdude -p m8 -c usbasp -D -U eeprom:w:%~s1:i
    @pause

Скрипт для установки новой прошивки

#### flashprg.bat

    @echo File %1 will be flashed to program area...
    @echo CTRL-C to exit now...
    @pause
    @avrdude -p m8 -c usbasp -D -U flash:w:%~s1:i
    @pause

Оба файла доступны для скачивания [здесь][2]

Установка простая - распакуйте архив в директорию, где находится avrdude.exe.

Для прошивки, например, конфигурационного файла дайте команду:

    flashconfig.bat ИМЯ_ФАЙЛА_КОНФИГРУАЦИИ.eep

А для установки новой прошивки:

    flashprg.bat ИМЯ_ФАЙЛА_С_ПРОШИВКОЙ.hex

А также можно вывести ярлык на рабочий стол и для прошивки просто перетащить файл конфигурации или самой прошивки на соответствующий ярлык. Возможны, правда, проблемы с русскими именами директорий, но тестирование прошло успешно.

[1]: http://adapto.rs/arc/editor/
[2]: https://github.com/znoxx/ARCAdaptor/tree/master/tools/flashscripts