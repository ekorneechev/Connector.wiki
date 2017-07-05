## Добро пожаловать на wiki-страничку Connector!

Connector - инструмент системного администратора для осуществления удаленного доступа к компьютерам с различными операционными системами с использованием распространенных типов подключения - таких как RDP, VNC, NX, XDMCP, SSH, SFTP и технологий Citrix и VMware. C помощью Connector также есть возможность подключения к web-ресурсам.

Преимущества данной программы:

* все необходимые программы удаленного доступа собраны в одной программе - Connector, нет необходимости искать нужную;
* есть возможность как быстрого подключения, так и с определенными параметрами;
* GUI-интерфейс для работы с программой FreeRDP (удаленный доступ по протоколу RDP);
* возможность сохранять кнопку быстрого подключения в любое место компьютера;
* ведение списка сохраненных подключений;
* ведение логов, как самой программы, так и каждого подключения;

Программа написана на Python с использованием GTK+. 
Connector является программой, реализующей интерфейс для пользователя к предустановленным программам для запуска их с введенными параметрами. Такими программами на данный момент являются: [Remmina](http://remmina.sourceforge.net/), [Citrix Receiver (ICA)](http://www.citrix.com/downloads/citrix-receiver/linux.html), [VMware Horizon Client](https://my.vmware.com/web/vmware/info/slug/desktop_end_user_computing/vmware_horizon_clients/3_0). Дополнительно для протоколов VNC и RDP могут использоваться [RealVNC](http://www.realvnc.com/) ([TigerVNC](http://tigervnc.org/) в AltLinux) и [FreeRDP](http://www.freerdp.com/), соответственно. 

Разработка и тестирование программы на данный момент идет для ОС AltLinux - Alt StarterKit Mate и Alt WorkStation 8.x (пакет присутствует в последней стабильной ветке обновлений p8). Основное направление разработки - раcширение поддерживаемых возможностей FreeRDP. Также периодически выпускаются релизы для ОС Linux Mint (тестирование проводится на 17-ой версии).

**_Содержание wiki:_**
* [Главная](https://github.com/ekorneechev/Connector/wiki)
* [Установка](https://github.com/ekorneechev/Connector/wiki/install)
* [Первый запуск](https://github.com/ekorneechev/Connector/wiki/first_start)
* [Настройка программы](https://github.com/ekorneechev/Connector/wiki/configure)
* [Дополнительные параметры подключений](https://github.com/ekorneechev/Connector/wiki/other_parameters)
* [Список сохраненных подключений](https://github.com/ekorneechev/Connector/wiki/list_connect)
* [Режим КИОСК](https://github.com/ekorneechev/Connector/wiki/kiosk)
* [Другие возможности](https://github.com/ekorneechev/Connector/wiki/other)