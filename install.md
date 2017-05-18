## Установка программы Connector

### ОС Альт Линукс
Актуальная версия пакета всегда доступна в официальном стабильном репозитории p8:

`$ su -`

`# apt-get update`

`# apt-get install connector`

### ОС Linux Mint
Для оптимальной работы приложения необходимо установить следующие пакеты:
* libgtk-3-0 (версия 3.10 и выше)
* python3 (>=3.2)
* python3-gi (>=3.2)
* remmina (>=1.0)
* icaclient (>=13.0)
* vmware-view-client (>=2.2.0)
* freerdp-x11 (>=1.2.0)
* vncviewer

Все данные программы можно установить либо в _Менеджере пакетов Synaptic_, либо через командную строку:

`sudo apt-get update`

`sudo apt-get install libgtk-3-0 python3 python3-gi remmina icaclient vmware-view-client vncviewer`

Установка последней версии freerdp-x11 [здесь](https://github.com/FreeRDP/FreeRDP/wiki/Compilation)). Также собранный пакет (версия 1.2.4) можно скачать [здесь](https://github.com/ekorneechev/Connector/raw/master/deb_package/freerdp-x11_1.2.4-1_i386.deb).

После этого можно устанавливать Connector. 
Пакет для установки можно скачать [ЗДЕСЬ](http://get.myconnector.ru). Либо собственноручно собрать пакет по [инструкции](https://github.com/ekorneechev/Connector/blob/master/deb_package/README.md)