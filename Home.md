## Добро пожаловать на wiki-страничку Connector!

Данная программа представляет собой инструмент системного администратора для осуществления удаленного доступа к компьютерам с различными операционными системами с использованием распространенных типов подключения - таких как VNC, RDP, NX, XDMCP, SSH, SFTP, а также с помощью технологий Citrix и VMware.

Connector разработан в качестве дипломного проекта для Московского Государственного Машиностроительного Университета ([МАМИ](http://www.mami.ru/)) по заказу [ООО "Удаленные системы"](http://www.remotesystems.ru/about/), сотрудником которой на данный момент автор и является.

Программа написана на Python с использованием GTK+. 
Разрабатывалась и отлаживалась на Linux Mint 17. При наличии необходимых программ может работать и на Ubuntu 14.04, также в последнее время все чаще внедряется в платформу ALT Linux.

Connector является программой, реализующей интерфейс для пользователя к предустановленным программам для запуска их с введенными параметрами. Такими программами на данный момент являются: [Remmina](http://remmina.sourceforge.net/), [Citrix Receiver (ICA)](http://www.citrix.com/downloads/citrix-receiver/linux.html), [VMware Horizon Client](https://my.vmware.com/web/vmware/info/slug/desktop_end_user_computing/vmware_horizon_clients/3_0). Дополнительно для протоколов VNC и RDP могут использоваться [RealVNC (vncviewer)](http://www.realvnc.com/) и [FreeRDP](http://www.freerdp.com/), соответственно. Расширение возможностей при работе с FreeRDP - на данный момент основная задача проекта.

В дальнейшем программа будет расширяться:
* добавятся новые параметры для передачи конечной программе;
* будет производиться перенастройка под актуальные версии программ;
* добавятся новые программы для запуска. 

**_Содержание wiki:_**
* [Главная](https://github.com/ekorneechev/Connector/wiki)
* [Установка](https://github.com/ekorneechev/Connector/wiki/install)
* [Первый запуск](https://github.com/ekorneechev/Connector/wiki/first_start)
* [Настройка программы](https://github.com/ekorneechev/Connector/wiki/configure)
* [Дополнительные параметры подключений](https://github.com/ekorneechev/Connector/wiki/other_parameters)
* [Список сохраненных подключений](https://github.com/ekorneechev/Connector/wiki/list_connect)
* [Другие возможности](https://github.com/ekorneechev/Connector/wiki/other)