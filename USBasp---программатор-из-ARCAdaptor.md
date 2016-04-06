ARCAdaptor вполне может быть "превращен" в полноценный USB-программатор, используя модифицированную прошивку.

Оригинальный USBasp за авторством [Thomas Fischl][1] \- старый, проверенный и очень популярный проект. Более того, версия USBasp использует и [bootlader][2] ARCAdaptor.

Оригинал и модифицированные файлы расположены на [GitHUB][3]. Для того, чтобы собрать прошивку самому - нужно распаковать оригинальный архив, а затем заменить файлы новыми из каталога [replacement][4]

Как обычно - обновлен V-USB стек, изменены пины для USB.

Готовая прошивка [здесь][5]

К микроконтроллеру AVR подключаемся по схеме ниже, используя контакты

![][6]

Желательно установить токоограничивающие резисторы на контакты, помеченные (*)

Перемычка Slow SCK (***) устанавливается между контактом X1-9 и землей. На оригинальной схеме она замыкает PC2 с землей. Она необходима при работе с новыми микросхемами (во многих случаях контроллер не определится без нее).

Также, можно установить 2 сигнальных светодиода (**) на контакты X1-5 и X1-7 (PC0,PC1), согласно [оригинальной схеме][1]. Сами светодиоды подключаются [так][7].

Устройство готово к использованию после установки прошивки и снятия перемычки "режим программирования".

В MacOS и Linux драйвера не требуются.

![][8]

В Windows процедура установки драйвера такая же, как и для [режима программирования ARCAdaptor][9]

На фото - ARCAdaptor с прошивкой USBasp программирует своего близнеца.

![][10]

[1]: http://www.fischl.de/usbasp/
[2]: http://adapto.rs/arc/doc/#h.shyoelnrpruo
[3]: https://github.com/znoxx/ARCAdaptor/tree/master/projects/ARCAdaptor_USBasp
[4]: https://github.com/znoxx/ARCAdaptor/tree/master/projects/ARCAdaptor_USBasp/replacement
[5]: https://github.com/znoxx/ARCAdaptor/tree/master/projects/ARCAdaptor_USBasp/firmware-arcadaptor
[6]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/USBasp.png
[7]: index.php?page=Arduino+LED
[8]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/USBasp-screenshot.jpg
[9]: http://adapto.rs/arc/doc/#h.2zdidp3oim7s
[10]: https://raw.githubusercontent.com/znoxx/ARCAdaptor/master/docs/wikiimages/USBasp-photo.jpg