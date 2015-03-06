### Установка программы Connector

Для оптимальной работы приложения необходимо установить следующие пакеты:
* libgtk-3-0 (версия 3.10 и выше)
* python3 (>=3.2)
* python3-gi (>=3.2)
* remmina (>=1.0)
* icaclient (>=13.0)
* vmware-view-client (>=2.2.0)

Также рекомендуется установить vncviewer и freerdp-x11 (>=1.2.0) для возможности выбора программы подключения по протоколам VNC и RDP.

Все данные программы можно установить либо в _Менеджере пакетов Synaptic_, либо через командную строку (установка последней версии xfreerdp-x11 [здесь](https://github.com/FreeRDP/FreeRDP/wiki/Compilation)):

`sudo apt-get update`

`sudo apt-get install libgtk-3-0 python3 python3-gi remmina icaclient vmware-view-client vncviewer`

После этого можно устанавливать Connector. 
Пакет для установки можно скачать [ЗДЕСЬ](https://github.com/ekorneechev/Connector/tree/master/deb_package). Либо выполните следующую команду, находясь в любом каталоге:

`git clone https://github.com/ekorneechev/Connector.git && cd Connector/deb_package && sudo dpkg -i *.deb`