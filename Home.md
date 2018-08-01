## Добро пожаловать на wiki-страничку Connector!

**Connector** - инструмент системного администратора для осуществления удаленного доступа к компьютерам с различными операционными системами с использованием распространенных типов подключения - таких как RDP, VNC, NX, XDMCP, SSH, SFTP, SPICE и технологий Citrix и VMware. C помощью Connector также есть возможность подключения к web-ресурсам и [файловым серверам](http://wiki.myconnector.ru/Access-to-fileservers).

Преимущества данной программы:

* все необходимые программы удаленного доступа собраны в одной программе - Connector, нет необходимости искать нужную;
* есть возможность как быстрого подключения, так и с определенными параметрами;
* GUI-интерфейс для работы с программой FreeRDP (удаленный доступ по протоколу RDP);
* возможность сохранять кнопку быстрого подключения в любое место компьютера;
* ведение списка сохраненных подключений;
* ведение логов, как самой программы, так и каждого подключения;
* режим Киоска.

Программа написана на Python с использованием GTK+. 
Connector является программой, реализующей интерфейс для пользователя к предустановленным программам для запуска их с введенными параметрами. Такими программами на данный момент являются: [Remmina](http://remmina.sourceforge.net/), [Citrix Receiver (ICA)](http://www.citrix.com/downloads/citrix-receiver/linux.html), [VMware Horizon Client](https://my.vmware.com/web/vmware/info/slug/desktop_end_user_computing/vmware_horizon_clients/3_0). Дополнительно для протоколов VNC и RDP могут использоваться [RealVNC](http://www.realvnc.com/) ([TigerVNC](http://tigervnc.org/) в AltLinux) и [FreeRDP](http://www.freerdp.com/), соответственно. 
#### OC
Разработка и тестирование программы на данный момент идет для ОС AltLinux (пакет присутствует в последней стабильной ветке обновлений p8). Основное направление разработки - расширение поддерживаемых возможностей FreeRDP. Также выпускаются релизы для ОС Linux Mint и Ubuntu.

### Содержание wiki:
* [Главная](http://wiki.myconnector.ru)
* [Установка](http://wiki.myconnector.ru/Install)
* [Первый запуск](http://wiki.myconnector.ru/First-start)
* [Настройка программы](http://wiki.myconnector.ru/Program-settings)
* [Дополнительные параметры подключений](http://wiki.myconnector.ru/Additional-connection-settings)
* [Список сохраненных подключений](http://wiki.myconnector.ru/List-of-saved-connections)
* [Режим КИОСК](http://wiki.myconnector.ru/Kiosk)
* [Сетевые файловые ресурсы](http://wiki.myconnector.ru/Access-to-fileservers)
* [Значок в области уведомлений](http://wiki.myconnector.ru/Tray-indicator)
* [Использование в командной строке](http://wiki.myconnector.ru/Command-line-uses)
* [Другие возможности](http://wiki.myconnector.ru/Other-features)