## Доступ к файловым ресурсам
В версиях 1.6.x добавлена возможность подключения к сетевым файловым ресурсам, организованным по распространенным протоколам: FTP, SMB, WebDAV(S) и AFP (все поддерживаемые файловым менеджером _caja_ в среде MATE).

Программа для открытия ресурсов указывается в [параметрах программы](http://wiki.myconnector.ru/configure). При первой установке программы файловый менеджер выбирается из настроек MIME-типов пользователя, при обновлении с версий без поддержки данной функции - устанавливается команда `xdg-open`.

Для подключения к сетевым файловым ресурсам в строке адреса (как на [главном окне](https://github.com/ekorneechev/Connector/raw/gh-pages/images/screenshot.png), так и в [дополнительных параметрах](https://github.com/ekorneechev/Connector/wiki/other_parameters)) обязательно указание протокола подключения:
* `ftp://` - для подключения к [FTP](https://ru.wikipedia.org/wiki/FTP)-серверу;
* `smb://` - ресурсы Windows, доступные по протоколу [SMB](https://ru.wikipedia.org/wiki/SMB);
* `dav://` или `davs://` - подключение через [WebDAV](https://ru.wikipedia.org/wiki/WebDAV) (расширение протокола HTTP или HTTPS);
* `afp://` - доступ к файлам Mac OS (протокол [AFP](https://ru.wikipedia.org/wiki/Apple_Filing_Protocol));
* `file://` - открытие локального каталога (например, `file:///home/user`)
