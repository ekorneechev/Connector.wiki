## Работа программы в режиме КИОСК
С версии 1.5.0 в программе Connector появилась возможность ее запуска в режиме киоска.
Данная функция находится в режиме **тестирования** и доступна только на семействе операционных систем [Альт](http://altlinux.org/).

### Доступ к настройке
> C версии 1.9.0 режим был переработан, за основу взята статья https://wiki.altlinux.org/kiosk.

Доступ к настройке данного режима открывается через пункт меню "Файл" -> "Режим КИОСК":

![Доступ к настройке режима отключен](https://raw.githubusercontent.com/ekorneechev/Connector/gh-pages/images/kiosk_disabled_new.png)

Как видно на данном изображении, по умолчанию доступ к настройке отключен. Для получения доступа к настройке необходимо запустить программу Connector с правами администратора: или от рута, или используя sudo:
```
$ su -
# connector

$ sudo connector
```
![Доступ к настройке режима включен](https://raw.githubusercontent.com/ekorneechev/Connector/gh-pages/images/kiosk_enabled_new.png)

После этого откроется окно настройки режима КИОСК:

![Параметры режима КИОСК](https://raw.githubusercontent.com/ekorneechev/Connector/gh-pages/images/kiosk.png)

Также пункт меню "Режим КИОСК" может быть недоступен еще по двум причинам:
* не установлен пакет connector-kiosk с компонентами, необходимыми для работы режима;
* операционная система не из семейства Альт.

### Режимы работы

1. **Запуск программы Connector**.
В окружении пользователя запускается сама программа Connector, с возможностью подключения к любым ресурсам.

2. **Запуск выбранного подключения**.
Запускается отдельное подключение (с помощью диалога открытия необходимо указать заранее сохраненный файл поддерживаемого формата: .ctor, .rdp или .remmina). Указанный файл будет скопирован в домашнюю папку пользователя.

3. **Подключение к WEB-ресурсу**.
Так называемый WEB-киоск. Запускается браузер Chromium (он в зависимостях у пакета connector-kiosk) со следующими параметрами командной строки:
```
chromium --kiosk --incognito <указанный_в_настройках_URL>
```

### Дополнительные настройки
TODO

### Конфигурационный файл

Все произведенные настройки записываются в файл /etc/connector/kiosk.conf (используется только для отображения в окне параметров режима). Подробнее `man connector-kiosk`:
```
NAME
       connector-kiosk - Mode KIOSK for 'Connector'

DESCRIPTION
       Configuration file for Connector mode KIOSK - /etc/connector/kiosk.conf

       mode - one of the following operating modes:
          "0" - disable
          "1" - enable (run Connector)
          "2" - enable (run saved connection, from 'file')
          "3" - enable WEB-kiosk (open 'url')

       file - file for mode=2

       url - url for WEB-kiosk

       user - user for the mode KIOSK

       autologin - enable/disable user autologin
          True,Yes - enable
          False,No - disable

       ctrl_disabled - disable key 'Ctrl' in the webkiosk
          True,Yes - disable
          False,No - enable

```

[Старая инструкция (для версии ниже 1.9.0)](http://wiki.myconnector.ru/Kiosk-before-1.9.0)